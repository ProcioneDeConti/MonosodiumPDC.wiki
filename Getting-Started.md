# Getting Started

## Installing

1. Download the latest `MonosodiumPDC-vX.Y.Z.apk` from the [Releases page](https://github.com/ProcioneDeConti/MonosodiumPDC/releases/latest).
2. Open the downloaded file. If this is your first time installing an app outside the Play Store, Android will prompt you to allow installs from the app you used to download it (browser or file manager) - allow it, then retry opening the file.
3. Install. Requires **Android 14 (API 34) or newer**.
4. Every release is signed with the same release key, so installing a new version over an old one is always a normal in-place upgrade - your account, blacklist, and settings carry over automatically. You never need to uninstall first.

> **Never install a debug/unsigned build over a release install (or vice versa).** Android treats a differently-signed package as a different app - installing one requires uninstalling the other first, which wipes all local data (account, blacklist, settings). If you build from source for testing, either uninstall deliberately knowing this, or keep debug builds on a separate test device/profile.

## First launch

The first time you open the app, you'll see the **EULA** (End User License Agreement) - read it and tap Agree to continue. You won't see it again unless the EULA text itself changes in a future update (in which case you'll be asked to re-agree once).

You can browse **without an account** right away - search, view posts, watch videos, read comments. An account is only required for account-specific actions:

- Voting and favoriting
- Viewing your own favorites
- Posting comments, forum replies, or messages (Dmail)
- Importing/pushing your blacklist against your e621/e6AI account

## Adding an account

1. Open the hamburger menu (top right) → **Settings** → **Account**.
2. Enter your **username** and **API key** (not your password - e621/e6AI don't accept password login from third-party apps).
3. To get an API key: tap the "Get your API key from e621.net" link in that section, or go to your account's API Keys page on the site directly, and generate one there.
4. Tap **Save**. The app verifies the credentials against the site immediately and tells you if they worked.

Your API key is stored locally on-device (in the app's private DataStore, not shared with any third party besides the site itself on each authenticated request) and is never logged or included anywhere visible. Treat it like a password - anyone with it can act as your account.

### e621 vs e6AI accounts

e621 and e6AI are separate sites with **separate accounts** - having an e621 account doesn't give you an e6AI one, and vice versa. Each site's credentials are stored independently, so you can be logged into both at once and switch freely (see [Features → Switching sites](Features#switching-sites)).

## Next steps

- Set up your [blacklist](Blacklist) to filter out content you don't want to see.
- Skim the [Settings Reference](Settings-Reference) - there's more in there than you'd guess at a glance (custom download folder, cache limits, backup/restore, video defaults).
- Once your account and blacklist are how you want them, make a [backup](Backup-and-Restore) - it takes ten seconds and saves a lot of pain if you ever reinstall or switch devices.
