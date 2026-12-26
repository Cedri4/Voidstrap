# Music island handoff

This branch is a handoff, not a finished feature. The current tree builds cleanly, but the last runtime pass still had serious interaction and performance problems. Treat every runtime claim below as something to verify on a fresh process.

## Repository and branch

- Fork: https://github.com/Cedri4/Voidstrap
- Working branch: `feature/music-island-redesign`
- Base commit before this work: `fe1e5ec25` (`improvement(linux): remove the relaunch notice from the homepage background`)
- Platform development and verification happened on Windows, x64, .NET SDK 11.0.101. The shared desktop and `Voidstrap.Cross` projects also compiled.
- User-facing logs on this machine: `C:\Users\Mathis\AppData\Local\Voidstrap\Logs`
- App settings: `C:\Users\Mathis\AppData\Local\Voidstrap\Config\AppSettings.json`
- No automated test project exists in this repository. Verification here was build checks plus temporary off-screen WPF harnesses.

## What the user asked for over this series of changes

The request evolved while the UI was tested. The latest intended behaviour is:

- The standalone **Music island** overlay is the in-game music surface. The expandable player that used to be attached to the Session Dock was removed.
- Settings live in **Overlay Studio → Music**. The old music island card in normal Settings was removed. The outside-game music shortcut toggle appears both on the normal Overlays settings page and in Overlay Studio.
- Appearance:
  - Capsule and Notch styles. Notch sits at the top edge with square top corners and rounded bottom corners. Bottom corner radius is meant to match the album-art corner radius (currently 9 compact, 12 expanded).
  - Capsule uses horizontal and vertical position percentages and a Capsule-only Space from edge value. Notch uses horizontal position only.
  - Width is adjustable (280–560 DIP, default 372).
  - Border is an inset overlay that must not change layout. Shadow was explicitly removed.
  - Scale setting uses a 0.95 compensation so 100% equals the old 95% appearance.
- Interaction:
  - Normal compact state.
  - Hover slightly enlarges the shell in both dimensions without scaling or moving artwork/text/icons, and without revealing controls.
  - Click toggles the expanded player. Only the island surface toggles it; clicking controls must not.
  - Expanded controls: previous, play/pause, next, speaker/volume opener at the far right. Permanent volume slider was removed; clicking the speaker opens an inline row with mute, slider, and percentage. Mouse wheel on the speaker adjusts by the volume step.
  - No pin, no seek ±step buttons, no shuffle/repeat, no output-device selector, no lyrics/queue header extra actions.
  - Outside circular music-note button is visible only in expanded mode and can be placed left or right.
  - Queue icon lives at title height on the right, waveform at artist height, author aligned with title.
  - Queue opens a section with an “Up next” heading and up to five future tracks with thumbnails.
- Compact-only keyboard-shortcut feedback (volume, mute, transport, seek) replaces compact content briefly. Default duration is 3 seconds, allowed range 1–10 seconds. Normal island/panel commands are silent.
- The island must disappear whenever there is no live titled playback source. In particular, when the embedded Voidstrap Spotify engine is stopped, or there is no selected music, no cached snapshot/timer may keep it visible.
- Opening an unrelated local Music panel must not start/prewarm the embedded Spotify engine. That caused major lag. The engine should only start through an explicit Spotify action/path.

## Latest user-reported runtime state (most important)

The user said the previous revision was still broken in these ways:

1. **The island opened partly above/over the screen edge.**
2. **Clicking only opened it about half the time or less.**
3. **Opening the music panel started the Spotify engine and caused a large lag spike.**

Those symptoms were reported before the final source fixes in this branch. The final fixes are described below, but **they have not been run against a fresh live game session since**. A new log after a fresh build is the first thing the next agent should collect.

## Critical log evidence

Newest log at the time of handoff begins with compiled build timestamp 16:59 local and process start 17:01 local, so it represents the relevant fixed-envelope build:

`Voidstrap_20261226T160113597Z_27072.log`

It grew to about 900 KB. Key observations:

- Repeated `EntryPointNotFoundException`:
  - `CreateRectRgn` / `CombineRgn` were declared against `user32.dll`.
  - Those GDI functions actually belong to `gdi32.dll`.
  - The exception was thrown from `MusicIslandOverlayWindow.UpdateNativeInputRegion`, often from `OnInputBoundsChanged`, `UpdateGeometry`, polling, and clock work.
  - This meant the native input region was never installed and produced a continuous exception/log/UI loop.
