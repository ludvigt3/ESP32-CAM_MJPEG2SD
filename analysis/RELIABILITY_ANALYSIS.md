# ESP32-CAM_MJPEG2SD reliability analysis

Reviewed revision `3fea6b8b0486607737914c477844e2420953ad4e`. Paths are relative to the firmware root unless absolute. Lines are one-based. No firmware edits.

**First priority** — isolate time-lapse writes from pending video data (R01), make camera and RTOS startup fail safely (R02–03), and propagate storage failures (R04). These affect ordinary camera builds. Fix the task deletion contract before relying on OTA to reclaim heap. Test the optional features separately.

## Scope and evidence standard

1. Surveyed the sketch, configuration and source directory for allocation, task creation, I/O, shared state and cleanup. Traced startup through camera preparation and recording.
2. Followed frame lengths, AVI counters, offsets and file ownership from acquisition to finalization and playback. Checked widths and capacities against the ESP32 32-bit data model.
3. Compared producer, consumer, cancellation and shutdown paths. Rechecked suspected defects against guards, feature switches, callers and the available SDK header. Arithmetic examples below are static calculations.
   
**Confirmed** identifies a source-level defect or missing required check. Its trigger may be conditional. **Concern** identifies a possible failure requiring additional timing, configuration or driver evidence. High severity means potential reset, memory misuse, lost recordings or loss of a core service. Medium means localized data errors, resource retention or degraded operation. Confidence rates the evidence for the mechanism, independently of frequency. No frequency estimates are available.

The camera build defines `ISCAM` in `src/appGlobals.h:116`. FTP/HFS, audio and telemetry are off in `ESP32-CAM_MJPEG2SD.h:71,73,81`. Time lapse defaults off in `src/appSpecific.cpp:1359`. Findings for these paths require enabling them. Each entry gives its own applicability.

## Confirmed defects

### R01 · Time-lapse finalization overwrites buffered video
**High severity · High confidence · Time lapse with ordinary recording**

`src/mjpeg2sd.cpp:55,403–430,448` uses global `iSDbuffer` for video. After full blocks are written, `memcpy(iSDbuffer + recordState.highPoint, ...)` leaves the tail pending. On a subsequent frame, line 634 calls `timeLapse(fb)` before the recording logic at 705–740. Lines 369–375 call `writeAviIndex(iSDbuffer, RAMSIZE, true)`. The copies in `src/avi.cpp:219–229` begin at byte zero. Index output is enabled at `src/avi.cpp:41`.

When a time lapse ends during ordinary recording, these copies replace pending video bytes wherever the regions overlap. The next flush writes index bytes into the video. This requires no concurrent CPU execution. The mutex at lines 366–368 covers header construction only. Dashcam excludes time lapse at lines 1436–1438, but manual and motion capture do not have that exclusion.

**Improve** by streaming the time-lapse index directly from its own allocation or using a dedicated small sector buffer. Verify a time lapse ending midway through a populated 8 KiB recording block by comparing decoded frames and source JPEG checksums.

### R02 · Missing camera sensor can pass startup
**High severity · High confidence · Camera build**

`ESP32-CAM_MJPEG2SD.ino:13–25` calls `initCam();` without updating `res`. At `src/mjpeg2sd.cpp:1247–1253` alert allocation failure sets `startupFailure` and returns false. Ordinary driver errors set `saveFailure` at 1314–1317, which `src/appSpecific.cpp:1147–1154` checks. That check does not cover the earlier allocation exit. In `src/mjpeg2sd.cpp:1329–1334,1455`, `bool res = true` survives the null sensor branch, which only formats a message. Lines 1035–1036 and 1012–1013 then reach a new lookup followed by `s->set_framesize(...)` without a null check.

If the sensor remains unavailable and startup proceeds, this can cause a CPU exception during low-memory recovery. **Improve** by propagating initialization status, returning false immediately on a missing sensor, checking the frame-size setter and keeping network diagnostics available independently of capture.

