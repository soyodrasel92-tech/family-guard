# Family Guard — update files

In-app update payload for Family Guard (`com.rasel.familyguard`).

- `version.json` — `{versionCode, versionName, apkUrl, notes}`; the app
  checks this via the GitHub API contents endpoint first, then jsDelivr,
  then raw, and takes the highest versionCode.
- `FamilyGuard.apk.b64` — the signed APK, base64-encoded. The app
  downloads it (API → jsDelivr → raw), decodes, verifies package +
  exact versionCode + signing certificate, then shows Android's
  install prompt. Nothing installs silently.

Publish a new version: bump versionCode/versionName in the app build,
rebuild, regenerate both files from the final signed APK, push, then
purge jsDelivr:
`https://purge.jsdelivr.net/gh/soyodrasel92-tech/family-guard@main/version.json`
(and the same for `FamilyGuard.apk.b64`).