- `SpotifyEngine` logged “Prewarming the hidden player before the panel is opened” soon after startup.
- There were still long `UiFreeze` entries. Some were from the repeated P/Invoke failure path; older logs also had long freezes in `MediaContext.RenderMessageHandler`, `AnimatedRenderMessageHandler`, `SessionDock`, `MenuContainer`, and `RobloxWindowTracker.OnDiscoveryTick`.

The final source now declares `CreateRectRgn` and `CombineRgn` in **`gdi32.dll`**, while `SetWindowRgn` remains in `user32.dll`. Verify this immediately with a fresh process and a fresh log; do not trust the old log after that point.

## What is implemented in this tree

### Files

New:

- `src/Voidstrap.App/Enums/MusicIslandButtonSide.cs`
- `src/Voidstrap.App/Enums/MusicIslandStyle.cs`
- `src/Voidstrap.App/Enums/MusicIslandTimeDisplay.cs`
- `src/Voidstrap.App/Integrations/MusicPlayback.cs`
- `src/Voidstrap.App/Integrations/Overlays/MusicIslandView.cs`
- `src/Voidstrap.App/Models/Persistable/MusicIslandSettings.cs`
- `src/Voidstrap.App/UI/Elements/Controls/MusicIslandInspector.xaml`
- `src/Voidstrap.App/UI/Elements/Controls/MusicIslandInspector.xaml.cs`

Main modified files:

- `Integrations/Overlays/MusicIslandOverlayWindow.cs`
- `Integrations/Overlays/RobloxWindowTracker.cs`
- `Integrations/SpotifyNowPlaying.cs`
- `Integrations/SpotifyDesktopSession.cs`
- `Integrations/SpotifyEngine.cs`
- `Integrations/Overlays/...` Studio/position code:
  - `UI/Elements/ContextMenu/SessionOverlayLayoutEditor.xaml(.cs)`
  - `UI/Elements/ContextMenu/SessionLiveOverlayCanvasWindow.cs`
- Dock removal:
  - `UI/Elements/ContextMenu/SessionDock.xaml(.cs)`
  - `UI/Elements/ContextMenu/SessionDock.GameCards.cs`
- Settings/model:
  - `Models/Persistable/AppSettings.cs`
  - `Models/Persistable/SessionOverlayPreset.cs`
  - `UI/Elements/Settings/Pages/OverlaysPage.xaml`
- Startup/music panel:
  - `UI/Elements/ContextMenu/MusicConsole.xaml.cs`
  - `UI/Elements/Settings/MainWindow.xaml.cs`

### Playback service

`MusicPlayback.cs` defines:

- `MusicCommand`: `Previous`, `PlayPause`, `Next`, `SeekBackward`, `SeekForward`, `SeekTo`, `VolumeDown`, `VolumeUp`, `SetVolume`, `Mute`.
- `MusicCommandStatus`: `Accepted`, `Pending`, `Unavailable`, `Failed`.
- `MusicPlaybackSnapshot` with anchored position, duration, volume, separate muted state, capability flags, revision, `FromApp`, `IsLive`, and `AppGeneration`.
- `MusicFeedback`, `MusicCommandResult`.
- `MusicQueueEntry(string Title, string Artist, string? Artwork = null)`.

`SpotifyNowPlaying` provides:

- `Current`, `CurrentChanged`, `Feedback` events.
- `RefreshAsync`, normal `ExecuteAsync` (silent), `ExecuteShortcutAsync` (the only path that raises `Feedback`).
- `IsLive(snapshot)`: requires a current snapshot revision/source match; app snapshots also require the embedded engine to be running with the same `RunGeneration`.
- `GetUpNextAsync(limit = 5)`: embedded engine queue only, excludes current entry, returns title/artist/artwork URL, returns null for external players/stale/stopped state.

The embedded `SpotifyEngine.RunGeneration` is incremented when a controller is assigned and when it is cleared. This was added to prevent old snapshots becoming “live” after an engine restart.

### Island host

`MusicIslandOverlayWindow`:

- Standalone WPF `Window`, Windows interactive, Linux click-through.
- **No longer animates top-level `Window.Height`.** It allocates one transparent envelope, currently 520 DIP high multiplied by effective scale. The inner shell animates its height.
- The envelope width is the fixed island assembly width: chosen width + hover allowance + gap + reserved button slot.
- It now calls `_view.SetEnvelopeTopAligned(...)` before measuring:
  - Notch: top-aligned, window top is game client top.
  - Capsule: for `Vertical <= 50`, top-aligned (grows downward); for `Vertical > 50`, bottom-aligned (grows upward). `ComputePosition` computes the envelope top accordingly. Dragging uses the same top/bottom split.
