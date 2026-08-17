# FAQ / Troubleshooting

### Is this an official e621/e6AI app?

No. MonosodiumPDC is an independent, unofficial client built by a fan, using e621/e6AI's public APIs. It isn't affiliated with or endorsed by either site.

### Do I need an account?

No, for browsing, searching, and watching/viewing posts. You do need one (separately for e621 and e6AI) to vote, favorite, post comments/forum replies/messages, or sync your blacklist with your account. See [Getting Started](Getting-Started#adding-an-account).

### I get a 403 or "blocked" error on every request.

e621's API blocks requests with generic/default User-Agent headers. The app always sends a proper identifying User-Agent, so this usually means either a network-level block (VPN, ISP, or Cloudflare - check the hamburger menu's connection status row for the specific error) rather than an app problem. Try the site directly in a browser to confirm it's reachable at all.

### The app crashed / a video won't play / images won't load - what do I do?

1. Check the connection status row in the hamburger menu - if the active site shows red, the problem is upstream (e621/e6AI or your network), not the app.
2. Make sure you're on the [latest release](https://github.com/ProcioneDeConti/MonosodiumPDC/releases/latest) - only the most recent version gets fixes.
3. If it's still broken, [open an issue](https://github.com/ProcioneDeConti/MonosodiumPDC/issues) with your Android version, app version, and what you were doing when it happened.

### How do I move to a new phone / reinstall without losing my settings?

Use [Backup & Restore](Backup-and-Restore) *before* you uninstall or switch devices - export a (password-protected, ideally) file, then import it on the new install. There's no other way to carry your local settings over; a differently-signed install (e.g. swapping between a release and a debug build) wipes local app data entirely, by Android design.

### Can I recover my blacklist/settings after an accidental uninstall or data wipe?

Only from a [backup](Backup-and-Restore) made beforehand. There's no server-side copy of your local settings (as opposed to your account's own saved blacklist, which lives on e621/e6AI's servers and can be re-imported via Settings → Blacklist → Import - see [Blacklist → Syncing with your account](Blacklist#syncing-with-your-account)).

### What does the blacklist toggle's "caution stripe" border mean?

It marks a post that's only visible because you temporarily disabled the blacklist - it would normally be hidden. See [Blacklist → The caution-stripe border](Blacklist#the-caution-stripe-border).

### Why doesn't switching to e6AI (or back to e621) show new content right away?

It should - toggling the switch in the hamburger menu refreshes your current search automatically as of the version that fixed this (see the [Changelog](Changelog)). If you're still seeing stale results on a current release, that's a bug - please report it.

### Is my API key safe?

It's stored locally in the app's private storage, sent only to the site itself (over HTTPS) to authenticate your requests, and never logged or transmitted anywhere else. It only leaves the device if you [export an unencrypted backup](Backup-and-Restore#why-encryption-matters) - which the app actively warns you about - or if you share it yourself. See [SECURITY.md](https://github.com/ProcioneDeConti/MonosodiumPDC/blob/main/SECURITY.md) for the full policy and how to report a vulnerability.

### Where do downloaded files go?

Pictures/e621 or Movies/e621 in your device's shared storage by default, or a folder you choose - see [Settings Reference → Downloads](Settings-Reference#downloads).

### How do I report a bug or request a feature?

[Open an issue](https://github.com/ProcioneDeConti/MonosodiumPDC/issues). For security vulnerabilities specifically, see [SECURITY.md](https://github.com/ProcioneDeConti/MonosodiumPDC/blob/main/SECURITY.md) instead - please don't file those as public issues.
