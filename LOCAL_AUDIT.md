# Topit local-only audit

Audit date: 2026-08-04
Local branch: `local-safe`

## Scope

This copy is intended only for personal use on one Mac. The audit covered the
application source, entitlements, build settings, pinned Swift package versions,
network entry points, persistence, login-item registration, screen capture, and
Accessibility control.

## Findings

- No analytics, telemetry, shell execution, helper daemon, kernel/system
  extension, or arbitrary file writer was found.
- Window pixels are captured with ScreenCaptureKit and displayed locally.
- Preferences, hidden-app filters, and shortcut definitions are stored in the
  app's `UserDefaults` domain.
- Login-at-launch is optional and implemented with `SMAppService.mainApp`; it is
  not enabled by default.
- The upstream build initialized Sparkle and included a GitHub-hosted update
  feed, which was the only application network path found.
- The upstream app requested Accessibility and queried ScreenCaptureKit during
  launch. A denied capture request triggered a one-second retry loop.
- The window selector briefly captures thumbnails for all eligible visible
  windows. Those images remain in memory and are not written to disk.
- Upstream defaults allowed an effectively unlimited capture rate and activated
  source windows when the pointer hovered over a pinned overlay.
- Accessibility code can raise, move, resize, and close a selected source
  window. It does not record or forward keyboard input.

## Local safety changes

- Removed Sparkle, its update feed, update UI, and package dependency.
- Removed incoming AppleScript commands and the Apple Events automation
  entitlement.
- Deferred Accessibility prompting and Screen Recording access until an
  explicit pin action; launch now performs non-prompting permission checks.
- Removed the automatic retry loop after Screen Recording permission is denied.
- Changed the default maximum capture rate to 30 FPS.
- Changed the default activation behavior from pointer hover to click.
- Changed the default presentation to menu-bar-only, so the thumbnail selector
  does not open or request Screen Recording access merely because the app
  launched.
- Changed the local bundle identifier to `local.wangyuqi.Topit` and removed the
  upstream developer-team identifier. This isolates local preferences and TCC
  permissions from an official Topit installation and permits local signing.
- Added **Reset Local Data and Quit…**, which unregisters Launch at Login,
  clears the app's `UserDefaults`, closes overlays, and terminates the app.
- Retained only `KeyboardShortcuts` 2.2.2 at pinned revision
  `c3c361f409b8dbe1eab186078b41c330a6a82c9a`. Its source contains shortcut
  registration and `UserDefaults` persistence, with no networking or process
  execution found.

## Remaining permissions and behavior

Screen Recording is required to capture selected windows. Accessibility is
required for source-window activation, movement, resizing, and closing. macOS
can revoke both permissions at any time. Quitting Topit closes its overlay
windows and stops its capture streams.

## Removal

Before deleting the app, disable **Launch at Login** if it was enabled, choose
**Unpin all Windows**, and quit Topit. Then revoke Topit under **System Settings
> Privacy & Security > Screen Recording** and **Accessibility**, move the app to
Trash, and empty Trash. Preferences may be removed from the app's defaults
domain if a completely clean reset is desired.

## Build prerequisite

The upstream project uses an Xcode 16 synchronized project layout and asset
catalog generation. A complete Xcode installation is required; Apple Command
Line Tools alone cannot build the `.xcodeproj`.
