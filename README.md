# Damina Bible Study — automatic content feed

This repository is the update feed for Praise's **Damina Bible Study**
Android app. The teachings content of his private Bible study site is
published here so the app can update itself: every time the app opens
with internet, it checks `app/version.json`, and when the version has
risen it downloads `app/content.html` (verified by SHA-256), stores it
on the phone and reloads — new sections and teachings from the site
appear in the app automatically. No taps, no reinstalling. Offline, the
app opens with the last downloaded copy.

- `app/content.html` — the full study content (all lessons, doctrines,
  exegesis studies, devotional, quotes, Paul feedings, Treasury, Grow
  tools, books), generated from the study site.
- `app/version.json` — content version, size and SHA-256 of
  `content.html`. The version rises on every publish.
- `app/update-pack.json` — teachings added on the site and the latest
  teachings, merged into the app automatically on open.

Only teachings content lives here. Private study work — notes, journal,
progress, saved items — is never published to this repository; it
reaches the app only through the site's one-tap private sync.

All prose is original study writing presenting Dr Abel Damina's and
Andrew Wommack's publicly taught positions, with links to the originals.
No book text or sermon transcript is reproduced. Check every teaching
with your Bible open (Acts 17:11).