### R03 · Partial RTOS initialization is accepted
**High severity · High confidence · Camera build**

`src/mjpeg2sd.cpp:1030–1036` creates binary semaphores and `aviMutex` without checking results. Lines 1015–1025 start playback and capture but check only `captureHandle`. Lines 829,879,891 use `xSemaphoreGive(readSemaphore)`, `xSemaphoreTake(readSemaphore, portMAX_DELAY)` and `xTaskNotifyGive(playbackHandle)`. Lines 471–473 take and give the mutex unconditionally.

A missing playback worker or invalid synchronization handle can cause an assertion, invalid access or stalled service. A successful capture allocation does not establish that the earlier allocations succeeded. Internal RAM for task control blocks can run out even with free PSRAM. **Improve** by checking each required handle and task result before publishing readiness, unwinding partial creation in reverse order and explicitly disabling playback on failure. Preserve the existing optional frame-wait fallback at lines 1073–1083.

### R04 · SD errors do not stop recording or publication
**High severity · High confidence · SD recording**

`src/mjpeg2sd.cpp:280–297,408–431,448–476,486–498` opens `AVITEMP`, calls `aviFile.write(iSDbuffer, RAMSIZE)`, advances counts, seeks, writes the header and calls `STORAGE.rename(AVITEMP, aviFileName)` without checking success. Lines 338–343,356–359,373–384 similarly log “Finished time lapse” and can schedule upload after a failed rename.

A full card, intermittent contact or failed seek can leave an index describing bytes never stored. Failed renames leave a temporary file at risk of replacement. **Improve** by checking open, exact byte counts, seek and rename. Bound retries, stop dependent audio and telemetry, retain recoverable temporary data and publish success only after commit. Test short writes independently from outright failures.

### R05 · JPEG padding is read from the camera
**Medium severity · High confidence · Both recording modes**

`src/mjpeg2sd.cpp:263–268` returns `jpegLen + filler` with 0–3 alignment bytes. Lines 355–358 pass that size to `tlFile.write(fb->buf, jpegSize)`. Lines 403,413–426 copy the same total from the camera in regular recording. The input check at 622–626 validates the unpadded length.

A 1,001-byte JPEG causes 1,004 source bytes to be consumed. The extra three bytes are outside the valid image. Physical allocation overrun depends on camera-driver slack and is unproven. **Improve** by copying exactly `fb->len` and emitting explicit zero padding, keeping chunk sizes and index offsets consistent. Test every remainder modulo four across a block boundary.

### R06 · Frame limit can exceed the counter
**High severity · High confidence · Nondefault large recordings**

`src/appSpecific.cpp:95–99,129–130,1388` accepts positive `maxFrames` values and defaults to 20,000. `src/mjpeg2sd.cpp:51,94,431,738–743,1440–1449` compares `uint16_t frameCnt` against an `int frameLimit`. At a limit of 65,536, incrementing 65,535 produces zero. The automatic close comparison cannot succeed. `src/avi.cpp:138,156–157,236–241` also uses 16-bit counts. The index guard at line 199 can eventually request a restart.

This requires enough PSRAM for the index and sustained recording. A stop after wrap can produce incorrect header and index lengths. **Improve** by enforcing 1–65,535 before allocation or widening all counters and serialization together. Check index sizing before `(maxFrames+2)*IDX_ENTRY` at `src/avi.cpp:107,122,199`. With signed 32-bit arithmetic and 16-byte entries the largest arithmetically safe input is 134,217,725, far beyond practical RAM.

### R07 · Playback consumes bytes without validating the last read
**High severity · High confidence · Short or interrupted SD reads**

`src/mjpeg2sd.cpp:840–845` primes playback without checking open or seek. Lines 823–829,879–891 propagate `readLen` and copy that many bytes after an eight-byte overlap. Lines 897–911 read a marker and length without establishing that those bytes are valid. At 925–930 the guard tests `buffOffset > RAMSIZE` before `buffLen - buffOffset`. Both fields are `size_t` at 109–111. `src/streamServer.cpp:84–98` uses the result as a send length.

