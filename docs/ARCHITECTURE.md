# AppleCam architecture proposal

Prepared on 2 October 2026. This is the proposed architecture to validate during M0. The M0 app and extension now compile, and the local synthetic preview runs. Local BRIO capture and the first green-screen preview have now been exercised. Extension activation and browser delivery remain unproven for AppleCam.

## Components and data flow

Use a Swift native menu-bar app with a separate embedded Core Media I/O Camera Extension. The app owns the selected webcam, settings, preview and image processing. The extension receives finished frames and publishes a single selectable camera.

```mermaid
flowchart LR
    Camera[Selected webcam] --> Capture[AVFoundation capture in AppleCam]
    Capture --> Key[Core Image and Metal keying]
    Background[Local still image] --> Key
    Key --> Preview[Local preview]
    Key --> Sink[Core Media I O sink stream]
    Sink --> Extension[AppleCam camera extension]
    Extension --> Browser[Chrome and Teams web]
    Controls[AppleCam controls] --> Key
    Controls --> Capture
    Controls --> AppleUI[Apple Video Effects interface]
```

This host-app capture choice is intentional: it gives the foreground user a clear capture identity and places native controls, file import and GPU preview in the app. Its exact behavior with Apple effects is an M0 question. Direct capture inside an extension is a supported Apple pattern, but is not an automatic alternative implemented by this plan.

Apple's framework supports source streams, which produce buffers, and sink streams, which consume buffers from an app. Sending frames into a sink uses the Core Media I/O C API; AVFoundation alone does not provide that output API. This transport is a required part of M0, not a trivial file or shared-memory shortcut. [Apple camera-extension session](https://developer.apple.com/videos/play/wwdc2022/10022/).

## Apple integration

| Layer | Proposed use | Boundary |
| --- | --- | --- |
| AVFoundation | Camera discovery, selected input and sample delivery | AppleCam still configures sessions and handles disconnects |
| Core Image with Metal | GPU processing and compositing | Keying and spill policy are AppleCam behavior |
| Core Media I/O | Published camera, sink input and source output | AppleCam implements provider, device and stream contracts |
| SystemExtensions | Activation, replacement and deactivation | Registration success does not prove the extension is running |
| Apple Video Effects UI | Open existing system controls from the app | No custom controls are inserted into Apple's panel |

Use `AVCaptureDevice.showSystemUserInterface(.videoEffects)` for the system panel. Local SDK declarations confirm macOS availability, and a compile-only probe passed. Relevant Background Replacement and Portrait enabled-state properties are read-only; active device properties can be observed. The app must guide the user rather than attempt to set unsupported Apple flags.

AppleCam processes every valid input frame regardless of active Apple effects. It does not read effect state to gate preview, sampling or publication. Effects on the receiving browser or virtual camera are a separate processing stage chosen by the user. Do not claim the host can control another application's effect settings.

## Capture and processing

Bind the input to the user's selected device identifier. Enumerate capabilities, verify the chosen 1080p 30 fps format and explicitly configure it. Exclude AppleCam's published device from input choices to prevent feedback loops.

Keep sample callbacks short. Retain only the buffers needed for pending processing, use a reusable pixel-buffer pool and avoid a growing backlog. Generate complete opaque output frames in a declared output format, provisionally 32-bit BGRA with an explicit SDR colour-space contract. Input decoding, orientation and colour conversion must be tested against the actual BRIO formats before output parameters are fixed.

The processing chain is input normalization, colour-distance key, soft alpha matte, spill suppression and background composite. Use a Metal-backed Core Image context and explicit colour management. Apple's `CIColorCube` recipe is a useful starting reference, but a binary lookup table does not meet the quality requirement by itself. Preserve fractional alpha during processing and emit opaque composite output to the meeting app. [Apple chroma-key recipe](https://developer.apple.com/library/archive/documentation/GraphicsImaging/Conceptual/CoreImaging/ci_filer_recipes/ci_filter_recipes.html).

The CPU reference and GPU implementation must use the same formulas and colour-space assumptions. Tune glass transmission and reflected green independently. A preview sampler must correctly map displayed coordinates through scaling, cropping and optional mirroring to the sampled source colour.

## Frame transport and timing

