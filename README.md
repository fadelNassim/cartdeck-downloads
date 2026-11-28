# CartDeck downloads

Files CartDeck's handheld setup downloads that their authors no longer publish. Nothing here is modified.

## RetroArch (Android, arm64) — libretro nightly of 6 November 2026

`RetroArch_aarch64-2026-11-06.apk` is libretro's own nightly build, unmodified and signed by libretro
(certificate SHA-256 `d7a5eab30902c9b2775af6fb4eac2d294a64634fb47dd1382bc3ac5bf669982e`, the same as every official
RetroArch Android build). Package `com.retroarch.aarch64`, version 1.22.2_GIT (versionCode 1793926950).

**Why this build:** it is the last one that both accepts cores from other apps (`CoreSideloadActivity`) and reports
its installed cores (`com.retroarch.QUERY_INSTALLED_CORES`). Nightlies from late November 2026 dropped the first.

- **License:** RetroArch is free software under the GNU General Public License v3.0 —
  https://github.com/libretro/RetroArch/blob/master/COPYING
- **Source:** https://github.com/libretro/RetroArch — built from `master` on 6 November 2026 (03:33 UTC); the nearest
  earlier commit is `2d16d0456071` (03:23 UTC): https://github.com/libretro/RetroArch/tree/2d16d0456071
- **Authors:** the libretro team — https://www.libretro.com
- **Check it:** `apksigner verify --print-certs RetroArch_aarch64-2026-11-06.apk` shows the certificate above; the
  file's SHA-256 is `451a61e02c2d0608e437f0fd83f307a15f982fde2ef2877175c97039615ef3fa`.
