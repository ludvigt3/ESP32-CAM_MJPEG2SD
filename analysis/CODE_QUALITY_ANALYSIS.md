# Code quality and maintainability of ESP32-CAM_MJPEG2SD

**Academic static analysis** · Firmware v10.10.5 · Configuration schema 44  
**Revision** `3fea6b8b0486607737914c477844e2420953ad4e` · [Source tree](https://github.com/ludvigt3/ESP32-CAM_MJPEG2SD/tree/3fea6b8b0486607737914c477844e2420953ad4e)

All paths are relative to the repository root. Line ranges are inclusive and refer to this revision. Version identifiers appear in `src/appGlobals.h:28-29`.

[Architecture](#3-architecture-and-data-flow) · [Measured results](#4-methodology-and-measured-results) · [Findings](#5-findings-and-recommendations) · [Duplication](#6-duplication-and-documentation) · [Test plan](#7-testability-and-maintenance-plan) · [Analyzer comparison](#8-what-a-conventional-analyzer-could-detect) · [Reproduction](#9-reproduction-notes-and-limitations)

## 1. Executive assessment

The first maintenance priority is **preserving recordings**. Storage cleanup can start an asynchronous upload and immediately delete its source. A time-lapse index can overwrite buffered video from an ordinary recording. The recorder can also announce success after an unsuccessful file operation. These risks follow from the source paths in F1–F3. Their incidence on hardware is unknown.

The second priority is **making recording policy explicit**. The browser’s *Save Capture* switch changes how often the firmware checks for motion, yet the decision to open an AVI can still accept motion when saving is disabled (F4). The same separation between a requested value and the applied value appears in configuration handling (F6).

**Measured baseline.** The selected ESP32 build contains 318 detected functions. Of these, 26 exceed cyclomatic complexity 15, 31 exceed cognitive complexity 25, and 11 exceed 80 non-comment lines. The groups overlap. A total of 35 functions meet at least one criterion. The highest cyclomatic score is 118 in `updateAppStatus`. The highest cognitive score is 138 in `analyzeMotionFrame`. The much smaller `checkFreeStorage` (`src/utilsFS.cpp:207-229`) scores only 5 and 8 respectively, yet warrants earlier attention because of its role in deleting files.

**Judgment.** Local changes to pure calculations are relatively easy to isolate. Changes spanning camera state, file lifetime, UI settings and background tasks are harder to validate. Retain the existing file-by-feature organization, limited buffering and explicit frame ownership. Introduce narrower interfaces and regression tests around those cross-file decisions first.

## 2. Scope and reviewed files

The initial clean Git tree contained 46 tracked files. The following inventory distinguishes quantitative coverage from focused reading.

| Review scope | Files | Work performed |
|---|---|---|
| Entry point and build selection | `ESP32-CAM_MJPEG2SD.ino`, `ESP32-CAM_MJPEG2SD.h`, `src/appGlobals.h`, `src/globals.h`, `src/camera_pins.h` | Startup, feature selection, board defaults, public declarations, constants and metadata |
| Capture and delivery, under `src/` | `mjpeg2sd.cpp`, `avi.cpp`, `motionDetect.cpp`, `streamServer.cpp` | Traced frame, buffer, task and file lifetimes |
| Control and platform services, under `src/` | `appSpecific.cpp`, `prefs.cpp`, `webServer.cpp`, `wifiEth.cpp`, `utils.cpp`, `utilsFS.cpp`, `utilsLog.cpp`, `setupAssist.cpp`, `jsonParser.cpp` | Reviewed configuration, parsing, network startup, diagnostics, storage and error paths |
| Optional integrations, under `src/` | `audio.cpp`, `externalHeartbeat.cpp`, `ftp.cpp`, `mcpwm.cpp`, `mqtt.cpp`, `peripherals.cpp`, `periphsI2C.cpp`, `photogram.cpp`, `rtsp.cpp`, `smtp.cpp`, `telegram.cpp`, `telemetry.cpp`, `uart.cpp`, `webDav.cpp` | Included in compilation, include inventory and source duplication scan. Inspected selected integrations, especially FTP. Disabled bodies received no build-specific complexity scores |
| Browser and documentation | `data/MJPEG2SD.htm`, `data/Auxil.htm`, `data/common.js`, `README.md` | Cross-checked labels, settings, asset delivery and instructions. Ran a separate text duplication scan over the three web assets |
| Outside firmware metrics | `extras/DFPlayer.ino`, `extras/partitions.csv`, reference images and license | Inventory only. The DFPlayer example has its own dependencies and command model (`extras/DFPlayer.ino:1-47`) |

Physical lines counted with Python `bytes.splitlines()`, including comments, blank lines, disabled code and final unterminated lines, total **17,116** in 27 implementation files, **1,964** in four headers and **37** in the main sketch. These 19,117 firmware lines are separate from **5,277** lines in the three web assets. Embedded HTML and configuration strings count toward physical file size.

## 3. Architecture and data flow

| Stage | Responsibilities and exact sources |
|---|---|
| Build | The top-level header chooses camera or auxiliary mode and optional integrations (`ESP32-CAM_MJPEG2SD.h:15-54`, `ESP32-CAM_MJPEG2SD.h:56-112`). Pin mappings include `src/camera_pins.h:185-205` and `src/camera_pins.h:339-389`. Storage, stream limits and buffer sizes come from `src/appGlobals.h:87-126`. |
| Boot | `setup` initializes utilities, conditionally initializes the camera, starts networking and checks readiness. The Arduino loop task deletes itself (`ESP32-CAM_MJPEG2SD.ino:10-37`). Logging, storage and configuration start in `src/utils.cpp:875-910`. Network startup launches the HTTP server in `src/wifiEth.cpp:619-696`. |
| Service startup | `appSetup` checks saved camera failure state, prepares the camera, starts streaming workers and prepares recording before optional services (`src/appSpecific.cpp:1144-1214`). Capture and SD playback use separate FreeRTOS tasks (`src/mjpeg2sd.cpp:999-1036`). |
| Capture | `captureTask` schedules `processFrame` while playback is inactive. A frame can feed time lapse, live streams, alerts, motion analysis and the current AVI (`src/mjpeg2sd.cpp:564-779`). Motion detection compares resized images and tracks successive changes (`src/motionDetect.cpp:745-766`, `src/motionDetect.cpp:888-975`). |
| Storage and playback | The recorder stages JPEG chunks, appends an index and rewrites the AVI header (`src/mjpeg2sd.cpp:399-492`, `src/avi.cpp:118-248`). Playback reads blocks, extracts JPEG spans and sends them over HTTP (`src/mjpeg2sd.cpp:819-930`, `src/streamServer.cpp:49-117`). |
| Control | The server registers control, update, status, upload, WebSocket and sustained requests (`src/webServer.cpp:884-908`). Ordinary settings pass from `src/webServer.cpp:391-396` or `src/appSpecific.cpp:820-832` through `src/prefs.cpp:449-481` and `src/prefs.cpp:841-856` to application handlers. Stored settings reuse the dispatch path (`src/prefs.cpp:85-93`). |
| Browser deployment | The browser shares control helpers in `data/common.js:785-814`. Missing assets can be fetched on the device (`src/setupAssist.cpp:90-108`, `src/setupAssist.cpp:140-158`, `src/setupAssist.cpp:182-209`). |

**Existing strengths.** Capture uses a short critical section to publish a retained frame and signals the consumer after leaving it (`src/mjpeg2sd.cpp:156-205`). The streaming path releases frames on send failure and success (`src/streamServer.cpp:202-243`). Configuration access already has a scoped recursive lock with a rationale (`src/prefs.cpp:43-53`, `src/prefs.cpp:108-140`). These are useful patterns for other shared resources. The review did not prove that every access is synchronized.

## 4. Methodology and measured results

### 4.1 Build and tools

- **Target.** Used the workspace Arduino compilation database for `esp32:esp32:esp32:PSRAM=enabled,PartitionScheme=min_spiffs`, Arduino-ESP32 3.3.13, AI Thinker default, repository feature flags unchanged. The compilation database and toolchain were supplied outside Git.
- **Compiler.** Replayed the 28 sketch and source entries against the checked-out files using Xtensa GCC 14.4.0 at `-Os`. Treated the sketch as C++ with `Arduino.h` force-included. Removed `-w`, dependency output and original object destinations. Added `-Wall -Wextra -Wunused-parameter -Wshadow`. All 28 compiled separately to temporary objects. No link, flash or device execution was performed.
- **Branch selection.** Replayed the same compiler arguments with `-E -fdirectives-only`. Used GCC line markers to keep active primary-file lines in their original positions, with blank placeholders elsewhere. Excluded SDK and header bodies and retained source-level macro calls. This avoids combining mutually exclusive implementations. A copy of the sketch had a `.cpp` suffix for analysis.
- **Functions.** [Lizard 1.26.1](https://pypi.org/project/lizard/1.26.1/) with `-Ecognitive --csv` measured the resulting files. Tree-sitter 0.27.0 with the C++ grammar 0.23.4 independently found the same 318 function definition starts by file and line. Agreement checks boundaries at entry, without validating either complexity formula. Lambdas are not separate rows. Thirteen implementation files plus the sketch contributed function rows. A file can still define data without contributing functions, as in `src/rtsp.cpp:23-30`.
- **Other evidence.** Python 3.12.14, Git and ripgrep provided inventory, exact-line comparisons and reference searches. Xtensa GNU nm and readelf 2.43.1 supplied symbol dependencies and debug type sizes. Section 6 gives the duplication algorithm. Section 8 distinguishes potential analyzer detections from observed output.

### 4.2 Complexity and length

**Cyclomatic complexity (CCN)** is Lizard’s source-level approximation of independent control-flow paths. It starts at one and counts decision tokens including `if`, `for`, `while`, `catch`, individual `case` labels, ternaries and logical AND/OR. Loops can yield many more executions than this score suggests.

**Cognitive complexity (CogC)** is the Lizard extension’s estimate of the difficulty of following control flow. It adds nesting penalties to structural decisions, counts a switch as one structure, and counts logical sequences, alternative branches and certain jumps. The installed package documents the algorithm in `lizard_ext/lizardcognitive.py` and the CCN token categories in `lizard_languages/code_reader.py`. Lizard’s implementation can differ from Sonar’s C++ analyzer.

**NLOC** is Lizard’s non-comment line count per function. **Span** is end line minus start line plus one in the original source. It includes inactive branches. For example, `src/appSpecific.cpp:1144-1214` spans 71 lines but has 12 active NLOC. The thresholds below are analyst-selected review filters. CCN 15 and CogC 25 sit near the measured 90th percentiles. The stricter 80-NLOC screen focuses the length review on unusually large bodies. These are local choices with no assumed Sonar quality profile or defect probability.

| Measure per function | Median | Mean | 90th percentile | Maximum | Strictly above threshold |
|---|---:|---:|---:|---:|---:|
| CCN | 4 | 6.70 | 14 | 118 | 26 above 15 |
| CogC | 3 | 9.39 | 25 | 138 | 31 above 25 |
| NLOC | 11.5 | 20.08 | 43 | 260 | 11 above 80 |
| Physical span | 14 | 28.25 | 60 | 594 | 15 above 100 |

Percentiles use nearest rank. The first three filters select 35 distinct functions, including 22 exceeding both complexity thresholds. Those above CCN 15 account for 862 of the 2,132 summed function CCN points (40.4%). Summing scores gives a measure of concentration across functions. Each function contributes its own baseline point.

### 4.3 Functions selected for review

All 35 selections are shown below, sorted by CCN. The line references double as the original function boundaries. The table measures structure. The findings that follow explain which structures merit change.

| Function | Source | Span | NLOC | CCN | CogC |
|---|---|---:|---:|---:|---:|
| `updateAppStatus` | `src/appSpecific.cpp:82-675` | 594 | 260 | 118 | 128 |
| `updateStatus` | `src/prefs.cpp:449-857` | 409 | 212 | 59 | 25 |
| `analyzeMotionFrame` | `src/motionDetect.cpp:482-712` | 231 | 162 | 58 | 138 |
| `captureVaList` | `src/utilsLog.cpp:668-732` | 65 | 61 | 51 | 72 |
| `processFrame` | `src/mjpeg2sd.cpp:564-768` | 205 | 127 | 48 | 96 |
| `renderBody` | `src/utilsLog.cpp:413-516` | 104 | 89 | 44 | 63 |
| `onNetEvent` | `src/wifiEth.cpp:156-227` | 72 | 61 | 37 | 26 |
| `checkMotion` | `src/motionDetect.cpp:745-976` | 232 | 136 | 35 | 50 |
| `startWifi` | `src/wifiEth.cpp:430-584` | 155 | 98 | 33 | 78 |
| `appSpecificSustainHandler` | `src/streamServer.cpp:416-498` | 83 | 70 | 31 | 105 |
| `findNthOccurrence` | `src/jsonParser.cpp:142-214` | 73 | 66 | 30 | 69 |
| `rescaleImage` | `src/motionDetect.cpp:164-341` | 178 | 133 | 26 | 49 |
| `showStream` | `src/streamServer.cpp:119-254` | 136 | 103 | 25 | 51 |
| `uploadHandler` | `src/webServer.cpp:574-652` | 79 | 71 | 24 | 68 |
| `jsonToken` | `src/webServer.cpp:411-438` | 28 | 28 | 24 | 47 |
| `logSetup` | `src/utilsLog.cpp:776-832` | 57 | 47 | 23 | 32 |
| `listDir` | `src/utilsFS.cpp:253-321` | 69 | 57 | 22 | 45 |
| `mergeDefaultConfigs` | `src/prefs.cpp:223-287` | 65 | 52 | 22 | 43 |
| `checkDataFiles` | `src/setupAssist.cpp:172-213` | 42 | 32 | 21 | 42 |
| `startNetwork` | `src/wifiEth.cpp:619-716` | 98 | 66 | 21 | 34 |
| `parseJson` | `src/webServer.cpp:440-466` | 27 | 26 | 21 | 25 |
| `prepCam` | `src/mjpeg2sd.cpp:1320-1456` | 137 | 95 | 20 | 55 |
| `startSustainTasks` | `src/streamServer.cpp:388-414` | 27 | 22 | 20 | 22 |
| `getNextFrame` | `src/mjpeg2sd.cpp:849-975` | 127 | 116 | 17 | 45 |
| `logTask` | `src/utilsLog.cpp:572-623` | 52 | 43 | 16 | 45 |
| `partitionSubtypeToStr` | `src/utilsLog.cpp:1053-1078` | 26 | 25 | 16 | 6 |
| `showPlayback` | `src/streamServer.cpp:49-117` | 69 | 53 | 15 | 42 |
| `closeAvi` | `src/mjpeg2sd.cpp:438-562` | 125 | 75 | 15 | 34 |
| `pingTimeout` | `src/wifiEth.cpp:812-850` | 39 | 31 | 14 | 31 |
| `wgetFile` | `src/setupAssist.cpp:90-136` | 47 | 41 | 13 | 46 |
| `timeLapse` | `src/mjpeg2sd.cpp:310-389` | 80 | 62 | 12 | 34 |
| `setupLamp` | `src/utils.cpp:686-753` | 68 | 51 | 12 | 26 |
| `wsHandler` | `src/webServer.cpp:742-785` | 44 | 37 | 12 | 26 |
| `getExtIP` | `src/wifiEth.cpp:890-927` | 38 | 32 | 11 | 41 |
| `downloadFile` | `src/utilsFS.cpp:399-473` | 75 | 57 | 10 | 26 |

### 4.4 Global state, coupling and compiler diagnostics

| Direct observation | Measurement and interpretation |
|---|---|
| Header dependencies | All 27 `src/*.cpp` files directly include `appGlobals.h`. There are 187 lines starting with `extern ` in `src/appGlobals.h:324-564` and 106 in `src/globals.h:276-404`. These are raw declaration lines across configurations, including constants. |
| Compiled global data | `nm -P -g` found 98 global BSS symbols and 62 initialized data symbols in the 28 objects. Of those 160, 128 had an undefined reference from at least one other project object. This excludes internal-linkage statics, weak symbols and read-only sections. |
| Object dependencies | Matching each undefined `U` symbol to a different project object's `B`, `D` or `T` definition yielded 74 distinct directed file pairs. Of these, 42 form 21 bidirectional relationships. Restricting definitions to `B` and `D` left 45 directed pairs and six reciprocal relationships. These are pre-link references, sensitive to optimization. They do not measure execution frequency. |
| Compiler output | Filtering warning locations to the checkout yielded 64 distinct warning lines. There were 33 unused parameter warnings, 27 shadowing warnings, three unused functions and one possible format truncation. SDK warnings were excluded. Feature guards and callback signatures explain some of the first group. |

For example, 12 other objects reference the logging entry points (`src/globals.h:495-496`, `src/globals.h:532-536`, `src/utilsLog.cpp:628-653`). Eight reference `startupFailure`, defined in `src/utilsLog.cpp:38`. A shared logging API naturally has many callers. A shared writable error buffer makes responsibility for reporting and clearing failures harder to establish.

## 5. Findings and recommendations

Priority is a qualitative assessment. **High** indicates possible loss of recordings, incorrect operational behavior or an unusable service. **Medium** indicates a substantial change or verification risk. **Low** covers localized cleanup. Each finding cites observed source behavior. Statements about consequences are conditional unless a static discrepancy was directly measured. Section 8 maps the findings to tool capabilities.

### F1 · High · Storage cleanup can delete before transfer completes

The settings describe mode 2 as “Ftp then delete” (`src/appSpecific.cpp:1406-1407`, `src/prefs.cpp:771-776`). In `src/utilsFS.cpp:207-228`, the low-space loop conditionally calls `fsStartTransfer`, ignores the result and immediately calls `deleteFolderOrFile`. With FTP/HFS enabled, `src/ftp.cpp:355-384` starts a worker that opens the path later. A busy request can return false, and the path is copied into shared storage before the busy check. With the default flag off (`ESP32-CAM_MJPEG2SD.h:71`), only the transfer call disappears if mode 2 is selected.

There is also no guaranteed progress. `src/utilsFS.cpp:185-197` initializes the oldest path from the first entry before applying the directory filters. Deletion returns no outcome and can return early or fail (`src/utilsFS.cpp:335-375`). If free space stays below the threshold with no removable candidate, the loop can repeatedly block the capture path called from `src/mjpeg2sd.cpp:553`.

**Consequence.** Cleanup can discard the only copy, choose an unintended entry or stall recording. The asynchronous outcome depends on scheduling and storage behavior.

**Recommendation.** Select only eligible closed date directories. Give each transfer an immutable path and a completion result. Allow one owner to delete only after confirmed success in archive mode. Disable that mode when the service is absent. Stop cleanup on failure or exhaustion of eligible candidates and surface a storage-full state.

### F2 · High · Time-lapse finalization can overwrite a pending recording

Parallel time lapse and motion capture are documented in `README.md:116`. The two indexes have separate state (`src/avi.cpp:109-135`), yet both paths borrow `iSDbuffer` and `partName` (`src/mjpeg2sd.cpp:54-61`). Ordinary capture leaves the unwritten tail at the start of the buffer and records its length in `highPoint` (`src/mjpeg2sd.cpp:399-431`). On a later frame, `timeLapse` runs before ordinary frame saving or closure (`src/mjpeg2sd.cpp:634`, `src/mjpeg2sd.cpp:735-765`).

With indexing enabled (`src/avi.cpp:40-41`), time-lapse finalization writes index bytes into that same buffer (`src/mjpeg2sd.cpp:364-380`, `src/avi.cpp:210-233`). The subsequent flush can write those bytes into the ordinary AVI (`src/mjpeg2sd.cpp:415-426`, `src/mjpeg2sd.cpp:446-448`). Starting another time lapse also replaces the name prefix used at normal closure (`src/mjpeg2sd.cpp:276-280`, `src/mjpeg2sd.cpp:332-336`, `src/mjpeg2sd.cpp:486-492`).

**Consequence.** A pending video payload can be corrupted or named with another recording’s timestamp. This sequence needs no simultaneous CPU execution. A mutex around header construction alone cannot preserve a buffer’s contents between calls.

**Recommendation.** Keep names and write positions per recording. Stream each completed index directly from its own storage or use a small dedicated scratch buffer. Test time-lapse completion with a partially filled ordinary buffer and compare the resulting ordinary JPEG bytes with a control run.

### F3 · High · Recording success is inferred from duration

`src/mjpeg2sd.cpp:271-298` announces recording and opens a temporary file without checking the handle. `src/mjpeg2sd.cpp:403-431` counts frames even though the writes return unchecked byte counts. `src/mjpeg2sd.cpp:448-475` and `src/mjpeg2sd.cpp:486-503` write the index and header, seek, rename and log success without establishing that those operations succeeded. The return at `src/mjpeg2sd.cpp:559-561` tests duration alone. The caller ignores it at `src/mjpeg2sd.cpp:761-765`. Time lapse has similar unchecked writes and renaming at `src/mjpeg2sd.cpp:354-382`.

**Consequence.** A short write or failed rename can leave a partial or missing file while statistics and alerts describe a completed recording. The minimum-duration decision and I/O outcome cannot be distinguished by callers.

**Recommendation.** Check open, exact write counts, seek and rename. Represent saved, intentionally discarded and failed outcomes separately. Announce success only after finalization. Retain a recoverable temporary file on failure where feasible, and ensure the camera frame is always released.

### F4 · High · The motion recording switch does not gate the recording decision

`data/MJPEG2SD.htm:1210-1215` describes *Save Capture* as enabling recording on motion. Separate controls update `useMotion`, `doRecording`, `forceRecord` and debug mode (`src/appSpecific.cpp:161-164`, `src/appSpecific.cpp:206-216`). In `src/mjpeg2sd.cpp:300-307` and `src/mjpeg2sd.cpp:662-683`, `doRecording` affects the sampling cadence. Detection can still report daytime motion (`src/motionDetect.cpp:916-925`, `src/motionDetect.cpp:948-975`). The decision at `src/mjpeg2sd.cpp:705-740` combines motion and forced recording without testing `doRecording`.

**Consequence.** With motion enabled, debug off, forced recording off and saving disabled, a positive motion result can still open and write an AVI. Clearing both record flags after a storage warning (`src/mjpeg2sd.cpp:553`) also leaves the motion path available.

**Recommendation.** Separate detection, permission to save motion, explicit manual or dashcam requests, and storage readiness. Use a single transition function to decide start, continue and stop. Specify how disabling saving affects an active clip. Test the transition table before moving the I/O calls out of `processFrame`.

### F5 · High · Resolution metadata and recovery rules disagree

**Measured comparison.** Compared all 25 rows in `src/appGlobals.h:580-606` with little-endian width and height byte pairs in `src/avi.cpp:79-105` and the 25 numeric option values in `data/MJPEG2SD.htm:957-983`. Decoding each byte pair as low byte plus 256 times high byte gives three discrepancies against the firmware table.

| Index and mode | Firmware | AVI | Browser | Source of difference |
|---|---|---|---|---|
| 16 FHD | 1920 × 1080 | **920 × 1080** | 1920 × 1080 | `src/avi.cpp:96` stores `0x98, 0x03` for width. See `src/appGlobals.h:597` and `data/MJPEG2SD.htm:966` |
| 18 P_3MP | 864 × 1536 | 864 × 1536 | **864 × 1564** | `data/MJPEG2SD.htm:964`, `src/appGlobals.h:599`, `src/avi.cpp:98` |
| 19 QXGA | 2048 × 1536 | 2048 × 1536 | **2048 × 1564** | `data/MJPEG2SD.htm:963`, `src/appGlobals.h:600`, `src/avi.cpp:99` |

Both AVI width fields receive the table bytes (`src/avi.cpp:161-165`). The browser derives its display dimensions from label text (`data/MJPEG2SD.htm:2132-2144`). The table-length check in `src/mjpeg2sd.cpp:1212-1215` compares the number of frame-size entries with the sensor enum, leaving row values unchecked.

A related disagreement occurs on camera reset. Normal configuration uses a PSRAM-dependent `maxFS` (`src/mjpeg2sd.cpp:1228-1237`, `src/appSpecific.cpp:556-581`), preparation checks `FRAMESIZE_INVALID` (`src/mjpeg2sd.cpp:1367-1384`), and recovery accepts only indices 0–11 before falling back to VGA (`src/mjpeg2sd.cpp:593-605`). Recovery does not synchronize `fsizePtr` there. The AVI header later uses that index (`src/mjpeg2sd.cpp:471-475`).

**Consequence.** Supported higher-resolution modes can have incorrect container or display metadata. After recovery, the active sensor and recording metadata can diverge. Actual player behavior and sensor support depend on hardware.

**Recommendation.** Serialize width and height from one numeric table, generate or serve the browser modes from it, and use one capability-aware frame-size setter. Commit the effective index after a successful sensor change. Test all rows and reset behavior above SVGA.

### F6 · High · Setting dispatch conflates recognition, validation and application

The two largest functions are `src/appSpecific.cpp:82-675` and `src/prefs.cpp:449-857`. Counting `case murmur3_32(` labels gives 154 and 84 respectively in raw source, 69 and 47 in this build. The switches mix conversion, persistence, hardware commands and file operations. Both ignore the integer conversion result (`src/appSpecific.cpp:95-106`, `src/prefs.cpp:472-481`).

In the frame-size case, a rejected value can produce a warning and still reach the final true return. A sensor failure can occur after assigning the index (`src/appSpecific.cpp:556-581`, `src/appSpecific.cpp:667-675`). The caller then writes the requested string to the vector (`src/prefs.cpp:841-856`), which can later be saved (`src/prefs.cpp:289-309`). Even the unrecognized branch deliberately retains some settings for other builds. Separately, `retrieveConfigVal` accepts no destination size (`src/prefs.cpp:128-139`), while frame-size callers use eight-byte arrays (`src/mjpeg2sd.cpp:593-596`, `src/mjpeg2sd.cpp:1367-1371`).

**Consequence.** Malformed or partially parsed numbers can become zero or a numeric prefix. A saved value can disagree with hardware, and callers cannot express their buffer capacity. Recognized commands, deferred settings and invalid settings need different outcomes.

**Recommendation.** Introduce typed, bounded readers that check the conversion error, consumed input and range. Split the registry into camera, recording, networking and action handlers. Return an explicit outcome and effective value. Keep intentionally deferred settings separate from rejected values. Test persistence after a rejected setting and a failed sensor call.

### F7 · High · Task creation and completion lack a single reliable contract

`src/mjpeg2sd.cpp:1009-1036` allocates several semaphores and starts playback and capture workers. Only the capture handle is explicitly checked there. Playback takes the semaphore indefinitely and notifies the playback handle (`src/mjpeg2sd.cpp:874-891`). `src/streamServer.cpp:398-413` logs the configured worker count without checking creation results. `src/streamServer.cpp:474-487` can accept an asynchronous request and notify a worker based on slot state.

Stop and completion signals are also conflated. `stopSustainTask` gives the task-free semaphore while requesting a stop (`src/streamServer.cpp:345-354`). The worker gives it again after completing the request and clearing `inUse` (`src/streamServer.cpp:379-383`). The waiter consumes one signal without examining the return value (`src/streamServer.cpp:356-364`). The handler rechecks `inUse` at `src/streamServer.cpp:447-456` and `src/streamServer.cpp:469-488`, which limits premature reuse.

**Consequence.** Allocation failure can leave a service advertised without a usable worker. A stale or premature signal can end a wait early and produce a busy response during handover. The flags and notifications need a documented ordering rule.

**Recommendation.** Check every required creation result and unwind partial startup. Publish available slots only when usable. Reserve the free signal for worker completion, associate it with the current request, and wait on the actual state with a deadline. Test low-memory startup, immediate reconnect and delayed cleanup.

### F8 · Medium · Upload destination is mutable between requests

The upload page sends the name in one request and the content in another (`src/setupAssist.cpp:404-412`). The first writes a global path (`src/webServer.cpp:9-14`, `src/webServer.cpp:381-389`). GCC reports at `src/webServer.cpp:387` that formatted output may require up to 134 bytes for a supplied size of 127. The handler ignores the length. Other requests can replace that path (`src/webServer.cpp:197-199`, `src/appSpecific.cpp:694-698`). The upload handler uses it to select firmware or data handling (`src/webServer.cpp:574-595`). The data branch checks receive status but ignores the file-write count (`src/webServer.cpp:625-651`).

**Consequence.** A truncated or superseded name can select the wrong destination or processing mode. Serial handling of individual requests still permits another request between the two steps. A partial data write can appear successful.

**Recommendation.** Bind the destination to the upload operation, validate its full length using the check already present at `src/webServer.cpp:342-348`, and compare expected, received and stored byte counts. Test interleaved file selection, exact-fit names and short writes.

### F9 · Medium · Broad headers and shared state obscure ownership

The main header includes `src/appGlobals.h` at `ESP32-CAM_MJPEG2SD.h:124`. The latter includes the main header and `globals.h` at `src/appGlobals.h:7-12`. Include guards terminate the cycle. Every implementation file inherits the broad platform dependencies at `src/globals.h:32-58`, including storage, networking and update libraries. Even the JSON parser starts with the umbrella header (`src/jsonParser.cpp:10-23`).

Recording controls are exposed together in `src/appGlobals.h:337-357`. The HTTP and WebSocket paths can change plain flags such as `forceRecord` (`src/appSpecific.cpp:206-216`, `src/appSpecific.cpp:820-822`). Capture reads them alongside atomic status flags (`src/mjpeg2sd.cpp:23-45`, `src/mjpeg2sd.cpp:138-142`, `src/mjpeg2sd.cpp:705-708`). A scoped lock on the settings vector does not establish a consistent snapshot of these independent fields.

**Consequence.** The compiler accepts the header cycle, but changes can trigger broad recompilation. Host tests inherit SDK dependencies. Readers must reason about multiple writers and possible inconsistent observations across tasks. The symbol counts in §4.4 establish coupling. Confirming a specific failing interleaving would require further testing.

**Recommendation.** Make board and feature selection a dependency-free input to the other headers. Split configuration, capture, storage and transport interfaces. Give the capture task ownership of its state and pass validated commands or snapshots to it. Keep immutable tables separate from mutable controls.

### F10 · Medium · Two different types share one C++ name

`src/mjpeg2sd.cpp:64-78` defines a global-namespace `MotionCheckState` for retries, stalls and motion status. `src/motionDetect.cpp:714-748` defines another for image buffers, dimensions and history. Xtensa readelf reported `DW_AT_byte_size` values of **24** and **44** respectively for these same-named types in the selected build.

**Consequence.** These different definitions violate the [C++ one-definition rule](https://eel.is/c++draft/basic.def.odr) for a type with external linkage. The static storage of the two instances does not give the type names internal linkage. Separate compilation succeeded. No runtime manifestation was established.

**Recommendation.** Use distinct names such as `CaptureRecoveryState` and `MotionDetectorState`, preferably inside unnamed namespaces. Reserve shared types for a single common definition. Add a cross-translation-unit check to the build.

### F11 · Medium · Nested functions combine policy with device operations

The highest scores arise from different kinds of work. The following judgments use the measurements in §4.3.

| Source and responsibilities | Consequence | Recommended separation |
|---|---|---|
| `src/motionDetect.cpp:482-546`, `src/motionDetect.cpp:549-661`, `src/motionDetect.cpp:663-712` validate buffers, choose regions, traverse blocks in two formats, classify changes and encode a debug JPEG | A change to region boundaries or debug behavior requires tracing nested pixel loops and shared output state | Pass detection parameters explicitly. Isolate geometry, per-format accumulation, classification and debug encoding. Preserve specialized inner loops pending device benchmarks |
| `src/mjpeg2sd.cpp:576-625`, `src/mjpeg2sd.cpp:628-656`, `src/mjpeg2sd.cpp:658-767` combine camera recovery, publication, trigger evaluation, recording and release | A new early return can bypass cleanup or leave a stale UI state | Extract recovery and transition logic. Use a scoped frame owner with one release path |
| `src/mjpeg2sd.cpp:849-891`, `src/mjpeg2sd.cpp:894-930`, `src/mjpeg2sd.cpp:931-974` mix SD synchronization, marker parsing, pacing and final statistics | A boundary case in parsing is hard to exercise without FreeRTOS and a clock | Give the parser a byte span and explicit state. Return a chunk, need-more-data, end or error result. Keep scheduling outside |
| `src/streamServer.cpp:416-469` and `src/streamServer.cpp:470-498` nest routing, HEAD checks, preemption, waiting, async request transfer and HTTP responses | Slot availability and error responses are hard to review independently | Resolve a typed operation first, then acquire a slot and transfer the request through a single owner |
| `src/wifiEth.cpp:430-530` and `src/wifiEth.cpp:534-584` combine initialization, event and polling waits, retries and AP fallback | First connection and reconnect paths can diverge | Isolate connection attempts from the fallback decision. Test both initial and retry status inputs |
| `src/utilsLog.cpp:434-483` and `src/utilsLog.cpp:668-732` separately interpret format flags, width, precision and modifiers | Changing supported conversions can desynchronize argument capture and rendering | Define the supported subset once. Share the format-token reader and round-trip tests, preserving bounded output |

A useful comparison is `src/utilsLog.cpp:1053-1078`. Its CCN of 16 reflects many direct mappings from enum values to labels. Its CogC is 6. Retaining that readable switch is reasonable. A blanket rule to split every function above CCN 15 would divert effort from F1–F4.

### F12 · Medium · Parsing and update results are ambiguous

There are two distinct JSON tasks. The recursive search in `src/jsonParser.cpp:142-214` handles nested responses, with a depth guard and explicit occurrence tracking. Network lookups use it at `src/wifiEth.cpp:903-916`. The flat update parser at `src/webServer.cpp:411-466` handles configuration. It can stop copying a token at capacity while continuing to consume input, apply earlier fields before a later parse failure, and return a Boolean that means an action was found. The HTTP handler replies before parsing the received body (`src/webServer.cpp:543-566`).

**Consequence.** A valid update without an action and a malformed update can both return false. A client cannot reliably distinguish a complete change from a partial one. The two grammars also have different limits and error conventions.

**Recommendation.** Specify the accepted flat grammar and reject oversized tokens explicitly. Separate parse status from optional action and report the first failed key. Validate a bounded batch before side effects, or document per-key results if memory precludes staging it all. Keep nested lookup separate where its semantics differ.

### F13 · Low · Naming and shadowing make data ownership less clear

Functions generally use lower camel case and feature macros use upper snake case. Some identifiers obscure type or lifetime. `fsizePtr` is an integer index (`src/mjpeg2sd.cpp:41`, `src/mjpeg2sd.cpp:790-793`). `THIS_ACTION` is a mutable atomic (`src/appSpecific.cpp:25`). `RESIZE_DIM` is a runtime field selected using PSRAM size (`src/motionDetect.cpp:716-719`, `src/motionDetect.cpp:750-753`). GCC reports that the parameters in `src/appSpecific.cpp:82` and `src/appSpecific.cpp:691` shadow the file buffers in `src/appSpecific.cpp:15-16`, used by `src/appSpecific.cpp:677-689`.

**Consequence.** A reader can mistake an index for a pointer, a runtime setting for a constant or an argument for shared storage. Shadowing alone does not establish incorrect behavior.

**Recommendation.** Prefer `frameSizeIndex`, `audioActionState` and `resizeDimension`. Give request-local values and shared buffers distinct names. Rename internal symbols incrementally while preserving persisted keys, HTTP names and file formats.

### F14 · Low · Dead code includes confirmed branches and conditional candidates

| Evidence | Interpretation and consequence | Recommendation |
|---|---|---|
| `src/mjpeg2sd.cpp:440-442` and `src/mjpeg2sd.cpp:524-528`, also `src/mjpeg2sd.cpp:936-946` | Each unsigned duration is forced to at least one, making the later zero fallback unreachable. The duplicate check obscures the rounding policy | Choose one guard. If genuine zero elapsed time should be visible, preserve it separately from the safe divisor |
| `src/mjpeg2sd.cpp:770-779`, `src/mjpeg2sd.cpp:999-1005`, `src/streamServer.cpp:366-386` | There is no ordinary exit from these unconditional loops to the trailing self-delete. It can mislead readers about shutdown | Document external task deletion or implement an explicit stop path if cooperative shutdown is required |
| `src/appSpecific.cpp:800-806` and `src/wifiEth.cpp:103-109` | GCC flags `getPeripheral` and `getWifiMode` as unused. Tracked-source name searches found only their definitions. The helper bodies add maintenance work | Confirm against supported feature builds, then remove or intentionally integrate them |
| `src/appSpecific.cpp:1232-1247`, `src/appSpecific.cpp:1256-1258`, `src/appSpecific.cpp:1284-1287` | GCC also flags `downloadAvi`. Its caller exists under `INCLUDE_TGRAM`, disabled at `ESP32-CAM_MJPEG2SD.h:72`. Deleting it would break the optional integration | Guard the helper with the same feature condition and compile the enabled variant |

## 6. Duplication and documentation

### F15 · Medium · Repeated algorithms and UI fragments can drift

**Measured method.** Scanned the 27 raw implementation files as one corpus and the three web assets as another. For each file, trimmed line edges, excluded empty lines, lines starting with `//`, `/*`, `*`, `#` or `<!--`, and standalone `{`, `}` or `};`. Compared all ten-line windows of the remaining text, including within files. Kept each matching occurrence pair once at its earliest matching position and extended it to the longest consecutive match. Inline comments and internal whitespace remained significant. This produced **three implementation pairs and 17 web pairs**. Counts include repeated markup. They are sensitive to formatting, can overlap and are unsuitable for inferring a percentage of duplicated code.

| Exact matched ranges | Retained lines | Consequence and recommendation |
|---|---:|---|
| `src/motionDetect.cpp:253-275` and `src/motionDetect.cpp:300-318` | 17 | RGB and generic rescaling duplicate coordinate and edge logic. Extract a shared inline coordinate calculation and compare output at image edges before optimizing |
| `src/motionDetect.cpp:582-598` and `src/motionDetect.cpp:641-657` | 14 | Grayscale and RGB duplicate change classification and overlays. A threshold fix can reach only one format. Share the block decision and test equivalent inputs |
| `src/appSpecific.cpp:33-52` and `src/prefs.cpp:400-419` | 13 | Hash helpers share a prefix and then differ in byte casts at `src/appSpecific.cpp:53-68` and `src/prefs.cpp:420-435`. High-bit bytes can differ where plain char is signed. Consolidate the constexpr helper, specify unsigned-byte semantics and test all registered keys |
| `data/Auxil.htm:518-769` and `data/MJPEG2SD.htm:518-769` | 169 | Shared styling makes visual fixes easy to miss in one page. Generate both pages from shared style inputs if adding a separate device request is undesirable |
| `data/Auxil.htm:1265-1308` and `data/MJPEG2SD.htm:1925-1968` | 32 | Shared range and navigation logic can drift. Move common behavior into the existing shared script loaded at `data/Auxil.htm:1351` and `data/MJPEG2SD.htm:2576` after checking initialization order |

The table includes every implementation pair and two illustrative web pairs. Matching text alone cannot establish that an abstraction will be cheaper or faster on an ESP32.

### F16 · Medium · Setup documentation and deployed assets can diverge

The README gives useful measured-device context, installation steps and operating modes (`README.md:42-69`, `README.md:72-99`, `README.md:104-122`). The minimum core in `README.md:75` agrees with `src/globals.h:7-11`. The AVI layout comment at `src/avi.cpp:8-34` is a valuable starting point for binary-format tests.

Two setup details are stale. `README.md:76-78` names Freenove as the S3 default, while `ESP32-CAM_MJPEG2SD.h:32-35` selects `CAMERA_MODEL_ESP32_S3_CAM`. These boards share pin definitions at `src/camera_pins.h:339-389`, so this is a documentation discrepancy with no demonstrated wiring failure. `README.md:282` names an absent `appConfigs.h` for autofocus. The flag is in `ESP32-CAM_MJPEG2SD.h:89`.

Additionally, `README.md:93-95` describes automatic asset downloads. `src/appGlobals.h:113` points to the upstream `s60sc` master branch. `src/setupAssist.cpp:100-108` and `src/setupAssist.cpp:140-146` obtain the script and page using that path. This checkout is from the `ludvigt3` fork.

**Consequence.** A maintainer can follow the wrong setup instructions or reproduce the firmware with a different browser interface. The deployed bytes were not inspected.

**Recommendation.** Correct the board and autofocus references. Publish compatible UI assets with each release or pin their revision. Document how to install local copies and verify the UI version. Add a task ownership table and a recording state diagram for maintainers.

## 7. Testability and maintenance plan

### F17 · Medium · Regression protection is difficult to reproduce

No automated test suite, test runner configuration or CI workflow was identified in the 46 tracked files at this revision. A search for common C++ test declarations and framework includes also found none. The README describes browser testing in `README.md:99`. External or manual tests may exist. Coverage is **unknown**.

`src/motionDetect.cpp:745-766` keeps static history and allocates from PSRAM. `src/mjpeg2sd.cpp:564-625` obtains frames, reads time and invokes driver recovery directly. `src/utilsFS.cpp:207-228` invokes the real filesystem and transfer service. These dependencies make failures and state resets hard to repeat on a development host. The explicit inputs of `checkedImageBytes` at `src/motionDetect.cpp:455-461` provide a useful model.

**Recommended sequence and acceptance checks** are proposals. None of the following behavioral tests was executed.

| Order | Change and test boundary | Observable success condition |
|---|---|---|
| 1 | F1–F3. Simulate storage and transfer results. Interleave time lapse with regular recording. Inject failed open, short write, failed seek, failed rename and exhausted cleanup candidates | No deletion before successful archival in mode 2. Cleanup terminates. No false success. Every saved JPEG and index offset matches a known fixture |
| 2 | F4–F6 and F12. Test a pure recording transition function, settings converters and generated resolution tables | Motion-only saving obeys the switch. Manual and dashcam behavior follows a documented policy. Invalid updates leave effective settings unchanged. All 25 sizes agree |
| 3 | F7–F11. Use a fake clock and task adapter for delayed stop, stale completion and worker creation failure. Feed playback split headers and motion images of known content | No unavailable worker accepts a request. Each retained frame is released exactly once. Split chunks reproduce the original bytes. Pixel results match before and after refactoring |
| 4 | F13–F17. Add compile checks for the baseline, S3, auxiliary and selected FTP, Telegram and audio variants. Run device checks for memory, timing and SD behavior | All supported variants compile with documented dependencies. Review new warnings and track complexity by function. Verify reconnect, recording, playback and setup on representative hardware |

## 8. What a conventional analyzer could detect

**SonarQube was not run.** The following mapping is an informed prediction for a configured C++ analyzer with the correct build settings. Rules, quality profiles, supported languages and preprocessing determine actual coverage. A warning about a line and a conclusion about product behavior require different evidence.

| Findings | Plausible automated signal | Additional reasoning or verification |
|---|---|---|
| F1–F4 | An ignored result, repeated condition, loop or complex function may be flagged | The order of worker completion and deletion, lifetime of an unwritten buffer, meaning of “saved” and the browser’s recording contract span modules. Trace scenarios and inject failures |
| F5 | Magic numbers or repeated tables may attract rules | Compare little-endian byte values with the sensor model and browser labels. Check reset behavior on supported hardware |
| F6, F8, F12 | Complexity, unchecked conversions, risky string APIs or discarded return values. GCC specifically diagnosed the path truncation | Decide when persistence is valid, whether multi-request state may change, and how partial updates should be reported |
| F7, F9, F10 | Global state, include dependencies and missing checks may surface. A cross-unit checker could find incompatible type definitions | FreeRTOS signal ordering and ownership require the task model. A single-unit analyzer can miss the type conflict. Compare definitions and debug layouts |
| F11, F13, F14 | Complexity, length, nesting, shadowing, naming rules, unused static functions and unreachable branches are common candidates | Distinguish predictable switches from deeply nested work. Rebuild with optional features before deleting helpers. Review names against actual units and lifetimes |
| F15 | Token-based duplication detection can find sufficiently long repeated blocks in languages it indexes | The custom line scan has different thresholds. Mixed HTML, CSS and inline JavaScript may be segmented differently. Weigh performance and deployment costs before merging |
| F16, F17 | Documentation density and imported coverage reports can be tracked if configured | A normal code scan cannot establish README accuracy, deployed asset compatibility, external test existence or on-device coverage |

## 9. Reproduction notes and limitations

1. Check out the revision in the heading. Generate or obtain the Arduino build commands for the target in §4.1. Use the same core, compiler and feature flags. Record any differences before comparing scores.
2. Select compilation database entries for the sketch and `src/*.cpp` only. Replace generated sketch-copy paths with the corresponding sources. Compile into a scratch directory with the warning flags in §4.1. For the unexpanded sketch add `-x c++ -include Arduino.h`.
3. For each entry retain include paths, target flags and definitions, remove `-c`, `-MMD` and the object destination, and run `-E -fdirectives-only`. Allocate one empty row per original source line. A GCC line marker sets the current filename and next line number. For nonempty output belonging to that primary file, restore the original line at that position. Advance line numbers on ordinary lines. Keep the resulting files together in a fresh `active/` directory.
4. Run the following commands with the matching tool versions. In Lizard’s headerless CSV the one-based columns for NLOC, CCN, span, name, start, end and CogC are 1, 2, 5, 8, 10, 11 and 12. For dependencies retain the defining and referring object filenames, match raw symbol names, discard self-references and deduplicate ordered pairs.

```sh
python3 -m lizard -Ecognitive --csv active > functions.csv
xtensa-esp32-elf-nm -A -P -g obj/*.o > symbols.txt
xtensa-esp32-elf-readelf --debug-dump=info obj/mjpeg2sd.cpp.o obj/motionDetect.cpp.o
git grep -n -E 'getPeripheral|getWifiMode|downloadAvi' -- '*.cpp' '*.h' '*.ino'
```

**Limits of inference.** Only one target and its enabled paths were compiled. The FTP reasoning includes a manually inspected optional branch. Header-defined code, expanded macro bodies, SDK internals, browser scripts and supplemental sketches are excluded from function metrics. Static scores are tool-specific. Separate object compilation cannot establish link success or runtime behavior. The review did not execute a browser, measure resource consumption or timing, exercise hardware, collect coverage, or perform a SonarQube scan. No maintainability index, debt estimate or predicted defect rate was inferred.

The appropriate baseline for future comparisons is the same revision procedure, target and tool versions, accompanied by the behavior checks in §7. A lower complexity score alone would not demonstrate that recordings survive storage failures.