Use a sink and source stream within the extension. The host submits sample buffers to the sink through the public CMIO queue APIs. The extension consumes those buffers, validates format and timing, acknowledges consumption as required and publishes them to source consumers. Exact ownership and callback ordering must be established in M0.

Bound the pending queue to a proposed maximum of two frames and prefer fresh frames over accumulated latency. A dropped frame increments a counter; it must not trigger automatic resolution or frame-rate changes. Preserve a common monotonic timing basis, correct presentation timestamps and sequence numbers for diagnostics. Reject expired input rather than replaying the last frame continuously.

The extension shares source delivery across supported clients. Track external consumer demand separately from preview demand and output-enabled state. Close and open events can overlap; serialise state transitions and unit-test race sequences through a transport abstraction.

The proposed performance measurement starts when the host receives an input sample and ends when the extension submits the resulting frame to its source stream. This does not measure sensor latency, browser rendering, Teams encoding or network delivery. A separate receiver comparison is needed to estimate the user-visible additional local delay.

## State model

| State | Capture behavior | Publication behavior |
| --- | --- | --- |
| Disabled | Off unless an explicit local preview is active | No frames to external consumers |
| Ready | Off until a consumer or explicit preview requests input | Camera is enumerated; no fabricated image is emitted |
| Previewing | Selected camera and processor run for preview | Publishes only if output is also enabled and has consumers |
| Streaming | One shared capture and processing pipeline runs | Valid composite frames go to active consumers |
| Unavailable | Capture is stopped where possible | Stop frames and show the specific cause |

The model includes reason codes for pending approval, missing input, denied permission, unsupported format, invalid background and extension activation failure. Saved settings do not restore active capture automatically on app launch. A future launch-at-login feature is outside the initial release unless requested.

On host termination, the extension must stop accepting and publishing camera frames after detecting the lost producer. It must not continue a stale-frame loop. A client may cache an already received picture; stopping AppleCam cannot remove that copy. The UX should describe stopping capture accurately.

## Settings and storage

Keep a versioned settings document in the user's app container. Store the selected camera identifier, background asset reference, key colour, tolerance, softness, spill strength and preview mirror preference. Validate ranges and asset existence before enabling output.

Import background images through the macOS file picker and copy approved assets into local app-managed storage, avoiding an extension dependency on arbitrary user file paths. No camera frame is stored by default. The extension receives composited buffers, not background file paths or account details.

Communication for settings and status should use a small explicit protocol over supported extension property mechanisms and CMIO callbacks. Do not assume the extension, which runs under a role account, can use the host user's ordinary preferences or connect to arbitrary foreground services. An app-group entitlement does not remove the camera extension's sandbox restrictions. Validate any necessary shared-container access before selecting it.

## Installation and diagnostics

Package the extension inside the app bundle and activate it through SystemExtensions from Applications. Use matching team signatures and the required entitlements. The host needs camera access and the ability to activate its extension; the extension needs its camera-provider and sandbox declarations. M0 must inspect the actual generated and signed entitlements rather than copy an untested list from this proposal.