A short first read can leave a partial header mixed with old buffer contents. If a marker is recognized and the offset exceeds the read count, unsigned subtraction wraps. Stale data or a stalled stream can follow. An actual physical overread was not demonstrated. **Improve** by tracking the valid span including overlap, handling EOF before parsing, assembling split headers explicitly and checking offset and remaining length before subtraction or transmission.

### R08 · Task deletion violates the SDK allocation contract
**High severity · High confidence against the supplied SDK · OTA and optional uploads**

`src/mjpeg2sd.cpp:1015–1016,1094–1103` mixes `xTaskCreateWithCaps` for playback and ordinary creation for capture, then uses `vTaskDelete(thisTaskHandle)` for both. `src/streamServer.cpp:409` also creates capability-specific tasks. `src/ftp.cpp:369–372,380` frees the chunk but self-deletes with `vTaskDelete(NULL)` after capability-specific creation.

The local SDK at `/workspace/arduino/esp32-libs/include/freertos/esp_additions/include/freertos/idf_additions.h:303–308,338–349` says these tasks “must only be deleted using vTaskDeleteWithCaps()”. Repeated uploads risk unreclaimed stack or control-block storage. OTA may reclaim less heap than expected. No leaked-byte count was measured. **Improve** by recording the creator type, quiescing workers and having a supervisor use the paired API. Keep ordinary deletion for ordinary tasks. Verify internal and external heap separately across upload cycles.

### R09 · Playback error waits for its own loop and skips close
**Medium severity · High confidence · Browser disconnect**

`src/streamServer.cpp:83–109` calls `stopPlaying("Browser closed")` from the send-error branch and then breaks. `src/mjpeg2sd.cpp:977–995` waits while `doPlayback` remains set, then forces it false and clears stop state. The usual close is in the next stopped call to `getNextFrame` at 931–933,969–971. The loop does not make that call on this branch. `src/appGlobals.h:103` sets the wait to 1,200 ms.

Without another actor clearing the flag, the stream task pays the timeout and can retain the open file until reassignment or shutdown. This is bounded retention, not proof of accumulating descriptors. **Improve** by routing every exit through one cleanup routine after the reader acknowledges completion. Avoid waiting on the calling loop itself.

### R10 · Time-lapse disable abandons an open file
**Medium severity · High confidence · Mid-session configuration change**

`src/appSpecific.cpp:166–167` assigns `timeLapseOn = intVal`. In `src/mjpeg2sd.cpp:313–324,338–343,377–388`, `static File tlFile` is closed on completion, but the disabled branch only executes `frameCntTL = intervalCnt = 0`. The next start attempts to remove the temporary file before assigning a new handle.

An incomplete time lapse can be lost and its handle retained while disabled. Removal of an open file depends on the filesystem. **Improve** by handling disable as a capture-task command that finalizes or explicitly discards, closes and then resets state. Test disable, re-enable and shutdown during a long interval.

### R11 · Audio state contaminates a video-only time lapse
**Medium severity · High confidence · Audio plus time lapse**

`src/avi.cpp:116,250–270` sets global `haveSoundFile` when a WAV is accepted. `src/mjpeg2sd.cpp:451–455` calls that routine for normal video. Time-lapse close at 364–374 does not refresh it. `src/avi.cpp:144–145,169,239–241` zeros time-lapse audio length but counts `(haveSoundFile?1:0)` in both size and index calculations.

After a recording with audio, a time lapse can claim an extra 16-byte entry that it never built. Players may misinterpret the index. **Improve** by keeping audio state per file, rebuilding each header from a clean template and deriving index size from actual entries. Validate alternating recordings with and without sound.

### R12 · An upload request can change the active job’s deletion target
**High severity · High confidence · FTP/HFS**

