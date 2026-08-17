# Blacklist

Client-side filtering that hides posts matching tags (or ratings) you don't want to see, in both the search grid and Favorites.

## Syntax

Edit it in **Settings → Blacklist** - one filter entry per line:

- **Tags on the same line are AND'd together** - a post is hidden only if it has *every* tag on that line.
- **Different lines are OR'd** - a post is hidden if it matches *any* line.
- Ratings can be blacklisted the same way as tags, using e621's own syntax: `rating:safe`, `rating:questionable`, `rating:explicit`.

Example:

```
feral solo male
rating:explicit young
-female
```

This hides any post that is (feral **and** solo **and** male), **or** (explicit **and** young), **or** tagged `-female` (a literal tag some sites use, not a negation - the blacklist doesn't support negation within an entry).

Matching is case-insensitive and tag order within a line doesn't matter.

## Disabling temporarily

The eye icon next to the search bar (and in the Favorites top bar) toggles the blacklist off/on without touching what's saved. While disabled, a banner reads "Showing all posts — blacklist disabled" with a **Re-enable** shortcut, and the icon itself changes to reflect the state. This is intentionally **session-only** - it always resets to enabled when the app restarts, rather than quietly staying off between sessions.

### The caution-stripe border

While the blacklist is disabled, any post that *would* normally be hidden gets a thin, diagonal red/white striped border - like caution tape - around its thumbnail. It's a visual "this one's normally filtered" cue, not a warning dialog, so it stays out of the way but is still obvious at a glance. It disappears the moment you re-enable the blacklist (which also hides those posts again).

## Syncing with your account

e621 and e6AI let you save a blacklist on your account itself, separate from what's stored locally in the app. Settings → Blacklist has two buttons for keeping them in sync (both require being signed in):

- **Import from e621/e6AI** - replaces the local blacklist with whatever's saved on your account.
- **Push to e621/e6AI** - overwrites your account's saved blacklist with the local one.

Neither happens automatically - the local blacklist and your account's blacklist can drift apart until you explicitly sync them one direction or the other.

## Backing it up

Your blacklist is included in [Backup & Restore](Backup-and-Restore) exports, so it survives a reinstall or a move to a new device without needing to retype it or resync from your account.
