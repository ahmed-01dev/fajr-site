# FAJR site — فَجْر

Public pages for the FAJR app (landing, privacy, terms, delete-account, version.json), served with GitHub Pages from `main` root.

Source of truth in the private project: `site/` — edit there, then push here. Screenshots are embedded in `index.html` (compressed) so the page is self-contained.

## v23 publish checklist (coordinator)
1. Create GitHub Release on this repo (tag v23) with final fajr-v23.apk; upload same APK to MediaFire as mirror.
2. Replace placeholders everywhere: `__FAJR_V23_GITHUB_RELEASE_URL__`, `__FAJR_V23_MEDIAFIRE_URL__`, `__FAJR_V23_SIZE_MB__`, `__FAJR_V23_SIZE_BYTES__`, `__FAJR_V23_SHA256__` (index.html + version.json). Verify no `__FAJR` remains: `grep -r __FAJR .`
3. `assets/home.jpg` must be in the repo (og:image) — binary, push via git not UTF-8 connector.
4. Verify Pages: index/privacy/terms/delete-account/version.json + assets/home.jpg all 200; share link in WhatsApp to check preview image.
