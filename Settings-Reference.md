# Settings Reference

Reached via the hamburger menu → **Settings**. Sections appear in this order on the screen.

> Looking for the e621/e6AI switch? It's **not** in Settings - it moved to the hamburger menu itself, right above the connection status row. See [Features → Switching sites](Features#switching-sites).

## 18+ Mode

A switch, off by default. While **off**, the app shows only safe-rated content, regardless of what's checked under Content below - it's a hard override, not just a default. Turning it on requires confirming you're of adult age in your jurisdiction.

## Account

Username and API key fields for the **currently active site** (e621 or e6AI - switch sites via the hamburger menu to manage the other one's credentials here). Leaving both blank and saving effectively signs you out. See [Getting Started → Adding an account](Getting-Started#adding-an-account) for how to get an API key.

## Appearance

**Accent color** - a row of preset swatches plus a custom hex input (`#RRGGBB` or `#AARRGGBB`). The default swatch uses the device's dynamic/system color. Applies immediately across the whole app.

## Cache

Controls the on-disk cache Coil (the image loading library) uses for downloaded images/thumbnails.

- Shows current cache usage in MB/GB.
- A slider sets the limit: 100MB up to 4000MB in 50MB steps, or **Unlimited** as the rightmost position (still capped at a generous ceiling - either 90% of free device storage or 50GB, whichever is smaller, so it can't fill the device outright).
- **Clear image cache** empties both the disk and in-memory caches immediately.

## Downloads

Controls where the Download button (in the post viewer) saves files.

- Default: the device's shared **Pictures/e621** (images) or **Movies/e621** (video) folders - no extra permission needed.
- **Choose folder** opens Android's folder picker (Storage Access Framework) to pick any folder you have access to; the app remembers it and requests persistent read/write permission for it.
- **Reset to default** clears the custom folder and reverts to the Pictures/Movies behavior.

If a previously-chosen custom folder becomes inaccessible (e.g. an SD card was removed, or the permission grant was revoked - which happens automatically if the app is ever uninstalled), downloads will fail with a clear error rather than silently going elsewhere; just choose a folder again.

## Video

- **Autoplay** - whether videos start playing automatically once scrolled into view (on) vs. requiring a tap first (off).
- **Loop by default** - whether newly opened videos loop at the end. This is only the *default* for videos you haven't touched yet - the in-player loop toggle only affects that one viewing session and doesn't change this setting.
- **Default speed** - 0.25x to 2x in 0.25x steps, same caveat: only the default for newly opened videos, not a global override of the in-player speed control.

## Content

Which post ratings are shown, when [18+ Mode](#18-mode) is on: **Safe**, **Questionable**, **Explicit**, individually checkable. At least one must stay checked. Irrelevant while 18+ Mode is off (locked to Safe).

## Blacklist

A multi-line text box - one filter entry per line, tags within a line separated by spaces. See the dedicated [Blacklist](Blacklist) page for full syntax and behavior.

- **Save** persists the box's current contents as your local blacklist.
- **Import from e621/e6AI** replaces the box with whatever blacklist is saved on your account for the active site (requires being signed in).
- **Push to e621/e6AI** overwrites your account's saved blacklist with what's currently in the box.

## Backup & Restore

Export your account, blacklist, and preferences to a file, or restore from one. See the dedicated [Backup and Restore](Backup-and-Restore) page - it covers the encryption, the file format, and how restoring interacts with your current settings.

## Legal

Shows EULA-agreement status and a **Read EULA Again** button to review the text anytime without needing to re-agree.

At the very bottom: app version, build date, and a credits/contact line.