`src/ftp.cpp:15–18,375–383` calls `setFolderName(fileFolder, storedPathName, sizeof(storedPathName))` before testing `uploadInProgress`. The worker opens the shared path at 361–362, uploads at 365 and later calls `deleteFolderOrFile(storedPathName)` if successful and configured to delete at 366.

A second request can be rejected yet replace the path between transfer and deletion. This can remove a different local recording. **Improve** by admitting jobs atomically and copying the path and deletion policy into immutable worker-owned storage. Delete only the file whose successful transfer was verified.

### R13 · Upload can remain permanently busy
**Medium severity · High confidence · FTP/HFS**

`src/ftp.cpp:377–382` sets `uploadInProgress = true` and returns true without checking task creation. Only the worker resets the flag at 369. It clears the flag before clearing `fsHandle` at 371, so a new job in that interval can also skip creation. Line 360 allocates `fsChunk` without testing success before the transfer path at 365 and buffer operations at 87–88,108–109,255–257.

Heap pressure can leave uploads disabled until restart or pass a missing buffer into I/O. **Improve** by synchronizing admission and completion, checking creation and allocation, restoring idle state on every failure, and reporting the failed job.

### R14 · Optional sensor workers can run without required resources
**High severity · High confidence · Audio or telemetry**

`src/audio.cpp:522–543` allocates `sampleBuffer` and creates a worker, then executes `xTaskNotifyGive(audioHandle)` for camera builds without verifying creation. The active microphone path passes the sample buffer to I2S at 187,414. `src/telemetry.cpp:22–23,138–142,191–199` allocates two buffers, then starts the worker based on sensor setup alone. It uses `sprintf(teleBuf[0], ...)` without checking the pointer.

The two telemetry buffers alone request 16,640 bytes with `RAMSIZE` from `src/appGlobals.h:114`. Fragmentation can prevent a contiguous allocation. Null task notification or formatting through a missing buffer can terminate capture. **Improve** by gating each feature on all necessary allocations and successful task creation. Release partial allocations, stop initialized hardware and leave the feature unavailable on failure.

### R15 · Single-frame limit bypasses finalization
**Medium severity · High confidence · Frame limit of one**

`src/appSpecific.cpp:129–130` accepts one. `src/mjpeg2sd.cpp:1448–1449` uses that limit outside dashcam mode. On the first triggered frame at 705–732, `prevCapture` is false and the file opens. Lines 738–747 save the frame, clear both capture indicators and report auto-close. Lines 761–765 require `!isCapturingNow && prevCapture` to call `closeAvi()`.

The header, buffered data and index never reach the normal close path, and the playback stop flag set at 713 can remain asserted. **Improve** by tracking whether the file actually opened and closing it once on every transition to idle, including a start and stop within one iteration. Test with minimum-duration rejection enabled too.

## Conditional concerns requiring validation

### R16 · Index allocation and live limit can diverge
**High severity · Medium confidence · Configuration changes without reboot**

`src/avi.cpp:107,121–130,199–206` allocates only when `idxBuf[isTL] == NULL` but uses the current `(maxFrames+2)*IDX_ENTRY` as the write bound. `src/appSpecific.cpp:129–130` changes the limit. `src/mjpeg2sd.cpp:326–330` recalculates the time-lapse cap for new sessions. Regular video caches its own limit at 1440–1449.

If a larger setting takes effect between time lapses without reallocation, the check can permit writes beyond the old block. A smaller setting during ordinary capture can instead trigger the restart guard. Live application through all configuration clients was not verified. **Improve** by storing actual capacity per index, freezing session limits and reallocating safely while idle. At defaults each retained index consumes 320,032 bytes, or 640,064 for both. Reuse alone is not a leak.

### R17 · Playback cancellation lacks a reader acknowledgment
**High severity · Medium confidence · Slow SD or concurrent stop**

`src/mjpeg2sd.cpp:62,823–829,879–891,983–995,999–1003` uses plain `bool doPlayback` alongside atomic flags. Both the actual reader and timeout path give `readSemaphore`. The timeout waits another 10 ms and resets flags without proving that the read finished. `src/streamServer.cpp:83–89,442` also accesses the plain flag.

