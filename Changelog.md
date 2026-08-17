# Changelog

Summary of each release. Full details (and the APK for each) are on the [Releases page](https://github.com/ProcioneDeConti/MonosodiumPDC/releases) - this page is a quicker skim.

## [v2.4.1](https://github.com/ProcioneDeConti/MonosodiumPDC/releases/tag/v2.4.1) - 2026-08-17

Settings backup/restore and a custom download location, plus a memory leak and a rare cold-start crash fixed.

- **Backup & Restore** (Settings) - export account/blacklist/preferences to an optionally password-encrypted file (AES-256-GCM), restore from one.
- **Custom download location** (Settings → Downloads) - choose a folder instead of only the default Pictures/Movies.
- Swipe down on an image in the viewer to dismiss it.
- Small unobtrusive loading bar on images still fetching over a slow connection.
- e621/e6AI switch moved into the hamburger menu; toggling it now properly refreshes your current search.
- Caution-stripe border on posts temporarily unhidden by disabling the blacklist.
- Fixed a memory leak (every search/tag-hop was leaking its post list) and a rare cold-start crash.
- Animated APNGs stop animating once scrolled off-screen.
- R8 code shrinking/obfuscation enabled for release builds.

## [v2.2.0](https://github.com/ProcioneDeConti/MonosodiumPDC/releases/tag/v2.2.0) - 2026-08-14

Custom video player controls, replacing the bare-bones default player.

- Loop toggle, playback speed control (0.25x-2x), double-tap seek ±10s, press-and-hold 2x speed boost.
- Settings → Video: default autoplay, loop, and speed preferences.
- Custom seek bar with current/total time, mute toggle, auto-hiding controls.

## [v2.0.0](https://github.com/ProcioneDeConti/MonosodiumPDC/releases/tag/v2.0.0) - 2026-08-13

Major release - multi-site support and a batch of quality-of-life additions since v1.13.1.

- **e6AI support** - switch the whole app between e621 and e6AI, each with its own separate account.
- Resizable post grid (pinch/spread), remembered across search and Favorites.
- Profile Activity section: full comment history and moderation records, both infinite-scroll.
- Adjustable image cache limit (100MB-4000MB or Unlimited) with usage display and clear button.
- Profile screen redesign; consistent rounded corners app-wide.
- Faster tag autocomplete; fixed pagination for `order:`-based searches; account save now confirms authentication.

## [v1.13.1](https://github.com/ProcioneDeConti/MonosodiumPDC/releases/tag/v1.13.1) - 2026-08-08

Cleanup release - removed a leftover debug-only "Reset EULA acceptance" button. No user-facing feature changes since v1.13.0.

## [v1.13.0](https://github.com/ProcioneDeConti/MonosodiumPDC/releases/tag/v1.13.0) - 2026-08-08

First public release.

- Tag-chip search with live autocomplete, saved searches, hamburger-drawer navigation.
- Full-screen post viewer (images/GIFs/APNGs/video) with voting, favoriting, tag actions, comments, and a detailed info sheet.
- Client-side blacklist with disable/re-enable toggle and account import/export.
- Favorites, Messages (Dmail), Forum, user profiles.
- Custom accent color theming and native DText rendering.
- First-launch EULA gate.
