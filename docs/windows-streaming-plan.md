# A Windows streaming desk for OBS Studio

**Proposed · 30 December 2026** · Scope is a single Windows gaming PC, a 4K60 local master,
two independent 1080p60 SDR broadcasts and, later, a vertical broadcast.

## Decision

Test the workflow on an official OBS release first. Build a native C++/Qt dock for the parts
that still take manual work. Keep capture, compositing, audio clocks and encoding in OBS. Make
backups optional. Losing the backup service must never interrupt a recording or a broadcast.

| Approach | Benefit | Cost or limit |
| --- | --- | --- |
| Install existing plugins | Fastest way to test the actual outputs and scene migration | Several settings surfaces, some hosted tools, limited control of recovery |
| Add a native dock to stock OBS **(recommended)** | One preflight screen, compatible with OBS updates and existing plugins | Test against each supported release and detect missing plugin capabilities |
| Ship a standalone OBS fork | Full control of onboarding, defaults, layout and installer | Own the updater, signing, credential registrations, plugin compatibility and upstream fixes |

Use a forked distribution only when a demonstrated need, such as installer-level onboarding,
cannot be solved in the dock. A custom build can lose the built-in
[Twitch](../frontend/cmake/feature-twitch.cmake) and [YouTube](../frontend/cmake/feature-youtube.cmake)
account controls without the corresponding build configuration and browser panels.
Use independent branding and plan for [OBS's GPL terms](../README.rst) when distributing.

## What already exists

- [Streamlabs](https://streamlabs.com/multistream) provides a hosted relay and dual layouts.
  Local multistreaming trades more upload bandwidth for independent encoding and control.
- [Aitum Stream Suite](https://obsproject.com/forum/resources/aitum-stream-suite.2368/) combines
  vertical layouts and multiple outputs. Its [output settings](https://github.com/Aitum/obs-aitum-stream-suite/blob/1.2.7/src/dialogs/config-dialog.cpp)
  and [WebSocket requests](https://github.com/Aitum/obs-aitum-stream-suite/blob/1.2.7/src/utils/obs-websocket.cpp)
  make a useful prototype possible. Check plugin version and observed output state at runtime.
- [SE.Live](https://docs.streamelements.com/selive/guides/multistreaming) already offers
  per-destination settings, a broadcast review screen and independent stops.
  Its [cloud backup](https://docs.streamelements.com/selive/getting-started) has a 100 MB total cap.
  Test it in a separate setup as the convenience benchmark.
- Borrow [Ableton's Collect All and Save](https://help.ableton.com/hc/en-us/articles/209775645-Collect-All-and-Save)
  approach for recovery. A project should travel with its referenced media and identify missing dependencies.

The useful test is whether a creator can restore on a new PC, rehearse without going public,
and recover one failed destination without losing the local master.

## Rehearsal on Windows

1. Start with [official OBS 33.1.0](https://github.com/obsproject/obs-studio/releases/tag/33.1.0)
   in [portable mode](https://obsproject.com/kb/portable-mode). Keep the working setup intact.
   Use [Aitum Stream Suite 1.2.7](https://github.com/Aitum/obs-aitum-stream-suite/releases/tag/1.2.7)
   or a compatible newer release for the second output. The [module check](../libobs/obs-module.c)
   rejects older Suite versions in this tree. Avoid stacking overlapping output plugins.
2. Create a [profile](https://obsproject.com/kb/profiles) and a separate
   [scene collection](https://obsproject.com/kb/scene-collections). Start with one Game Capture,
   mic and camera. Reconnect browser alerts individually. The [Streamlabs importer](../frontend/importers/sl.cpp)
   iterates all scene items without routing their display field. Split dual-output material by
   orientation before importing and verify both views. Importing a second collection alone does
   not create a second live canvas.
3. Use Advanced output mode. Set both video resolutions to 3840 × 2160 at 60 fps. Keep the
   recording encoder separate. [OBS scales each encoder independently](../frontend/utility/AdvancedOutput.cpp).
   Start with NVENC P5, look-ahead off and two-second stream keyframes. Leave enhanced
   broadcasting off for this baseline to keep the number of encodes predictable.

| Output | Resolution | Starting settings |
| --- | --- | --- |
| Local SSD | 3840 × 2160 at 60 | NVENC HEVC, CQP 20, MKV, recording rescale off |
| [YouTube](https://support.google.com/youtube/answer/2853702?hl=en) via OBS | 1920 × 1080 at 60 | RTMPS, NVENC AV1, 12,000 kbps CBR, stream rescale on |
| [Twitch](https://help.twitch.tv/s/article/broadcasting-guidelines?language=en_US) via Suite | 1920 × 1080 at 60 | Custom NVENC H.264, 6,000 kbps CBR, explicitly rescale this output |
| [TikTok](https://livecenter.tiktok.com/activity/obs_onboarding) later | 1080 × 1920 | Check account access first, then verify framing and the offered ingest settings |

Use a separate stereo AAC mix for the streams. At 160 kbps each they total about 18.3 Mbps
before overhead. Target [1.5 to 2 times that upload capacity](https://support.google.com/youtube/answer/16404722?hl=en).
Sharing H.264 at 6 Mbps can save one encode, but each direct destination still consumes bandwidth.
On the recording, keep track 1 as a full mix and isolate game and mic on
[tracks 2 and 3](https://obsproject.com/kb/multiple-audio-track-recording-guide). Send a live
mix on track 4 so that streaming audio limits do not dictate the quality of the local master.
Preserve mic mono, gain, filters in order, bypass states, sync offsets and device assignments.
Test soft speech, normal delivery and loud reactions against gameplay, then check recorded
tracks for clipping, echoes, dropped syllables and sync drift. An ordinary
program recording includes webcam and overlays. Use a separately routed canvas for a clean video master.

Keep existing [Streamlabs widgets](https://streamlabs.com/content-hub/post/how-to-locate-and-use-streamlabs-widget-urls)
as local browser source entries while migrating. Trigger one test alert per service and check
that its sound is heard exactly once. Avoid capturing desktop audio alongside the same game's
[application audio](https://obsproject.com/kb/application-audio-capture-guide).

Compare the same demanding gameplay segment with the current setup, OBS at matching settings,
then OBS with 4K recording and each additional output. Use a private YouTube broadcast and
[Twitch bandwidth test mode](https://dev.twitch.tv/docs/video-broadcast). Confirm privacy before
starting. Measure game frame times, rendering lag, encoding lag, network drops and disk growth
separately. Check the saved file's resolution, audio tracks, sync and editor playback. If rendering
lags, [limit game frame rate](https://obsproject.com/kb/encoding-performance-troubleshooting).
Do not promise a CPU or FPS improvement from a UI change.

## First native features

1. **Rehearse.** A [Qt dock](https://docs.obsproject.com/reference-frontend-api#c.obs_frontend_add_dock_by_id)
   shows the actual recording dimensions, selected audio devices and meters, available disk time
   based on a sample, missing media, expected upload, and unresolved browser sources. Flag a
   1080p file when the requested master is 4K. Keep test actions distinct from going live.
2. **Go live.** Enter one title, review overrides and apply authorized changes independently.
   [Twitch](https://dev.twitch.tv/docs/api/reference/channels) gets title, game and tags.
   [YouTube](https://developers.google.com/youtube/data/reference/rest/v3/liveBroadcasts/update)
   gets broadcast details including description, schedule and privacy. A stream key alone does
   not grant metadata access. Keep TikTok manual until the account has supported access.
   Show combined chat privately. Respect [Twitch's simulcast rules](https://www.twitch.tv/p/terms-of-service)
   on audience experience, redirection and cross-platform activity in the feed.
3. **Protect the recording.** Confirm recording is running before starting selected destinations.
   Show connection, live confirmation where available, retry and stop per destination.
   Never infer success from a start request. A failed output or metadata write must leave
   healthy outputs alone. Offer explicit stop controls for recording and broadcasting.
   Use [libobs outputs](https://docs.obsproject.com/reference-outputs) and
   [canvases](https://docs.obsproject.com/reference-canvases) directly only if the prototype
   exposes a concrete gap. Add local alert templates and a private event feed after this works.

## Recoverable backups

Start with a local snapshot and a restore test. Collect selected scene and profile settings
by allowlist, both layouts, media, hashes, relative paths, version information and a plugin
inventory. Omit keys, account tokens, browser URLs, cookies, plugin secrets and arbitrary
configuration blobs. Keep credentials in the local user context. Encrypt the export on the
client with a separately recoverable key before remote upload.

- An authenticated Worker authorizes per-user snapshots and issues short-lived,
  object-specific [R2 upload and download URLs](https://developers.cloudflare.com/r2/api/s3/presigned-urls/).
  Upload large media directly to private R2 to avoid [Worker request limits](https://developers.cloudflare.com/workers/platform/limits/).
- Store encrypted manifests and immutable media in [R2 Standard](https://developers.cloudflare.com/r2/pricing/).
  Reuse unchanged assets within one account. Add [D1](https://developers.cloudflare.com/d1/) for
  device history, snapshot versions and retention when an index is useful. Publish each snapshot
  only after all referenced objects are verified. Keep full recordings on SSD and archive separately.
- Restore into a fresh collection. Check hashes and paths before loading, list missing plugins,
  remap devices, reconnect private widgets and let the creator compare previews before switching.
  Test a broken upload, a corrupt object, a disconnected account and a restore to a different drive.

### Cost and impact while playing

Use R2 Standard's 10 GB-month included storage, subject to the account's existing usage.
Keep one copy of an unchanged file across snapshots. For example, 30 daily snapshots of a
0.55 GB asset library still use about 0.55 GB plus small manifests when the assets are unchanged.
Storing 30 complete copies continuously would use about 16.5 GB. With the full free allowance
that costs about $0.11 to $0.13 per month for storage at the
[published rates](https://developers.cloudflare.com/r2/pricing/) during the 2027 price change.
Check [Worker](https://developers.cloudflare.com/workers/platform/pricing/) and
[D1](https://developers.cloudflare.com/d1/platform/pricing/) limits separately.

Queue changes locally. Defer scanning large files, hashing, encryption and uploads until the
game and outputs are idle. Use a background job with an upload cap and pause it when a
recording or broadcast starts. At 30 Mbps, uploading 0.55 GB takes about 147 seconds before
overhead. Avoid competing with the live stream, even if the recording drive is fast.

Keep live video independent of backups. If upload capacity becomes a constraint, evaluate
[Cloudflare Stream simulcasting](https://developers.cloudflare.com/stream/stream-live/simulcasting/)
as a [separately billed relay](https://developers.cloudflare.com/stream/pricing/). Forwarding one
input does not establish independent codec, layout or bitrate choices for each destination.