- Hides/clears input region when not shown, not interactive, or screen-drag hidden.
- `Reconcile` and `ApplyVisualSettings` ensure/configure the window; **they do not force a media read**. `Refresh()` is the explicit media read path. `Watcher.RefreshMusicIsland` was changed to call `Refresh`.
- Native input region uses `CreateRectRgn`/`CombineRgn` (now corrected to `gdi32.dll`) and `SetWindowRgn`, updated as the visible bounds change.

Important: the input region currently uses the **bounding rectangles** of the pill/button, not their rounded contours. `WM_NCHITTEST` tries to pass through the rounded corner pixels, but cross-process `HTTRANSPARENT` forwarding is not reliable. Small transparent corner areas inside the bounding rectangle may still consume game clicks. This is a known residual bug if the next tester notices corner click loss.

### View

`MusicIslandView` currently:

- Fixed base width from `MusicIslandSettings.Width`; hover width is `Width + 12`; hover height 48; compact height 44.
- Hover only changes shell bounds, not content size/placement. Click toggles content.
- Shell height uses `DoubleAnimation` with `HoldEnd`, `SnapshotAndReplace` for retargeting; production host no longer animates window height.
- `SetExpanded` immediately flips target state; collapse/expand calls `AnimateShellHeight` through host. A click during an animation starts a new animation from `DisplayedShellHeight`.
- Notch bottom radius equals the artwork radius (9 compact, 12 expanded); top corners are square.
- Title/artist use zero left inset in expanded metadata. The author had an earlier optical -1 adjustment; that was removed in the last fix. Both are set to left align when expanded.
- Queue icon is icon-only, accent-tinted while open, and now has no left inset. Queue content has an “Up next” heading and artwork frames.
- Thumbnails are requested lazily from `MusicQueueEntry.Artwork` through `SpotifyCovers.ReadAsync`, decoded at 64 px off the UI thread, and applied on the dispatcher guarded by a render version and cancellation token. Each image/placeholder is explicitly 28x28 DIP.
- `SetTrack` has a semantic signature and avoids full render on position/revision-only polls. `RenderQueue` is rebuilt only on explicit queue transitions. Internal counters exist: `QueueRenderCount`, `QueueArtworkRequestCount`, `ShellGeometryResetCount`.
- `GetVisibleInputBounds` returns the current pill and visible outside-button rectangles for the host region.
- `IsPillSurfaceTarget` determines whether a pointer sequence started on the surface that toggles expansion. Only `_mainRow` ancestors count, controls are excluded through the separate suppression check.

### Overlay Studio

`MusicIslandInspector` now owns all music island settings. Changes:

- The inspector writes the model immediately, schedules one coalesced apply per render dispatcher pass, and saves after a 300 ms quiet timer.
- Visual changes call `MusicIslandOverlayWindow.ApplyVisualSettings`; structural enable/interactive changes call `Reconcile`.
- No media refresh from the inspector.
- `CompletePendingChanges` now flushes pending apply before persistence when Studio closes.
- `SessionOverlayLayoutEditor` coalesces `SettingsChanged` into one preview update per render pass and uses separate visual signatures so screen-drag preview refresh happens only when relevant.
- The old dock expandable player was fully removed; its popup markup and code are gone. The quick toggle remains.

### Spotify startup

Removed two unconditional prewarm calls:

- `MusicPlayer` constructor no longer calls `SpotifyEngine.Prewarm()`.
- `MainWindow.StartDeferredStartupWork` no longer calls `SpotifyEngine.Prewarm()`.