For the intended SIP-enabled installation route, sign and notarize the app and extension. Keep credentials in Apple tooling and the keychain. [Apple System Extensions requirements](https://developer.apple.com/documentation/systemextensions/).

Show separate status for installed, approved, process available, source stream available and frames delivered. Do not treat the system's active and enabled registration as a complete health check. Record sanitized error codes and timing counters through local diagnostics; never log image data, account identifiers or signing secrets.

## Planned source layout

```text
AppleCam.xcodeproj/
AppleCam/
  App/
  Capture/
  Processing/
  Settings/
  Transport/
AppleCamCameraExtension/
Shared/
Tests/
  Unit/
  GPU/
  Integration/
  Fixtures/
docs/
artifacts/
  verification/
  benchmarks/
  private/
work/
```

The initial implementation uses `AppleCam/App`, `AppleCam/Capture`, `AppleCam/Transport`, `AppleCamCameraExtension`, `Shared`, `Tests/Unit` and `Tests/Media`. The processing module is now in `AppleCam/Processing`, with the CPU reference in `Shared/ChromaKey.swift` and GPU tests in `Tests/Media`. Persistent settings remain future work. Shared code should contain value types and contracts that can be unit-tested independently of camera permission and extension activation. Begin with the native Apple frameworks; no third-party runtime dependency is currently proposed.

## M0 implementation notes

The prototype publishes only after an explicit diagnostic start. The host queue admits at most two pending frames, drops briefly under backpressure and raises an error after two seconds without queue space. The extension expires input older than 150 ms and never generates a substitute frame. The source and sink UUIDs are stable. Producer authorization checks the CMIO signing identifier and a dynamic Security framework requirement for the same Apple signing team. These native transport and authorization paths compile but still require signed integration validation.

The `CaptureDemand` reducer is tested but not wired to host consumer notifications yet. M0 keeps explicit preview/transport sessions alive until Stop; M2 must connect external demand and preview visibility before idle behavior can pass acceptance. No milestone is passed by the local preview alone.

## First green-screen implementation

`GreenScreenProcessor` compiles one public Metal compute shader per processing session and reuses its command queue, pipeline and texture cache. Core Image normalizes the input to sRGB BGRA and prepares the imported, orientation-corrected background once. Image import decodes PNG/JPEG to at most 4096 pixels on the long edge, then centres an aspect-fill crop to 1920 × 1080. Visible transparency is rejected. The sandbox entitlement grants read-only access to user-selected files; the image is decoded during the file access grant; build 11 also copies the imported file into the app’s private Application Support directory for restoration.

The matte uses Euclidean distance between normalized RGB chromaticities, a tolerance threshold and smoothstep softness. Black remains opaque. The GPU then subtracts the sampled screen contribution in linear sRGB, clamps premultiplied foreground to the matte alpha, reduces excess green, and composites over the background. This is a tunable colour key, not a physical reconstruction of arbitrary tinted or reflective lenses. The CPU reference applies the same equations for independent fixtures and parity checks; it is never used as a processing fallback.

The GPU completion is awaited on the capture queue before handing out the destination buffer. CVMetalTexture wrappers stay alive until completion. The reusable pixel-buffer pool retains at most five allocated surfaces during delivery, including the latest normalized raw buffer used only for sampling. The CMIO queue remains bounded at two. The preview is made from the same processed output buffer that is packaged for transport; processing errors stop capture before raw delivery. Capture timestamps are converted from the session synchronization clock to host time before processing; their capture instant and age are preserved, together with colour attachments. The host drops isolated expired frames and stops after two seconds of continuously expired frames. The extension independently rejects any frame older than 150 ms.

The unmirrored preview is exactly 16:9, so normalized top-left tap coordinates map directly to normalized BGRA rows; sampling averages a clipped 5 × 5 patch. It samples the latest camera frame before keying, without switching the preview or outgoing stream to raw. Key parameters update on the serial capture queue. Changing image or processing mode requires stopping first. Persistence and consumer-demand behavior remain M2 work.

Clock reference: [Apple AVCaptureSession.synchronizationClock](https://developer.apple.com/documentation/avfoundation/avcapturesession/synchronizationclock) specifies that all capture output timestamps use the session clock. AppleCam converts them to the host clock used by its CMIO stream and freshness checks.

## Calibration processing (build 8)

Each frame uses two Metal passes. The first chooses the closest of at most six chromaticity samples and generates an R32Float alpha texture. A bounded foreground-protection control raises opacity for near-neutral colours and dark colours with weak relative green excess. Strongly green pixels remain eligible for keying even when dark. The second pass optionally fills pixels enclosed by a solid 5×5 perimeter, composites using the nearest screen colour, and writes an independent local mask buffer only when selected. Hole filling defaults off and can fill real mesh apertures; it is not semantic reconstruction. All intermediate surfaces are reused.

The host always packages the composited buffer for CMIO before separately choosing the local preview. KeyPreview cannot select a transport payload. FrameTransport provides an injectable boundary for testing this invariant with actual sample-buffer pixels. The runtime concrete transport remains SinkTransport; there is no alternative runtime path. Colour sampling always reads the latest original camera buffer.

### Build 10 live mode transitions

Keyer/background replacement and publishing changes execute on the same serial queue as frame production. Explicit disable removes the keyer and resets local mask view; enable builds a validated Metal processor before assignment. Processing errors stop delivery. Destination changes start/stop the existing transport without restarting capture. Apple effects never suppress frame delivery or clear preview/sampling state. The former effect-state dependency and paused state were removed in build 10. No clock rebasing or frame admission changes are involved.

The effects panel request is made on the main thread after the selected physical camera's first frame, with AppleCam active. Starting that flow from stopped requests only local preview. Programmatic effect toggles remain unsupported; macOS owns the panel and the user makes the changes. Pure UI/macOS panel presentation is an integration check, not unit-testable through this app's public API. Producer tests verify continuous processed publication, preview and sampling during calibration. Actual OS effects are read-only system state and require live integration verification; there is no effect adapter or synthetic effect gate in production.

### Automatic preferences (build 11)

CameraModel is a separate, testable host component. Property observers persist a versioned Codable SavedPreferences snapshot synchronously on each user edit, avoiding a quit-time debounce race. PreferencesStore writes the small JSON snapshot atomically. Background import writes a new UUID-named managed image before committing its reference; failed commits remove the new copy, and successful replacement cleans up the previous managed image. Slider changes do not rewrite image bytes. Original names are display metadata and never used as storage paths. The sandbox resolves Application Support inside the app container; no extra file-access entitlement or security-scoped bookmark is needed after import.

Restoration suppresses autosave observers until the validated snapshot has been applied. Capture, publication, in-flight UI state and camera frames are never serialized. Invalid schema/settings block capture and require explicit replacement; missing background assets retain the requested green-screen mode and require reimport before starting it. A missing camera ID remains selected instead of choosing a substitute. Save errors stay visible separately from stream status. Apple's effect choices are not changed by restoration.

### Per-camera profiles and variable formats (build 12)

SavedPreferences schema 2 stores a selected camera ID and a dictionary of CameraProfile values. Every profile owns all key colours and controls, green-screen/preview modes, selected capture configuration, active background, four background references and disclosure state. Schema 1 migrates into the original selected camera's profile; its background becomes shortcut 1 and its former capture format remains 1080p30. Every edit and application-will-terminate notification writes an atomic snapshot. Cleanup computes references across every camera and button before removing unused managed images. Restoring preferences never starts video. Tests use isolated directories, not the owner's sandbox.

CameraCapabilities enumerates AVFoundation formats and distinct frame-rate ranges for built-in, external and Continuity cameras. Standard/fractional menu choices plus native endpoints are offered; a numeric field permits custom rates inside a supported interval. Gaps are preserved. Capture selects the matching format and exact supported frame duration; pools, keyer, preview aspect and sample metadata use those dimensions. Changing the camera/format requires stopping. No hardware format reduction is automatic.

SinkTransport selects and reads back CMIO format and rate before opening the sink. FrameGate checks the selected dimensions while preserving all timestamp and queue limits. The extension advertises a stable catalogue for each stream lifetime: standard resolutions and device resolutions visible at creation. Unusual resolutions from later-attached cameras may require extension recreation; unsupported sink choices fail visibly. No camera capture occurs inside extension discovery. This catalogue and the OS property negotiation need integration verification on the installed extension.

Source and sink have independent active formats. With no readers, source follows an explicitly selected sink format; active consumers retain their negotiated source format. VideoOutputConverter uses Metal-backed Core Image and bounded pools to aspect-fit the processed image to the receiver's resolution, preserving capture timestamps. OutputCadence reduces delivery only when the receiver requests a lower rate; matching rates retain every accepted frame despite arrival jitter. No synthetic duplicate frames are generated. When the receiver still holds all five output frames, that frame is skipped and counted (`skipped=` in the transport log); a slow receiver releases its frames again, so this is not a failure. Other processing failures stop the sink, and the host detects stalled consumption. Authorization still enforces the signed host identifier and team.

The UI has four persistent thumbnail buttons outside a DisclosureGroup containing all keying controls. The Apple-effects panel action and state for its pending opening have been removed; the historical build-10 panel description above no longer applies. Live green-screen, background and destination switching remain supported.

## Shared scenes and media layers build 15

The host now uses CameraModel → SceneRuntime → SceneOutput. SceneRuntime manages one source object per layer, prepares complete target scenes, pauses inactive clips, suspends inactive browser media, and releases inactive screen streams. SceneOutput composes on its own bounded serial queue and common host-clock cadence, so camera-free scenes continue independently of camera delivery. Visible camera layers share one FrameProducer capture session. (Build 16 removed the former diagnostic keying/publishing producer APIs.)

SceneCompositor uses a Metal-backed Core Image context in linear sRGB. GreenScreenProcessor now supports premultiplied-alpha foreground output; keying occurs before per-layer transforms. Layers are drawn back to front into an explicit opaque canvas colour. Fit/Fill crop and top-left normalized coordinates are shared with inverse sampling. The local Mask buffer is separate from the composite sent to CMIO. The existing virtual-camera transport/extension contract is unchanged, and scene switches do not reconnect it.

Camera freshness is validated before composition; fresh scene timestamps cannot rescue expired camera pixels. Static image and healthy idle screen surfaces may be retained. Suspended/blank screen surfaces invalidate their pixels immediately; output pauses rather than replaying them, and persistent unavailability raises a visible error. Source errors stop delivery. Pool exhaustion drops a frame, and persistent over-budget composition fails without format reduction. Event IDs and a coalescing preview mailbox reject callbacks from stopped sessions.

Clips use AVPlayerItemVideoOutput and a muted AVPlayer, looping by seeking at the item end. Actual decoded playback tests cover multiple loop boundaries and inactive pause/resume. WebKit uses a separate rendering window with public inactiveSchedulingPolicy and public takeSnapshot requests. The window is titled and closable (no minimise or full screen) at the page's size. While the layer is active it is parked: fully transparent, ignoring the mouse, unable to become key, excluded from the Window menu and window cycling, and ordered behind other windows on a screen, so it renders unseen. Interact with Page makes it an ordinary window, centred on AppleCam's screen the first time and later where it was left while that spot is on a screen; closing parks it again where it is, takes keyboard focus away from the page and hands the keyboard to AppleCam's next window. A window outside every screen was rejected: it delivered fresh pictures irregularly (19–57 of 60). Switching between borderless and titled was also dropped. WebKit can still pause pictures for up to about a second when the window stops being visible (closing, covering), under the 2 s output stop. All browser layers share WebKit's persistent default website store (cookies, storage, logins), inside AppleCam's container and separate from Safari; WebKit drops cookies that last only for the session when AppleCam quits. Its snapshot queue holds at most one outstanding request and retains the request timestamp, so slow responses cannot renew stale content. The browser has no alternative capture path. ScreenCaptureKit remains the single window/display capture implementation. ScreenCaptureKit audio is disabled. A document-start script in all page frames forces HTML media silent, disables Web Audio and preserves intended playback through occlusion and explicit scene suspension; explicit page pause calls remain paused. Native suspend/resume calls are paired during inactivity. Browser media capture permission requests are denied. This is a visual browser source rather than a virtual microphone or a stream downloader.

Preferences schema 3 stores exactly four global scenes, selected scene and common output configuration alongside per-camera calibration/capture settings. Versions 1/2 migrate the active camera's slots into four scenes, preserve out-of-slot active images and retain other camera assets as hidden layers. The old preferences document is backed up before the first schema-3 write. Managed asset imports copy files transactionally; live asset removal is deferred until old readers detach. Settings never serialize active publication or captured frames.

macOS 15.2 is the deployment floor (introduced for system-picker identification APIs; build 17 replaced the system picker with an in-app chooser). Browser network access is explicitly entitled.

## Inspector layout and editing build 16

The single scrolling window is replaced by the macOS sidebar–content–inspector pattern: `NavigationSplitView` with scenes and layers in the sidebar, the canvas and status bar as the detail, and a full-height `.inspector` with Layer, Green Screen and Output tabs. The UI lives in `AppleCam/UI/`. The window-level minimum is derived from the column minimums; an additional minimum frame on the split view, or an inspector attached inside the detail column with explicit minimum widths, made AppKit abort with an endless constraint-update loop on macOS 27.

`CameraModel` and `ExtensionManager` use the Observation framework. Each view tracks only the properties it reads, so a preview frame redraws the preview image instead of the whole window; scene thumbnails refresh at most twice a second. Runtime state that is not itself observable (clip pause, browser history via KVO) bumps `sourceRevision`.

Editable fields keep a local draft (`DraftBuffer`) and apply it on Return or focus loss. Only text the user changed is applied; an untouched, focused field follows outside changes such as canvas drags. Model setters (`updateLayer`, `renameScene`, `setOutput`, `setCaptureFPS`) validate and return whether a value was accepted; rejected values revert. Canvas gestures measure translation in a named canvas coordinate space and use gesture state, so a moving layer frame cannot feed back into its own drag.

Settings writes are coalesced: continuous edits schedule one write after a 400 ms pause, and stop, quit and media import write immediately. `PreferencesStore` checks for a pre-scenes backup once per store instead of re-reading the file on every save. When every visible non-webcam source is already active with the same descriptor and canvas rate, `SceneRuntime` swaps the render plan between frames without screen-content identity checks, first-frame waits or the "Preparing" state; new or changed sources still take the full path.

`FrameProducer` is now only a capture source (webcam or diagnostic pattern into private BGRA buffers). Its build-14 keying, preview and publishing pipeline was unused by the scene runtime and has been removed with its tests; keying, composition and publication are covered through `SceneOutput`.

## Browser, window and screen layers build 17

Window and screen layers use the Screen Recording permission (owner decision). `SCContentSharingPicker` never appeared for the owner on macOS 27, and the runtime's identity checks (`SCShareableContent`) required the permission anyway. `CaptureSelection` now checks `CGPreflightScreenCaptureAccess`, requests access once, and lists shareable windows (ordinary on-screen windows of other processes) and displays. The model presents `CaptureSourceSheet` through an async request completed by the sheet. Missing permission is reported with a specific message and an Open System Settings action, not a ScreenCaptureKit error. Display filters exclude all AppleCam windows, including browser rendering windows. Capture configurations use `contentRect × pointPixelScale`, so Retina sources are captured at pixel size rather than point size.

WebKit `takeSnapshot` intermittently fails with `WKErrorDomain` code 1 at 60 fps (seen after 7–11 successful snapshots, at any canvas size). `SnapshotFailureWindow` treats a failure as transient and retries after one frame; snapshots failing continuously for 2 s still stop the layer with a visible error. A delayed occlusion restart in the page script now re-checks intended playback.

The local preview no longer goes through SwiftUI `Image`. `SceneCompositor.previewBuffer` renders a copy scaled to at most 1920 px into a bounded IOSurface pool on the output queue. `PreviewDisplay` enqueues it as an immediate-display sample into an `AVSampleBufferDisplayLayer`, hosted by `PreviewLayerView`. Thumbnails are rendered (not deferred) at most twice a second. At 3840 × 2160 / 60 fps with browser, screen, window and webcam layers, the main thread went from 6% to 89% idle; SwiftUI image preparation had taken 73% of it. `CameraModel.showingPreview` changes only on start and stop.

## Background mask build 19

A difference key replaces chroma keying when no green screen is available. `CameraKeying` (`.off`, `.greenScreen(KeySettings)`, `.backgroundMask(DifferenceKeySettings, LoadedPlate)`) travels in the render plan, so exactly one method applies to all webcam layers; the per-camera `CameraProfile.backgroundMask` (optional, so earlier settings still decode) is validated so it cannot be enabled together with the green screen or without a picture.

- **Picture.** `SceneOutput.capturePlate` reads raw frames from the shared camera store (before keying), off the output queue, and `PlateAverager` sums eight consecutive frames with Accelerate and rounds the average. The result is encoded as PNG and written by `PreferencesStore.importPlate` into the app container, referenced from the settings like scene media, so a replaced picture is deleted by the existing cleanup. The countdown (2 s) and the review sheet live in `CameraModel`; nothing is stored until **Use Picture**.
- **Exact comparison.** The picture keeps the camera's sRGB-encoded BGRA values. `BackgroundMaskProcessor` copies it into a Metal-compatible buffer with colour management disabled, so a frame identical to the picture produces an all-transparent mask (tested after the PNG round trip). Frames of any other size stop output with a request to retake the picture; nothing is scaled.
- **Matte.** Both images are averaged over 3 × 3 pixels to suppress sensor noise. The distance separates brightness (Rec. 709 luma) from colour (RGB minus luma); **Ignore lighting** scales the brightness part down. A smoothstep between threshold and threshold + softness gives alpha. **Clean up** reads the lowest and highest alpha on a 7 × 7 ring: pixels enclosed by foreground are filled, pixels enclosed by background cleared. The output is premultiplied camera colour, like the green-screen layer path, and the optional mask buffer drives Mask preview. `DifferenceKey` in AppleCamCore is the CPU reference used by the tests.

## Canvas sizes build 20

`CameraContract.canvasSizes` is the one list of canvas sizes the extension always advertises; the extension builds its stream formats from it (plus the sizes of cameras attached when it starts, which are not guaranteed). The app offers only this list in Output → Canvas output and `setOutput(size:)` rejects anything else. Before build 20 the size was typed freely, so a mistyped width such as 4092 reached the extension, which kept its previous format; the host's read-back check then reported "did not accept" with an advice to reinstall the extension. A saved size outside the list is now kept as it is (it is not silently replaced), shown as "not offered", and starting a preview or sending stops with an explanation until a listed size is chosen.

Screen Recording permission is stored by macOS against the code signature of the app that asked. A development-signed copy with the same bundle identifier (for example, a local Debug build) records a requirement the notarized Developer ID app does not meet, so the app in Applications keeps asking although System Settings shows AppleCam as allowed. Remove the entry (`tccutil reset ScreenCapture com.vanguardsignals.AppleCam`) and grant it again from the app in Applications.

## Scene pictures and Apple video effects build 21

`SceneOutput` renders a 320-pixel scene picture every 0.5 s while a scene runs. Before build 21 these lived only in memory, so the scene buttons were empty after a restart. `SceneThumbnailStore` now writes each scene's newest picture as a JPEG to `Scene Thumbnails/<scene ID>.jpg` inside the private settings folder: the first picture of a scene straight away, later ones at most every 5 s, and the newest one on stop, on a source failure and on quit. Launch loads the pictures of the current scenes and removes files of other scenes and unreadable files; after a failed settings restore nothing is loaded or removed. The pictures can contain the webcam image and are never written anywhere else.

Apple's video effects (Reactions, Portrait, Studio Light and backgrounds) are applied by macOS to whichever app captures a camera, and only for formats the system marks as supported. On the owner's Mac on 4 November 2026 every format up to 1920 × 1440 reported support and every format from 2560 × 1440 up did not, for the Logitech BRIO and for the AppleCam camera alike. AppleCam does not opt out of the effects. With webcam capture and canvas at 4096 × 2160, macOS therefore offers no effects either in AppleCam or in the meeting app.

Output → Apple video effects reports what macOS offers, read from `AVCaptureDevice.Format` rather than from a fixed size rule: for meeting apps, the AppleCam camera's format at the canvas size (looked up by device ID; unknown when the extension is not installed); for the webcam inside AppleCam, the format `CameraCapabilities.selection` would capture. Build 22 removed the "Video Effects…" button from build 21: on the owner's Mac `AVCaptureDevice.showSystemUserInterface(.videoEffects)` opened nothing. Effects chosen in Control Center for AppleCam apply to its own webcam capture before keying; when Portrait or an Apple background is on together with green screen or background mask, the section shows a warning. Effects chosen in Control Center while a meeting app uses the AppleCam camera apply to the whole composed scene.

## Recording and audio build 22

**Recording.** `SceneRecorder` wraps one `AVAssetWriter` (QuickTime, `movieFragmentInterval` 2 s). Video is the compositor's canvas buffer, appended on the scene output queue with the same host-time stamp the virtual camera gets (HEVC, 709 colour, no frame reordering, bit rate from `RecordingPolicy`). The compositor's buffer limit rises from 5 to 12 while recording because the encoder holds frames. Audio inputs are AAC 48 kHz stereo: the mix first and enabled, then one input per channel with `marksOutputTrackAsEnabled = false` and a QuickTime track name. The first video frame starts the session; audio before it is dropped. Finishing waits `AudioFormat.latency` + 0.15 s for the late audio, then ends the session at the stop time. An input that stays not-ready for 2 s, a writer failure, a source failure (owner decision), a scene failure or less than `RecordingPolicy.minimumFreeBytes` free stops the recording and keeps the file; the status explains why. The folder is a security-scoped bookmark (`files.user-selected.read-write`, `files.bookmarks.app-scope`); `AppDelegate.applicationShouldTerminate` waits up to 10 s for the file.

**Mixing.** Every source writes interleaved 48 kHz stereo float into its `MixChannel`'s `ChannelTimeline` at the frame position of its host timestamp. Consecutive buffers are written contiguously and slewed one frame per buffer toward their timestamps when they drift more than 1 ms; a jump above 100 ms re-anchors. `ChannelInput` converts other formats with `AVAudioConverter`, centring mono, and corrects the timestamp by the frames the resampler is still holding. `AudioMixer` runs on its own queue every 10 ms, mixes 1024-frame blocks 150 ms behind real time, ramps gain over each block, meters post-fader peak/RMS/clipping, applies the mix volume and hands blocks to the recorder and the monitor ring. Microphone channels (only) are delayed by the smoothed age of the webcam picture in each composed frame, so voice and lips line up; layer sound belongs with its own layer's picture and is not delayed. Channels whose scene is not live mix at gain 0 but still record a (silent) track.

**Sources.** Microphones use one `AVCaptureSession` each, delivering float stereo at 48 kHz (mic mode from Control Center applies). Screen layers add an audio-only ScreenCaptureKit stream (`AppAudioCapture`) that captures everything except AppleCam. Window layers tap their app with a Core Audio process tap muted while tapped (`AppSoundTap`): the app's process and every helper whose bundle ID sits below the app's (`CoreAudioProcess.playing`, e.g. `com.google.Chrome.helper`), mixed into one stream, so its sound goes into the mix and not through the speakers while the layer is active. The tap is rebuilt when those processes change (Chrome starts an audio helper when playback begins) or the output device changes; the new tap starts before the old one stops, and the channel's timeline re-anchors at the new tap's first timestamp (slewing a few milliseconds one frame per buffer made a steady tone jump for seconds). Apps that play through WebKit's shared `com.apple.WebKit.GPU` processes (Safari, Mail) match nothing and are not captured. Core Audio's public process objects (`kAudioProcessPropertyIsRunningInput`) identify processes using a microphone; such apps and their helper processes are left out (screen: filter, refreshed every 2 s; window: the app is not tapped, so it plays normally and nothing of it is recorded, re-checked every 2 s and when processes change). A non-Apple process that uses a microphone but is not a capturable app pauses screen sound entirely (fail closed). Browser layers are captured with a Core Audio process tap (`BrowserAudioCapture`, `AppleCam/Audio/WebKitAudioTap.swift`). WebKit plays all of an app's page sound from one `com.apple.WebKit.GPU` helper; Core Audio lists every app's helper with that bundle ID, launchd as parent and no link to the app, and WebKit has no public mute. A tap on AppleCam's own process or bundle ID does not include it (measured). So AppleCam identifies its helper: the first tap (a global tap, created off the main thread) makes macOS ask for System Audio Recording permission and waits for the answer; then a hidden page of AppleCam's own plays a −40 dBFS tone at a frequency chosen at random from 17–19 kHz, every WebKit helper that is running output is tapped unmuted for 0.5 s, and only the samples' Goertzel level at that frequency and 300/450 Hz either side is kept (`WebKitAudioSignature`). Exactly one helper must carry the tone (at least −70 dB and 20 dB above its neighbours); none or several is an error, never a guess, because another app's WebKit sound must never be muted. AppleCam's helper is then tapped with `mutedWhenTapped` through a private aggregate device clocked by the output device, so its sound leaves the speakers while the tap runs (macOS restores it when the tap stops, also if AppleCam quits or crashes). The search repeats if that process disappears; the tap is rebuilt when the default output changes. Pages become audible (the page script stops forcing media muted) only after the tap is running, and all browser layers share one “Browser pages” channel. The sound is delayed by the slowest audible page picture's smoothed age (`BrowserFrameStore.pictureAge`), because the newest snapshot is shown until the next one arrives. While a layer's Audio is off, its media stays forced muted. The page's own Web Audio stays unavailable. An earlier in-page capture (Web Audio worklet) was dropped: WebKit does not pass Media Source Extensions playback (YouTube) to `createMediaElementSource`; it kept playing to the speakers while the capture got silence. Clip layers use an `MTAudioProcessingTap` that copies the sound, stamped through the player item's timebase, then zeroes the buffer, so clips are silent locally. `AudioMonitor` plays the mix through `AVAudioSourceNode` on a chosen output device.
