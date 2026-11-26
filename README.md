# Kim's Bussin: Android releases

Download-only repo for signed Android builds of **Kim's Bussin**. It only holds release files. The game's source is private.

- **Latest APK:** [Releases → latest](https://github.com/psteen-coder/kims-bussin-android/releases/latest). Each release is tagged `v<version>` and has `kims-bussin.apk` attached.
- **Update feed:** `https://raw.githubusercontent.com/psteen-coder/kims-bussin-android/dist/latest.json`. The game reads it on launch and offers newer builds. The `dist` branch holds `latest.json` and a copy of the current APK, which is the download fallback.
- **Package id:** `com.psteencoder.kimsbussin`.
- **Signing certificate:** `CN=Kims Bussin, O=psteen-coder`, SHA-256 `c34ed50cb758cf4d3bc141550b102269f9bc82b6fc7f0cb7d0823a5f4a0167ba`. Every release is signed with this key, so updates install over the previous version.

## Install (sideload)

1. On your Android phone, open the APK link from the latest release and download it.
2. When Android asks, allow your browser to install unknown apps.
3. Open the downloaded file and tap **Install**.

## How releases get here

Releases are published from the private source repo with its publish script, which only publishes APKs signed with the certificate above. This repo has no workflows, GitHub Actions is off, and GitHub Pages is off. Don't open PRs or issues here.