The embedded engine should now start only from explicit Spotify use (for example the Spotify tab's `ShowAsync`/`EnsureStartedAsync` path or Spotify library loading). Verify no other startup path implicitly starts it again.

### Tracker

`RobloxWindowTracker.OnDiscoveryTick` on Windows now schedules `FindRobloxWindow`/visibility checks on a background `Task`, with `_discoveryPending` preventing overlap and `_trackingGeneration` preventing a result from a stopped/restarted tracker being applied. The result is marshalled back to the UI thread. Hooks and UI updates still happen on the UI thread.

## Measurements collected

A temporary standalone layered-WPF harness compared two render strategies over a fixed wall-clock window with continuous `CompositionTarget.Rendering` sampling and a native `WM_SIZE` hook:

- Animated top-level `Window.Height`, 50 x 220 ms animations:
  - 1711 callbacks in 11.10 s, effective 154.1 FPS, average 6.48 ms, p95 10.45 ms, p99 14.60 ms, max 21.88 ms, 783 native `WM_SIZE` messages.
- Fixed window with inner reveal:
  - 1572 callbacks in 11.09 s, effective 141.7 FPS, average 7.05 ms, p95 7.83 ms, p99 11.59 ms, max 26.96 ms, 1 native `WM_SIZE` message.

This motivated removing top-level window height animation. It was not PresentMon/ETW and was not a live Roblox run.

Other harness checks:

- 20 identical poll updates produced `queueClears=0 artworkReloads=0 shellGeometryResets=0`.
- Queue image harness with three routes: `QUEUEIMAGES count=3 loaded=3 hiddenPlaceholders=3`. However off-screen `RenderTargetBitmap` images still looked like empty artwork frames; that may be a render harness limitation. Real on-screen thumbnails remain unverified.
- No final 50-click interrupt stress was completed against the real host. The last stress limitation is important: correctness of rapid open/close/reopen is not yet proven by a runtime test.
- No live Roblox/Spotify end-to-end test was completed after the last fixes.

## Most likely next things to check

1. **Fresh log after a clean restart.** Confirm no `CreateRectRgn` or `EntryPointNotFoundException` loop. Confirm no automatic Spotify prewarm when opening the local Music panel or simply starting Voidstrap.
2. **Click reliability.** The broken `gdi32` P/Invoke was the concrete reason the input region never installed. Verify a normal click on the pill toggles reliably in the running app. Then try clicking while an animation is running. Check that the visible pill area is included in the native region and the click still reaches WPF.
3. **Screen placement.** The envelope is now top-aligned for Capsule `Vertical <= 50` and bottom-aligned otherwise. Test the default position, all vertical slider extremes, and Notch at the actual game client top. If the visible pill is still partly off-screen, compare `RobloxWindowTracker.Current` client rect, `Window.Left/Top`, view envelope bounds, and `GetVisibleInputBounds` in a log. Do not assume `ActualHeight` equals the intended compact pill bounds.
4. **Monitor/size limits.** Envelope height is fixed at `520 * effectiveScale`. If the game window/monitor is too small at higher scale, or the queue has five rows, the envelope may clip or extend outside the game. Consider sizing based on available work area or dynamically reducing content rather than assuming 520 DIP fits.
5. **Rounded input corners.** Current region is rectangular; `WM_NCHITTEST` returns transparent for corner pixels but cross-process pass-through is unreliable. If clicks at capsule corners are swallowed, build the region from a rounded path/region instead of unioned rectangles.
6. **Queue thumbnails in the real app.** The image source assignments are verified, but no on-screen capture showed them. Check `Image` Z-order, `Stretch`, explicit dimensions, brush/opacity, and whether the image is behind the placeholder or clipped.
7. **Studio performance after the queue/thumbnail and coalescing changes.** Sliders should produce one apply per render, no media read, and no screen-drag refresh unless its signature changed. If Studio still stalls, collect a fresh trace after the P/Invoke fix before adding more caching.
8. **Shared UI freezes not explained by the island.** Older logs show long `MediaContext`, `MenuContainer`, and `SessionDock` freezes. The GDI exception flood may explain much of the final log, but not necessarily all earlier freezes. Use the new log after the fix rather than assuming everything is solved.

## Verification commands

From repository root:

```powershell
dotnet build src\Voidstrap.App\Voidstrap.csproj -c Debug --no-restore -warnaserror -m:1
dotnet build src\Voidstrap.Cross\Voidstrap.Cross.csproj -c Debug --no-restore -warnaserror -m:1
dotnet build Voidstrap.sln -c Debug --no-restore -warnaserror -m:1
```

The last run after the final P/Invoke/envelope/prewarm fixes reported:

```text
Build succeeded.
0 Warning(s)
0 Error(s)
```

But the executable that produced the latest user log had already been running with the earlier broken build. **Kill the old process, rebuild/publish, and test a newly started instance.**

## Git state

All work, including this handoff, is on `feature/music-island-redesign`. It is intentionally a draft-quality branch for another agent/user to continue, not a claim that the feature is finished.