A delayed read could still be active when another session primes the shared file and buffer. A forced wake can look like valid completion. Capture normally checks `isPlaying` at `src/mjpeg2sd.cpp:774`, which reduces overlap but does not join the reader. **Improve** by assigning file ownership to one task, using separate completion and cancellation messages with session IDs and waiting for idle before reuse. Test with SD latencies exceeding the timeout.

### R18 · Snapshot notification can belong to a prior request
**Medium severity · Medium confidence · Camera delay or multiple consumers**

`src/mjpeg2sd.cpp:45,650–655,1070–1087` sets `doKeepFrame = true` and waits on a binary semaphore. Timeout does not cancel the request. A later frame can leave a pending token. Lines 393–396 skip copying at equality with the limit even though 622–626 accept equality and 1245 sets both limits equal. The producer still signals. `src/appSpecific.cpp:712–728,1268` shows consumers of the shared result.

If an earlier size remains positive, the next request may return an old image. Actual timing and frame sizes are unknown. **Improve** by correlating completion with a request sequence, serializing consumers, explicitly reporting failed copies and retaining a stable image until transmission completes.

### R19 · AVI byte counts can roll over before frame limits
**High severity · Medium confidence · Large files**

`src/avi.cpp:111–112,144–149,192,203–205` accumulates `size_t` offsets and payload totals and serializes four bytes. `src/mjpeg2sd.cpp:30,430–431,738–741` limits frame count. At 20,000 frames averaging 215,000 bytes, payload alone totals 4,300,000,000 bytes, above 4,294,967,295. This is a calculation, not a measured JPEG distribution.

Actual resolution, JPEG compression, PSRAM, card format and file limits determine whether storage fails first. Header or index wrap would make seeking unreliable. **Improve** by projecting total bytes in 64 bits before each append, reserving room for audio and index, and rotating below the lowest applicable format or filesystem ceiling.

### R20 · OTA can interrupt hardware and storage ownership
**High severity · Medium confidence · Update during active capture**

`src/webServer.cpp:589–598` invokes `OTAprereq()` before update initialization. `src/mjpeg2sd.cpp:1094–1105,1128–1144` deletes workers, deletes the frame-ready semaphore and calls `esp_camera_deinit()`. Normal frame return and AVI finalization occur inside the capture path at 758–765. There is no completion acknowledgment in this teardown sequence.

If invoked during a write or while a task owns a frame or lock, forced deletion could leave an incomplete recording or obstruct teardown. Upstream timing and driver cleanup were not exercised. **Improve** by rejecting new work, asking tasks to drain and release resources, confirming idle and only then deleting tasks and deinitializing peripherals. Abort the update safely on timeout.

## Verification notes and limits

- Checked counterexamples before classifying findings. `src/mjpeg2sd.cpp:304–306,441,813–816` guards zero divisors. Lines 622–625 return rejected frames. `src/utilsFS.cpp:486–496` checks and frees the formatting buffer. `src/utilsLog.cpp:897–916,934` uses inner-loop breaks that still reach the statistics buffer free. These paths do not support claims of unconditional division faults or leaks.
- This is a targeted, multi-pass static review of firmware source and selected SDK declarations. It is not exhaustive coverage of every board, optional module, preprocessor combination, third-party library, browser asset or example. No build, static analyzer binary, device run, heap tracing, fault injection, power-loss test or timing measurement was performed. The installed header may differ from a deployed core. No specific watchdog reset, electrical fault, stack exhaustion or field data loss was observed.
- Suggested validation order is to inject allocation and task failures one at a time, compare overlapping recordings byte for byte, force short SD reads and writes, then cycle playback cancellation, uploads and OTA. Record free heap and largest contiguous block separately for internal RAM and PSRAM, task stack high-water marks, open file counts and reset reason. Use disposable media for deletion tests. These are proposed checks, not test results.
