# Cartopath by Clerestoria

[Download Cartopath](https://clerestoria.com/download/) · [Browse release notes and SHA-256 checksums](https://github.com/Odxie/Cartopath-downloads/releases) · [Try 50 interactive examples](https://clerestoria.com/gallery/index.html)

This repository distributes desktop packages. Cartopath helps developers explore unfamiliar code, trace calls and step through animated examples.

## Run Cartopath on a Mac with Electron

[**Download Cartopath 0.1.1 for Mac (.zip)**](https://github.com/Odxie/Cartopath-downloads/releases/download/02e1cc7aa557/Cartopath-mac-electron.zip) · [SHA-256](https://github.com/Odxie/Cartopath-downloads/releases/download/02e1cc7aa557/Cartopath-mac-electron.zip.sha256)

Use the link above for the app. GitHub’s green Code button downloads only this repository’s documentation.

1. Install [Node.js 24 LTS with npm](https://nodejs.org/) on macOS 13 or later. The same ZIP works with Apple silicon and Intel.
2. Extract the ZIP and keep the `Cartopath-Electron` folder somewhere permanent. In Finder, right-click that folder and choose **New Terminal at Folder** (sometimes under **Services**).
3. In Terminal, run the following command the first time.

```sh
npm ci --ignore-scripts && npm run app
```

The first launch needs internet access to install dependencies and download Electron. Sign in to Clerestoria and keep Terminal open while using the app. Quit with Command-Q. To reopen, run `npm run app` from the same folder.

This developer installation runs code locally. It has no Apple notarization. Only run software you trust and keep macOS protections enabled. No GitHub login or private repository access is needed.

## Other downloads

- **Windows** — [Clerestoria on Microsoft Store](https://apps.microsoft.com/detail/9mzrv4nw74kf?hl=en-US&gl=US).
- **Ubuntu 24.04** — DEB packages for Intel/AMD 64-bit and ARM64. Compare the download with the checksum on Clerestoria before installation.
- **Mac previews** — Apple silicon and Intel builds. These previews lack Apple Developer ID signing and notarization. Gatekeeper rejected them in our assessments and may block them from opening. See [Apple’s guidance](https://support.apple.com/en-us/102445).

A free account is required for the desktop app. See the [user agreement](https://clerestoria.com/agreement/) and [privacy policy](https://clerestoria.com/privacy/).
