# Topit Local

A privacy-focused, local-only macOS app for pinning any window above other windows.

[中文说明](./README_zh.md)

## What changed

- Removed Sparkle and all in-app network update paths.
- Removed AppleScript support and the Apple Events entitlement.
- Requests Screen Recording and Accessibility only after an explicit pin action.
- Stops retrying automatically when Screen Recording access is declined.
- Defaults to a 30 FPS capture limit and click-to-activate behavior.
- Defaults to menu-bar-only mode.
- Adds **Reset Local Data and Quit…** to clear preferences and disable Launch at Login.
- Excludes its own overlay windows by process ID when selecting a source window.

The detailed source audit is in [LOCAL_AUDIT.md](./LOCAL_AUDIT.md).

## Requirements

- macOS 15 or later for this local branch.
- Xcode 16 or later to build the Xcode project.
- Screen Recording permission to capture a window.
- Accessibility permission to activate, move, resize, or close the source window.

## Build

1. Clone this repository.
2. Open `Topit.xcodeproj` in Xcode.
3. Select the `Topit` target.
4. Set a unique bundle identifier and your own signing team.
5. Build and run.

No prebuilt application is published from this repository. Local ad-hoc signatures are tied to a specific binary and are unsuitable for distribution.

## Removal

Choose **Reset Local Data and Quit…**, revoke Topit under **System Settings → Privacy & Security → Screen Recording** and **Accessibility**, then move the app to Trash.

## License

This modified source project is licensed under [AGPL-3.0](./LICENSE).
