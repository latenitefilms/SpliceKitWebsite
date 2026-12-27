# Release Notes

### 4.2.1 (Build 5)

**🎉 Released**
- 27th December 2026

**🎚️ Roles Based Mixer**

- **Playback mute and undo fixes.** The mixer refreshes playback when it detects a mute change, including after switching projects or showing hidden mixes. Undoing or redoing a mixer change keeps playback running.
- **Convert to Native Mix.** Rechecks differences while Final Cut Pro finishes updating the copy, accounts for renumbered title styles, keyword capitalization changes, and reordered Audio Unit parameters with unique IDs, and verifies title and note text, clip placement and timing, connected storyline ordering, and whether a new compound clip moved, changed size, or faded. Listen to the copy before sharing it.
- **Faders and [CommandPost 3](https://commandpost.fcp.cafe/).** Quiet levels are checked more precisely, switching projects clears queued strip controls, fader touches and releases take priority when the queue fills, and the display can show **Mute?** for an unconfirmed mute.

**🐞 Bug Fixes**

- **Lua and the control server.** The Lua panel recognizes bare expressions and incomplete multiline input and runs syntax checks and resets off the main thread. Nested Lua requests and failing result formatters return errors safely, invalid UTF-8 is handled cleanly, existing folder watches are preserved if a replacement fails to start, and each plug-in’s ID is cleared after loading. The local control server closes a connection if its first request is malformed.
- **Audio automation and timeline imports.** The bridge rechecks clip and audio-channel ownership after writing a volume keyframe and reports when recovery cannot be confirmed. Both MCP servers match the native silence and low-level tolerances. OTIO imports keep each title’s text and styles separate, and lost or timed-out FCPXML imports are flagged as uncertain so you can inspect the project before retrying.
- **SpliceKit Patcher 4.2.1 (Build 5).** Adds the local network usage description and Bonjour service for Vision Pro preview while preserving existing entries. Bridge builds treat compiler warnings as errors by default and check all linked architectures for unresolved `SpliceKit`, `SKEdit`, and `SKBatchSummary` helpers.

Thanks to [Brian Cassin](https://github.com/bcassin) of InnerParakeet for [PR #8](https://github.com/latenitefilms/SpliceKit/pull/8). Physical hardware faders remain unverified.

[Download SpliceKit v4.2.1 (Build 5)](https://github.com/latenitefilms/SpliceKit/releases/tag/4.2.1-build-5) · [Installation guide](https://github.com/latenitefilms/SpliceKit/blob/4.2.1-build-5/README.md#install-splicekit)

---

### 4.2.0 (Build 4)

**🎉 Released**
- 23rd December 2026

**🎚️ Roles Based Mixer**

- **Built in on Apple silicon.** Mix roles, subroles and the master bus directly in your timeline. Choose **Splices → Roles Based Mixer → Show Role Mixes**, then press **Command-8** to open the mixer beside the viewer. You’ll find the illustrated manual under **Roles Based Mixer Help**, even when you’re offline.
- **Upgrading from the plug-in?** SpliceKit keeps your saved mixes and your on/off setting, and skips the older plug-in. The mixer is on by default for new users. While it’s enabled, **Command-8** opens the mixer in place of Final Cut Pro’s Audio Enhancements.
- **Hardware faders through [CommandPost 3](https://commandpost.fcp.cafe/).** Control eight strips at a time, switch banks, adjust levels and pan, solo or mute roles, and start or stop playback. Arm a strip to record automation in the current project. Hardware control is off by default. Open **CommandPost Setup Help** in the mixer menu for [setup and control mappings](https://github.com/latenitefilms/SpliceKit/tree/4.2.0-build-4/Sources/RolesBasedMixer#hardware-faders).

**🐞 Bug Fixes**

- Projects with gaps or custom audio roles can play again. **Show Role Mixes** preserves the project’s duration. Hiding mixes and bypassing effects now respect saved settings.
- **Duplicate**, **Snapshot** and **Convert to Native Mix** now follow the correct project copy and carry over its mixes.

Thanks to [Brian Cassin](https://github.com/bcassin) of InnerParakeet for [PR #7](https://github.com/latenitefilms/SpliceKit/pull/7). We adapted hardware control from [Roles Based Mixer 1.2.2](https://github.com/InnerParakeet/roles-based-mixer/tree/v1.2.2) and tested it with simulated controls and CommandPost 3.2.3’s DAW Bridge code. Physical hardware remains unverified.

[Download SpliceKit v4.2.0 (Build 4)](https://github.com/latenitefilms/SpliceKit/releases/tag/4.2.0-build-4) · [Installation guide](https://github.com/latenitefilms/SpliceKit/blob/4.2.0-build-4/README.md#install-splicekit)

---

### 4.1.0 (Build 3)

**🎉 Released:**
- 20th December 2026

**⚠️ Before You Update:**
- Move any copy of the 4.0.1 audio ducking example out of `~/Library/Application Support/SpliceKit/lua/auto/` before launching the enhanced editor. It can run at startup and silence an entire clip. Updates preserve your existing scripts. Use the patcher’s **Migration Guide…** to [switch to the versioned example and helper together](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#updating-lua-examples).

**🔨 Improvements:**
- **Installation and recovery**. New installations and rebuilds require internet access and [Apple’s Command Line Tools or Xcode](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#apple-command-line-tools) to build a verified setup helper, with guided installer prompts and recovery instructions. Update, Repair and Restore work without a compiler. Keep any recovery folder shown after an interrupted replacement; Uninstall moves only the selected enhanced editor to the Trash. See [Setup and recovery](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#updating-or-removing-splicekit).
- **Roles Based Mixer 1.1**. Turning the mixer off now saves and hides verified mixes as projects open, and turning it on restores them; a pending restore keeps its saved mute and shows **M!** on the strip. Convert to Native Mix works on a confirmed duplicate, places subroles inside the compound and roles outside, and stops before any compound edit if it cannot read a connected clip or a subrole’s parent role. This [optional plug-in](https://github.com/latenitefilms/SpliceKit/tree/4.1.0-build-3/Plugins/RolesBasedMixer) installs separately on Macs with Apple silicon; keep the original project, review the conversion report and listen to exports. Thanks to [Brian Cassin (bcassin)](https://github.com/bcassin) of InnerParakeet for [PR #6](https://github.com/latenitefilms/SpliceKit/pull/6).
- **Audio automation**. Both MCP servers can write a linear volume keyframe at the playhead and verify the stored key and curve, stopping on an unconfirmed write instead of falling back to a constant volume. The standalone mixer requires a compatible bridge and disables stale controls after a lost connection.
- **Transcripts**. Format 4 transcripts remain readable. [Transcribe the current timeline again](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#text-based-editor) before deleting or moving words or removing pauses; untranscribed speech stays protected through later edits.
- **Editing safeguards**. Preview Command Palette requests with Tab and confirm with Return. Timeline ranges are marked like Final Cut Pro In/Out and verified on read-back, preserving snapping and empty-selection state. Batches and deferred edits stay bound to the project and selection they were submitted for and report progress for each action. SpliceKit leaves insufficient-media transition prompts to you. Transcript and scene edits require precise change timestamps on local APFS for the original media. See [Before applying an edit](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#before-applying-an-edit).
- **Interchange**. FCPXML and OpenTimelineIO imports distinguish acceptance from confirmed import. Exports create a new file by default; replacing an existing file requires explicit permission, and the [replaced file is kept](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#recovering-a-replaced-export) in a hidden folder beside the output.
- **Preferences**. Setup and startup leave Final Cut Pro’s Cloud Content preferences unchanged.
- **SpliceKit Patcher 4.1.0 (Build 3)**. The patcher and developer commands coordinate changes across editions and verify each replacement before retiring the previous files. See [Developer deployment and recovery](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/README.md#developer-deployment-and-recovery) and the full [changelog](https://github.com/latenitefilms/SpliceKit/blob/4.1.0-build-3/CHANGELOG.md).

---

### 4.0.1 (Build 2)

**🎉 Released:**
- 18th December 2026

**🔨 Improvements:**
- **Localised Final Cut Pro menus**. SpliceKit now finds menu commands in all supported languages, including the View menu used by the frame rate meter. Thanks to [p0page](https://github.com/p0page) for [PR #4](https://github.com/latenitefilms/SpliceKit/pull/4).
- **Roles Based Mixer**. Mix audio on role, subrole and master busses without creating compound clips. This optional plug-in is [installed separately](https://github.com/latenitefilms/SpliceKit/tree/4.0.1-build-2/Plugins/RolesBasedMixer) and requires an M-series Mac running macOS 14 or later. Follow-up fixes improve the mixer’s stability, security and thread safety. Thanks to [bcassin](https://github.com/bcassin) / InnerParakeet for [PR #5](https://github.com/latenitefilms/SpliceKit/pull/5).
- **SpliceKit Patcher**. Developer ID builds now include secure timestamps when signing bundled executables that use the hardened runtime.

---

### 4.0.0 (Build 1)

**🎉 Released:**
- 24th November 2026

**⚠️ Important Changes:**
- This is now a **fork** of the official repo by [elliotttate](https://github.com/elliotttate), maintained by FCP Cafe.
- Like CommandPost v2, you need to have a paid LateNite application installed to use this fork of SpliceKit.
- The cheapest options are [ScriptStar](https://scriptstar.fcp.cafe), [Fast Collections](https://fastcollections.fcp.cafe), [Gyroflow Toolbox](https://gyroflowtoolbox.fcp.cafe), [LUT Robot](https://lutrobot.fcp.cafe), [News Import](https://newsimport.fcp.cafe), [Recall Toolbox](https://recalltoolbox.fcp.cafe) and [Transfer Toolbox](https://transfertoolbox.fcp.cafe) - all **USD$9.99**.
- You can find a list of all LateNite's applications on the [Mac App Store](https://apps.apple.com/au/developer/latenite-films-pty-ltd/id1652018641).
- Alternatively, you can download the latest code from GitHub and build yourself.

**🔨 Improvements:**
- **Final Cut Pro 13.0 and Creator Studio 13.0 support**. Clip copy and paste work with the updated pasteboard. SpliceKit keeps transitions when Final Cut Pro ripple-trims the clips to make room. Creator Studio launches with bundled MotionVFX content. Online MotionVFX downloads are unavailable in the patched copy.
- **Safer transcript editing**. Delete Silences preserves stills, graphics and footage that could not be transcribed. Parakeet finishes a batch when one clip has unreadable audio. Final Cut Pro Native transcription works on Final Cut Pro 12.3 and 13, including edits drawn from different portions of the same source.
- **Editing fixes**. Photos imports work again, the inspector stays populated after switching back to Final Cut Pro, and skimming with snapping enabled no longer crashes Intel Macs. Viewer, timeline and inspector screenshots now use ScreenCaptureKit.
- **14 optional Editor Toolkit plug-ins**. Shubham Pratap’s toolkit adds RAW inspector controls, grade-layer locking, topmost-clip editing, waveform audio sync, flip controls, playback frame-rate monitoring and vertical-workspace improvements.
- **Native Swift MCP server**. The app includes 189 editing tools, 10 resources and seven prompts. Set Up MCP for a Project… creates a client configuration. FCPXML and single-timeline OTIO JSON import work natively. Other interchange formats can use the optional external adapter, and Gemma connects to a separately started local server.
- **A Swift-only public installation workflow**. The patcher handles installation, updates, rebuilds and removal. Switching from upstream v3.3.9 takes a one-time installation of the LateNite edition. The patcher checks locally for one of 15 eligible paid LateNite apps from the Mac App Store.
- **BRAW and crash reporting have changed**. Use BRAW Toolbox for `.braw` footage. Updating removes SpliceKit’s old BRAW plug-ins. Sentry and Sparkle have been removed, and Share Logs gives you control over uploading diagnostics.

---

### 3.3.9

**🎉 Released:**
- 30th August 2026

**🔨 Improvements:**
- LiveCam audio reliability and monitoring
- Adds a responsive dBFS microphone meter with peak hold and clipping indication.
- Adds optional Logitech MX Master 4 haptics through the included Logi Options+ plugin source.
- Improves Smooth Scroll using FCP’s native playhead with safer state restoration.
- Keeps long green-screen sessions bounded with pooled mask buffers and adaptive inference.

**🐞 Bug Fixes:**
- Fixes crackling with mono USB microphones such as the Shure MVX2U by preserving the native capture format.
- Fixes meters that appeared but stayed frozen with variable Core Media buffer layouts.

---

### 3.3.8

**🎉 Released:**
- 28th April 2026

**🐞 Bug Fixes:**
- Crash fixes from Sentry triage: silences false-positive 'FCP terminated shortly after launch' Sentry events on normal user quits.
- Suppresses Xcode CLT prereq from crash dashboards.
- Ships `whisper-transcriber` so the Whisper `large-v3` / `large-v3-turbo` engines in the social captions panel actually work.
- Hardens `NSTask` termination handling in transcript/caption transcription paths.
- Fixes a playhead-overlay `UAF` during timeline teardown.
- Rejects malformed `RPC` params instead of crashing.
- Fixes a string-argument crash in `system.callMethodWithArgs`.

---

### 3.3.7

**🎉 Released:**
- 25th April 2026

**🔨 Improvements:**
- Continues the Apple Immersive/BRAW work-in-progress with safer immersive preview decoding, reduced-resolution playback handling, fisheye/equirect preview improvements, native viewer state hardening, and crash fixes for affected users.

---

### 3.3.6

**🎉 Released:**
- 24th April 2026

**🔨 Improvements:**
- Adds Whisper large-v3 CoreML transcription for the social captions plugin (engine picker with Parakeet v3, Whisper large-v3-turbo, and Whisper large-v3; models download on first use).
- Adds Sentry Logs support.

**🐞 Bug Fixes:**
- Fixes caption positions resetting to center on FCP relaunch by running the persisted-caption repair headlessly when the panel isn't open.

---

### 3.3.5

**🎉 Released:**
- 24th April 2026

**🔨 Improvements:**
- Adds the Siri-style command palette with voice dictation.
- Polished liquid-glass layout and single-selection handling.
- Immersive Blackmagic RAW preview support.
- Patcher diagnostics/Sentry runtime hardening.

---

### 3.3.4

**🎉 Released:**
- 23rd April 2026

**🐞 Bug Fixes:**
- Fixes the patcher update path on existing modded installs by rebuilding SpliceKit.
- Framework cleaned before signing, avoiding recursive framework symlink loops that caused the installer to fail at Re-signing application.
- Also re-signs nested SpliceKit bundles during patch/update and makes `xattr` clean-up non-fatal so harmless attribute clean-up issues do not abort the install.

---

### 3.3.3

**🎉 Released:**
- 23rd April 2026

**🐞 Bug Fix:**
- Fixes the patcher signing path for existing modded installs so nested SpliceKit bundles, framework, and app wrapper are re-signed correctly during rebuilds and updates.

---

### 3.3.2

**🎉 Released:**
- 21st April 2026

**🐞 Bug Fixes:**
- Fixes Blackmagic RAW thumbnail crash when third-party Media Extensions are installed.
- Restores LiveCam camera/microphone access.
- Fixes rare installer signing failures from stray extended attributes.
- Adds build-time guards against undefined `SpliceKit_` symbols.

---

### 3.3.1

**🎉 Released:**
- 21st April 2026

**🔨 Improvements:**
- Adds a Vision Pro preview panel, Bonjour discovery for `_ivtpreviewclient._tcp`, MCP bridge additions for the Vision Pro tools, and the Resolve Immersive BRAW reverse-engineering notes.

**🐞 Bug Fixes:**
- Fixes crash-on-launch regression in `v3.3.0`. The SpliceKitBridgeMetadata module had its declaration and call site committed but its implementation file was never included in the build, so the safe-install block jumped to `0x0` during Final Cut Pro's `didFinishLaunching` fanout.

---

### 3.3.0

**🎉 Released:**
- 21st April 2026

**🔨 Improvements:**
- New icon by the amazing [Matthew Skiles](http://matthewskiles.com). 🥳
- Wider Wizard layout so the update buttons fit correctly when updating.
- **Launch Final Cut Pro** button improvements. Thanks for reporting Jonny!
- Help button now opens the website.
- Switched Sparkle from a vendored framework to Swift Package Manager for easier updating.

---

### 3.2.10

**🎉 Released:**
- 21st April 2026

**🔨 Improvements:**
- Smooth Scroll (Splices menu) now respects the Continuous Scrolling preference.
- The gate was reading a rate-derived property (`keepsPlayheadCenteredDuringPlayback`) that is only true during fast-forward/rewind, so normal-rate playback was silently skipping the 120Hz centred takeover and feeling jerky.
- Swapped to `scrollDuringPlayback` backed by `FFScrollDuringPlaybackKey` — Continuous Scrolling ON engages our smooth centered path, OFF leaves FCP native edge-tracking intact with a smooth 120Hz overlay line on top.

**🐞 Bug Fixes:**
- Fixes a first-install crash in the Overview bar where the renderer could hit a half-built collection synchronously; both entry points now defer via `performSelector`.

---

### 3.2.9

**🎉 Released:**
- 21st April 2026

**🔨 Improvements:**
- Smooth Scroll (on by default in Splices menu).
- 120Hz centered-playback path replaces Final Cut Pro native 24/30Hz step scroll: clip view now slides continuously under a stationary playhead line on ProMotion displays instead of hopping sideways once per source frame.
- Implemented via `CADisplayLink-driven clipView.setBoundsOrigin + reflectScrolledClipView`, with `TLKScrollingTimeline` paused for the duration of playback so Apple step-centering does not fight the smooth path.
- Filmstrip and anchored-clip layer updates are also suspended during active pinch/marquee/scrollbar drag via `TLKEventHandlerDid{Start,Stop}TrackingNotification` and a swizzle on `TLKTimelineHandler.magnifyWithEvent` - removes the cell-rebuild hitch you used to see when zooming.
- Apple's hidden `TLKOptimizedReload` fast path is enabled via a getter swizzle.
- Fixes MCP bridge event-frame contamination (events are now opt-in; bridge client skips notifications), async `command.completed` now reports `status:error` for normal RPC failures, per-fd serial write queues keep RPC replies and events ordered without byte interleave, and the overview bar tears down its notification observers on uninstall.
- Toggle Smooth Scroll from **Splices > Smooth Scroll** or via the `timelinePerformanceMode` bridge option.

---

### 3.2.8

**🎉 Released:**
- 21st April 2026

**🔨 Improvements:**
- Inline timeline overview bar sits below the ruler and shows a scaled-down view of the whole project, color-coded by lane.
- Click or double-click anywhere to jump the playhead; drag the visible-region rectangle's body to pan the main timeline or its edges to zoom.
- Uses FCP's own `FFAnchoredCollectionImageCreation` renderer (the same one the Touch Bar overview uses) so lanes match FCP's internal representation exactly.
- All redraws are event-driven — `CADisplayLink` during playback (matches 60Hz / 120Hz ProMotion display refresh), `TLKPlayheadViewFrameDidChangeNotification` for scrub or step, `FFSequenceEditedNotification` for edits — zero CPU when idle.
- Toggle from **Splices > Overview** menubar, or via the `timelineOverviewBar` bridge option.

---

### 3.2.07

**🎉 Released:**
- 19th April 2026

**🔨 Improvements:**
- HEVC MP4s tagged hev1 (Dolby Vision, DV.HDR10+ WEB-DLs, and other tool-transcoded HEVC material) now import into Final Cut.
- Previously those files showed up as unimportable because AVFoundation / QuickTime / Final Cut only decode HEVC muxed with the hvc1 sample-entry tag.
- SpliceKit now detects hev1 at import time and retags the file using an APFS clonefile() COW snapshot plus a 2-byte edit to the moov box — no stream-copy remux required, no extra disk space consumed, a few seconds even on 19 GB files. The original file on disk is untouched; only the clone is modified.

---

### 3.2.06

**🎉 Released:**
- 19th April 2026

**🔨 Improvements:**
- Shadow-remux now handles h264, hevc, av1, and prores Matroska sources (previously VP9/VP8 only), with audio transcoded to AAC when the source codec can't go into MP4.
- HEVC gets the hvc1 sample-entry tag so Final Cut actually decodes Main-10 MKVs.
- Subtitle and attachment tracks are dropped from the mux.
- B-frame-safe CFR timestamp rewrite preserves h264/hevc/av1 display order.
- Media Import 'Processing files for import...' no longer stalls on folders with unrelated files — the hook short-circuits non-Matroska extensions and uses a deterministic shadow path so the same source is never remuxed twice.
- Menu renamed from Enhancements to Splices; Debug dropdown hidden from the menu bar.

---

### 3.2.05

**🎉 Released:**
- 19th April 2026

**🥳 New Features:**
- **MKV / WebM imports** — drop `.mkv` or `.webm` files onto Final Cut and SpliceKit generates a shadow `MP4` remux on the fly so Final Cut Pro sees a native container while the original file stays untouched on disk. Highest Quality toggle for URL imports — new checkbox in the Import URL dialog fetches the highest available resolution from YouTube / Vimeo (1080p, 1440p, or 4K via `VP9` / `AV1`) instead of YouTube's 720p progressive-mp4 cap; leave it off for the fast path.

**🔨 Improvements:**
- **URL import reliability** — fixes an FCPXML parse failure when downloaded filenames contain ampersands or other XML-reserved characters (e.g. 'PS5 & PS5 Pro'), replaces the misleading twin-percent progress HUD with a single smooth readout, and vertically aligns the spinner with its label.
- **Share Logs** — one-click upload of the latest Final Cut Pro crash log plus SpliceKit logs to filebin.net, added to the Patcher status panel.
- LiveCam mask kernel dispatch and shader-coordinate fix resolves subject-lift / green-screen edge artifacts on some machines.
- BRAW settings inspector locks to dark appearance to match FCP's other inspectors.
- Points the bundled `.mcp.json` at the `mcp-setup venv` interpreter so Claude Desktop MCP works without hand-editing Python paths.

---

### 3.2.04

**🎉 Released:**
- 18th April 2026

**🥳 New Features:**
- **LiveCam** — native webcam booth that records direct to your Library or active timeline without leaving Final Cut Pro. Live preview with looks, color/exposure/contrast/saturation/temperature/sharpness/glow adjustments, audio meter, mirror, date/time stamp overlay, and Library / Timeline placement (Append, At Playhead, or Connected Above). Subject-lift green screen uses Visions `VNGenerateForegroundInstanceMaskRequest` (macOS 14+) for a tight, edge-aware matte that works on people and objects, with a custom Metal pipeline that runs joint-bilateral edge refinement, signed choke, temporal smoothing, spill suppression, and light wrap every frame; falls back to person segmentation on macOS 12-13.
- **Transparent recording** — pick "Transparent" as the green-screen color and LiveCam writes ProRes 4444 with a real alpha plane via `CIRenderDestination` + `kVTCompressionPropertyKey_AlphaChannelMode`, so the clip drops onto your timeline ready to composite without an external keyer. Open via the LiveCam toolbar button, the Enhancements menu, the Command Palette, or `liveCam.show` / `open_livecam`.

**🔨 Improvements:**
- URL import now auto-discovers `yt-dlp` and `ffmpeg` from your login shell PATH and symlinks them into the SpliceKit tools dir at install time, so Homebrew installs work without `make url-import-tools`.
- Fixes scroll dead space in the Captions panel.

---

### 3.2.03

**🎉 Released:**
- 18th April 2026

**🥳 New Features:**
- **URL import workflow** — pull remote media straight into your library or timeline. Supports direct `.mp4`/`.mov`/`.m4v`/`.webm` links plus YouTube VOD URLs. Access via the Command Palette (**Import URL to Library** / **Import URL to Timeline**), Lua, or MCP (`import_url`, `import_url_status`, `cancel_import_url`). Three placement modes: import-only, insert at playhead, append to end. Async downloads with live progress, cancellation, and a clear guard against live streams. Requires `yt-dlp` and `ffmpeg` on PATH — run `brew install yt-dlp ffmpeg` and `make url-import-tools` to wire them in. Thanks to @JT-Apps (#40).

---

### 3.2.02

**🎉 Released:**
- 18th April 2026

**🐞 Bug Fixes:**
- Fix jerky Effects browser category sidebar scroll on installs with many effects. Every row vended during scroll was re-filtering the full effect registry with ~10k locale-aware string comparisons per frame (via FFBKEffectLibraryFolder.items → FFEffect.userVisibleEffectIDs → bsearch); those results are now cached per-folder and invalidated on effect-registry notifications.

---

### 3.2.01

**🎉 Released:**
- 18th April 2026

**🥳 New Features:**
- Native Blackmagic BRAW Color Grading. New BRAW Settings inspector menu modeled after FCP's ProRes RAW panel — Gamma / Gamut / Color Science Gen, ISO / Color Temp / Tint / Exposure / Analog Gain, full tone curve (Saturation, Contrast, Midpoint, Highlights, Shadows, Black Level, White Level), Highlight Recovery, Gamut Compression, and 3D LUT Mode. Open it from the Info inspector by clicking 'Modify BRAW…' on any selected .braw clip. Fixed playback for several BRAW files that were silently dropping persisted color settings on library reopen — the in-process decoder now primes its settings cache from the asset's persisted dict during render setup, so adjustments apply on the first frame after relaunch instead of only after touching a slider. Also fixed a thumbnail-thread race that could crash FCP on rapid slider drags.

---

### 3.1.151

**🎉 Released:**
- 17th April 2026

**🐞 Bug Fix:**
- Fix missing BRAW support on fresh installs. The patcher was shipping only the SpliceKit framework dylib — the VideoToolbox decoder and MediaToolbox format-reader bundles that actually register .braw with Final Cut Pro were never getting installed. Drag-and-drop and Import Media now work out of the box on every machine.

---

### 3.1.150

**🎉 Released:**
- 17th April 2026

**🐞 Bug Fix:**
- Fix a BRAW decode crash: when VideoToolbox tore down a session while a decode was in flight on our BRAW serial queue, the race could free the host callback mid-Unbind and abort FCP. Release now serializes through the same queue as decode.

---

### 3.1.149

**🎉 Released:**
- 17th April 2026

**🥳 New Features:**
- Native Blackmagic RAW (BRAW) playback in Final Cut Pro — import, preview, and edit .braw files from URSA Cine / BMPCC / Pocket 4K/6K cameras without transcoding. Works with every codec variant we've seen in the wild (braw, brxq, brst, brvn) including URSA Cine 17K. Playback runs through the Blackmagic RAW SDK with zero-copy Metal decode and realtime framerates at 6K+.

---

### 3.1.148

**🎉 Released:**
- 16th April 2026

**🔨 Improvements:**
- Automatically expose Apple's AUSoundIsolation effect on startup so Voice Isolation stays available in the audio effects browser across launches.

---

### 3.1.147

**🎉 Released:**
- 16th April 2026

**🐞 Bug Fix:**
- Fix OTIO and FCPXML import reliability: preserve source in-points, normalize media URLs, avoid library-picker fallbacks, and import projects through the in-process pipeline.

---

### 3.1.146

**🎉 Released:**
- 16th April 2026

**🐞 Bug Fix:**
- Fix an Audio Mixer bug that could cause a major performance drop after adding audio bus effects. Mixer polling now avoids repeated effect-stack mutations while keeping bus effects attached to their roles.

---

### 3.1.145

**🎉 Released:**
- 16th April 2026

**🔨 Improvements:**
- Audio Mixer: managed role-bus effects, solo/mute controls, FX menu, state mirroring, diagnostics.

---

### 3.1.144

**🎉 Released:**
- 16th April 2026

**🔨 Improvements:**
- Transcript Editor diagnostics, timestamp mapping fixes, speaker cleanup, and faster pause deletion.

---

### 3.1.143

**🎉 Released:**
- 15th April 2026

**🔨 Improvements:**
- Add song cut workflow for beat-synced video assembly from sequence-backed sources. Fix cumulative frame drift in FCPXML builds, fix connected song alignment, add half-beat pairing rule, add sequence name substring matching, resolve timeline clips to browser equivalents for native insertion.

---

### 3.1.142

**🎉 Released:**
- 15th April 2026

**🐞 Bug Fix:**
- Fix audio mixer clip discovery for nested compound clips and storylines, handle deduplication, caption panel visibility guard

---

### 3.1.141

**🎉 Released:**
- 15th April 2026

**🐞 Bug Fix:**
- Fix Remove All Keyframes command: recursive discovery of keyframe targets across child clips, effect stacks, and audio channels

---

### 3.1.14

**🎉 Released:**
- 15th April 2026

**🥳 New Features:**
- **All-new Audio Mixer UI:** role-colored faders with gradient strips, segmented LED meters with clipping detection, per-fader automation arming, real-time volume during playback, keyframe management

---

### 3.1.13

**🎉 Released:**
- 14th April 2026

**🐞 Bug Fix:**
- Mixer metering works without Audio Meters panel, CALayer tree search for mini transport meters.

---

### 3.1.12

**🎉 Released:**
- 14th April 2026

**🔨 Improvements:**
- Live audio metering in mixer panel, Final Cut Pro role colors, keyframed volume support.

---

### 3.1.11

**🎉 Released:**
- 14th April 2026

**🐞 Bug Fix:**
- Fix transcript editor missing connected clips (`FFAnchoredClip` URL resolution), mixer panel, caption enhancements, CloudContent diagnostic logging, patcher launch monitoring.

---

### 3.1.10

**🎉 Released:**
- 14th April 2026

**🐞 Bug Fix:**
- Fix CloudKit crash on Final Cut Pro 12.2+, patcher diagnostic logging to `~/Library/Logs/SpliceKit/patcher.log`, comprehensive startup diagnostics in `dylib`, disable spring-loaded blade.

---

### 3.1.9

**🎉 Released:**
- 14th April 2026

**🐞 Bug Fixes:**
- Fix patcher signing on macOS 15.7.3 — the patcher was applying only 1 entitlement (cs-disable-library-validation) instead of the full set needed for ad-hoc signing. This caused the re-signed app to launch unsigned on some systems, triggering a CloudKit crash (EXC_BREAKPOINT in CloudContentCatalog.updateCatalogAndRegistry()). Now applies all 4 required entitlements including explicit app-sandbox=false to prevent CloudKit entitlement validation failures. Fixed across all patcher paths: GUI app (initial patch + update), shell script, and entitlements.plist. (Fixes #23)

**📄 Documentation:**
- Added plain-English explainer — What Is SpliceKit? covers what it is, how it works, and whether it's safe, written for non-technical users. Linked from the top of the README.

---

### 3.1.8

**🎉 Released:**
- 14th April 2026

**🐞 Bug Fixes:**
- **Transcript persistence across projects** — switching projects no longer shows stale transcript from previous project; added `transcript.clear` RPC endpoint
- **addTodoMarker fixed** — was returning "No responder handled"; now uses direct sequence method
- **Silence detection** — was returning 0 silences on clips with obvious pauses; improved threshold algorithm and added start-to-start interval detection
- **Timeline duration** — was reporting 0.000s; now falls back to summing spine clip durations
- **add_markers_at_times offset** — now accounts for timeline start offset (e.g. 01:00:00:00)

**🥳 New Features:**
- **OpenTimelineIO import/export** — universal timeline exchange with DaVinci Resolve, Premiere Pro, Avid (`.otio`, `.edl`, `.aaf`)
- **Native OTIO-to-FCPXML converter** — frame-exact conversion with canonical SMPTE timebases
- **Compound clip drilling** — `get_timeline_clips` now exposes `isCompound`, `nestedItemCount`, and `include_nested` parameter
- **Batch editing tools** — `apply_transition_to_all_clips`, `batch_apply_effect`, `batch_color_correct`
- **Expanded command palette** — full categorized action lists, comprehensive AI capabilities prompt
- **Lua example** — `shuffle_clips.lua` script

---

### 3.1.7

**🎉 Released:**
- 12th April 2026

**🔨 Improvements:**
- Sections bar for timeline song structure, add default transition to all clips command, fuzzy search stop-word handling. Watch [video[(https://youtu.be/plirvqHe6o0).

---

### 3.1.6

**🎉 Released:**
- 10th April 2026

**🔨 Improvements:**
- Dual timeline workflow updates, cross-window drag and copy, secondary window controls, and browser sizing/layout fixes.

---

### 3.1.5

**🎉 Released:**
- 10th April 2026

**🔨 Improvements:**
- Improves patcher update detection and rebuild/update flows, fixes bundled Parakeet packaging for updates, and reduces patched-app signing friction by removing unnecessary debug entitlements.

---

### 3.1.4

**🎉 Released:**
- 8 April 2026

**🔨 Improvements:**
- Improves social caption insertion and relaunch restore. Fixes title placeholder recovery on restart, preserves caption placement on reload, and tightens word highlighting behavior.

---

### 3.1.3

**🎉 Released:**
- 8 April 2026

**Apple Intelligence+ (Agentic Mode):**
- New **Apple Intelligence+** engine in the Command Palette — an agentic AI mode powered by Apple's on-device FoundationModels framework with tool-calling capabilities
- Apple Intelligence+ can read your timeline, seek to specific times, blade/cut clips, add markers, apply effects, execute menu commands, and repeat actions at intervals — all from a natural language prompt
- 6 built-in tools: **edit** (timeline actions), **seek** (playhead positioning), **clips** (read timeline state), **repeat_action** (batch operations like "blade every 5 seconds"), **effect** (apply effects), **menu** (execute any Final Cut Pro menu command)
- Timeline-aware context: Apple Intelligence+ automatically knows your project name, duration, clip count, frame rate, and playhead position
- Smart pattern detection: phrases like "cut every 3 seconds" or "add markers every 10 seconds" are intercepted for fast direct execution
- Three AI engines selectable from the Command Palette dropdown: **Apple Intelligence** (basic), **Gemma 4** (local MLX), and **Apple Intelligence+** (agentic with tools) — Apple Intelligence+ is now the default
- Engine preference persists across sessions via `NSUserDefaults`

**Lua Scripting Engine:**
- Embedded Lua 5.4 VM running directly in FCP's process (zero latency)
- `sk` module with 25+ actions: `sk.blade()`, `sk.seek()`, `sk.clips()`, `sk.rpc()`, `sk.eval()`
- REPL panel (`CONTROL+OPTION+L`) for interactive scripting
- Live coding: save `.lua` files to `~/Library/Application Support/SpliceKit/lua/auto/`
- 8 built-in menu scripts (timeline report, remove silences, blade every 5s, balance color, cross dissolves, generate captions, export XML, screenshot viewer)
- 25+ example scripts (podcast producer, music video editor, conform tool, batch export, and more)
- MCP tools: `lua_execute`, `lua_execute_file`, `lua_reset`, `lua_watch`, `lua_state`

**Social Captions (Improved):**
- Uses Final Cut Pro's built-in Basic Title — works on all Final Cut Pro installations, no custom templates needed
- Word-by-word karaoke highlighting via per-word `<text-style>` colouring
- Auto-transcribe: generates captions without manual transcription step
- Drop shadow on all caption text for readability
- Lower-third positioning via Motion channel hierarchy
- Screen freeze hides temp project switch (seamless UX)
- `reloadMicaDocument` fix: no more greyed-out text or Inspector crashes

**Default Spatial Conform Type (PR #22):**
- Override default spatial conform (Fit/Fill/None) for new timeline clips
- Menu: `Enhancements > Options > Default Spatial Conform`
- Options panel dropdown + Command Palette cycling
- Bridge API: `set_bridge_option_value("defaultSpatialConformType", "fill")`

**🐞 Bug Fixes:**
- Fix Lua RPC main thread deadlock: `sk.rpc()` no longer forces every call through main thread, preventing soft deadlocks during polling loops
- Fix caption engine override: caption generation now uses the user's configured transcription engine instead of forcing FCP Native
- Fix parakeet-transcriber build for updated FluidAudio API (`AsrManager.initialize` → `loadModels`, new model version enum variants)
- Caption script is now non-blocking for long clips with transcript reuse
---

### 3.1.2

**🎉 Released:**
- 7 April 2026

**🔨 Improvements:**
- Added local App Store receipt validation for Creator Studio subscriptions before launch.
- Shows an alert when no valid subscription is found.

---

### 3.1.1

**🎉 Released:**
- 7 April 2026

**🐞 Bug Fixes:**
- Added support fixes for Final Cut Pro Creator Studio.
- Fixed subscription validation and a CloudKit crash on ad-hoc signed builds.

---

### 3.1.0

**🎉 Released:**
- 6 April 2026

**🔨 Improvements:**
- Added configurable J/L playback speed ladders instead of Final Cut Pro’s fixed shuttle progression.
- Added menu and API controls for custom playback ladders.
- Added MCP playback speed controls and current-rate reporting.
- Preserved original K+L and K+J single-frame stepping behavior.

---

### 3.0.2

**🎉 Released:**
- 6 April 2026

**🔨 Improvements:**
- Improved Final Cut Pro discovery so SpliceKit can find non-standard app locations automatically.
- Added a manual “Browse for Final Cut Pro...” fallback.

**🐞 Bug Fixes:**
- Fixed a launch crash caused by a missing log panel class in the dylib build.
- Fixed incorrect version display when Final Cut Pro is installed outside the default path.

---

### 3.0.1

**🎉 Released:**
- 5 April 2026

**🔨 Improvements:**
- Bundled the pre-built `parakeet-transcriber` in the DMG for easier setup.
- Improved Parakeet error messages and skipped clips shorter than 0.5s.
- Deployed helper tools into the SpliceKit tools folder during deployment and added more detailed logging.

**🐞 Bug Fixes:**
- Fixed Sparkle showing false update prompts on the latest version.

---

### 3.0.0

**🎉 Released:**
- 5 April 2026

**🔨 Improvements:**
- Rebranded FCPBridge as **SpliceKit**.
- Introduced a new wizard-style patcher app, DMG distribution, and app icon.
- Renamed the Final Cut Pro menu item to **Enhancements**.
- Removed hardcoded user-specific paths and standardized tool locations.
- Existing users need to re-patch because the framework name changed.

---

### 2.8.4

**🎉 Released:**
- 4 April 2026

**🔨 Improvements:**
- Added effect browser favorites support through Final Cut Pro’s built-in favorites API.
- Exposed Final Cut Pro internal debug and diagnostics tools through MCP presets.
- Fixed patcher signing to preserve Apple framework signatures.
- Added crash prevention for unsafe trim selectors and fixed the `retimeHold` action mapping.

**🐞 Bug Fixes:**

---

### 2.8.3

**🎉 Released:**
- 2 April 2026

**🔨 Improvements:**
- Added effect dragging to empty timeline space to create named adjustment clips.
- Included a toggle for this behavior in the FCPBridge menu.

---

### 2.8.2

**🎉 Released:**
- 2 April 2026

**🔨 Improvements:**
- Added support for Final Cut Pro Creator Studio with auto-detection and an edition picker.
- Added adjustment clip creation when dragging effects into empty timeline space.

---

### 2.8.1

**🎉 Released:**
- 2 April 2026

**🔨 Improvements:**
- Improved Parakeet error messages with download progress and network, disk, memory, and Xcode CLT diagnostics.
- Expanded the command palette to 120+ entries.

---

### 2.8.0

**🎉 Released:**
- 2 April 2026

**🔨 Improvements:**
- Added full MCP control with universal menu access and dialog handling.
- Added effect parameter read/write support for opacity, transform, crop, and volume.
- Expanded timeline actions to 200+ operations.
- Improved playhead monitoring, tool selection, and modal-safe dispatch.

---

### 2.7.0

**🎉 Released:**
- 2 April 2026

**🔨 Improvements:**
- Added batch export to export timeline clips individually to a folder with one initial destination prompt.
- Added `batch_export()` and `set_timeline_range()` MCP tools.
- Added absolute `startTime` and `endTime` positions for timeline clips.
- Used swizzling and range controls to automate Final Cut Pro’s export pipeline.

---

### 2.6.1

**🎉 Released:**
- 1 April 2026

**🔨 Improvements:**
- Fixed Parakeet in the release patcher by embedding transcriber source in the patcher app bundle.
- Added handling for read-only app bundles by copying sources to a writable temp directory before building.

---

### 2.6.0

**🎉 Released:**
- 1 April 2026

**🔨 Improvements:**
- Made Parakeet v3 Multilingual the default transcription engine, with Parakeet v2 still available.
- Added batch transcription with shared model loading, source deduplication, and concurrent diarization.
- Fixed installation issues caused by hardcoded paths and improved binary deployment.
- Cleaned up logs, sockets, repo files, and patcher resources.

---

### 2.5.0

**🎉 Released:**
- 1 April 2026

**🔨 Improvements:**
- Added Sparkle auto-update support to the patcher.
- Fixed “Browse Titles...” so titles insert correctly as connected clips.
- Made NVIDIA Parakeet the default transcription engine.
- Added speaker diarization and improved transcript/playhead sync after edits.

---

### 2.4.0

**🎉 Released:**
- 1 April 2026

**🔨 Improvements:**
- Added NVIDIA Parakeet transcription as the default engine.
- Added speaker diarization for Parakeet and Apple Speech.
- Added speaker renaming in the transcript UI.
- Improved transcript/playhead sync, long-audio stability, authorization flow, and progress updates.

---

### 2.3.0

**🎉 Released:**
- 1 April 2026

**🔨 Improvements:**
- Added a VS Code-style command palette inside Final Cut Pro.
- Added Apple Intelligence integration for natural-language editing commands.
- Added silence detection and removal using Apple-native audio analysis.
- Added scene detection with configurable marking and blading actions.
- Improved timeline state, playhead positioning, and media path resolution.

---

### 2.2.0

**🎉 Released:**
- 1 April 2026

**🔨 Improvements:**
- Fixed live playhead sync for transcript highlighting during playback.
- Moved patcher shell commands off the main thread to prevent beachballing.
- Removed the git dependency by switching downloads to `curl`.
- Fixed button overflow and clean Cmd+Q shutdown.

---

### 2.1.0

**🎉 Released:**
- 31 March 2026

**🔨 Improvements:**
- Added a transcript editor for text-based video editing inside Final Cut Pro.
- Added word-level transcription, click-to-seek, delete-to-ripple-delete, and drag-to-reorder.
- Added toolbar, menu bar, and keyboard shortcut integration.
- Added a self-contained signed patcher app.
- Added MCP tools for opening, reading, deleting, and moving transcript words.

---

### 2.0.0

**🎉 Released:**
- 31 March 2026

**🔨 Improvements:**
- Introduced **FCPBridge 2.0.0** with direct programmatic control of Final Cut Pro via injected dylib and MCP server.
- Added 28 MCP tools, 40+ timeline actions, JSON-RPC access, object handles, KVC property access, and FCPXML generation/import.
- Added patcher app support for copying, injecting, re-signing, and launching a modded Final Cut Pro build.
- Verified the system with 30 passing tests across editing, playback, color, effects, and timeline analysis.
