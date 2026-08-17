# Features

A full tour of what's in the app, organized by area.

## Browsing & search

- **Tag-chip search bar** - type a tag and it becomes a chip; tap a chip to toggle it between include/exclude (green/red outline), long-press to remove it. Live autocomplete suggests tags as you type, color-coded by category (artist, character, species, copyright, general/lore/meta), each showing its post count.
- **Saved searches** - save your current search query with a name for quick reuse later (accessible from the hamburger menu).
- **Resizable grid** - pinch or spread anywhere on the post grid to resize thumbnails, from a dense many-column layout down to large single/double-column tiles. Handy for tablets or just personal preference.
- **Pull-to-refresh** with a rainbow-themed indicator, and infinite scroll that loads more results as you approach the bottom.
- **Loading bar on images** - a small, unobtrusive bar shows along the top edge of an image (thumbnail or full view) that's still fetching over a slow connection, so it reads as "loading" instead of "broken."

## Post viewer

Tap any post to open the full-screen viewer:

- Swipe left/right to move between posts.
- Images support pinch-to-zoom, pan while zoomed, and double-tap to zoom in/out.
- **Swipe down to dismiss** - drag an image downward past a threshold to close the viewer, alongside the normal back button/gesture.
- Video plays via Media3/ExoPlayer with a custom control overlay: play/pause, loop toggle, a speed menu (0.25x-2x), mute, a seek bar with current/total time, double-tap left/right to seek ±10 seconds, and press-and-hold anywhere on the video for a temporary 2x speed boost that reverts on release.
- Vote, favorite, download, or share the post directly from the viewer.
- Tap a tag to search it, add it to your current search, exclude it from search, or add it to your blacklist.
- The **info sheet** (tap the ⓘ icon) shows post ID, dimensions, file size, MD5, uploader/approver, created/updated dates, comment/favorite counts, score breakdown, status (active/pending/flagged/deleted, with the flag reason if flagged), pools, sources, and description - tap any value to copy it. A raw JSON viewer is also available there for the curious.
- **Comments** open in a bottom sheet, with the ability to post a new one if you're signed in.

## Downloads

Tap Download in the viewer to save a post's original file. By default it goes into the device's shared **Pictures/e621** or **Movies/e621** folder (no extra permission needed) - or choose a custom folder in **Settings → Downloads** if you'd rather it go somewhere specific.

## Blacklist

Client-side filtering that hides posts matching tags/ratings you've listed. See the dedicated [Blacklist](Blacklist) page for syntax, the quick disable toggle, the caution-stripe border, and import/export against your account's saved blacklist.

## Favorites, Messages, Forum

- **Favorites** - your favorited posts, same grid/viewer experience as search.
- **Messages (Dmail)** - read, reply to, and compose private messages, with unread-count badges.
- **Forum** - browse topics and reply to posts, with unread indicators.

## User profiles

Tap any username or avatar (in comments, forum posts, messages, or a post's uploader/approver) to open that user's profile: stats, feedback (moderator records), and bio. A profile's Activity section opens a user's full comment history and moderation feedback, both with infinite scroll. Your own profile is reachable from the hamburger menu.

## Switching sites

The hamburger menu has a **Use e6AI** switch, right above the connection status row. Flipping it swaps which site (e621 or e6AI) the whole app talks to - search results, favorites, everything - and refreshes your current search immediately so you see the new site's content right away, not stale results with just an updated badge. A small badge next to the search bar always shows which site is active. Each site keeps its own separate login (see [Getting Started](Getting-Started#e621-vs-e6ai-accounts)).

## Connection status

The hamburger menu's bottom row shows whether the active site is reachable right now: a green dot when it's responding normally, yellow while checking, red with the specific error (HTTP status, network failure, or a detected Cloudflare challenge) when it isn't. It re-checks every time you open the menu, or on tap.

## Settings highlights

Covered in full on the [Settings Reference](Settings-Reference) page, but worth calling out:

- **18+ Mode** - a hard gate; without it, the app is locked to safe-rated content regardless of your rating preferences.
- **Accent color theming** - pick a preset or a custom hex color; it tints buttons, links, and highlights throughout the app.
- **Adjustable image cache** - set a disk cache limit from 100MB up to 4GB, or unlimited, with current usage shown and a one-tap clear.
- **Video defaults** - default autoplay, loop, and playback speed for newly opened videos.
- **[Backup & Restore](Backup-and-Restore)** - export your account, blacklist, and preferences to a file (optionally password-encrypted), and restore from one.

## Visual details

A consistent rounded-corner visual language throughout, DText (e621's markup/formatting language) rendering in comments and descriptions, and an easter egg or two if you go looking.
