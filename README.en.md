> 🌐 [中文](README.md) | **English**

# Image Hosting Tool

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-image)](https://github.com/weiruankeji2025/weiruan-image)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Website](https://img.shields.io/badge/Website-weiruan.org-blue)](https://weiruan.org)

A free image-hosting tool with multi-cloud storage: GitHub, Google Drive, OneDrive and Dropbox, with drag-and-drop and paste upload, generating Markdown links automatically.

## Features

- **Multi-cloud storage**: GitHub, Google Drive, OneDrive, Dropbox
- **Multiple upload methods**: drag-and-drop, click to upload, `Ctrl+V` paste upload
- **Multiple link formats**: Markdown, HTML, direct link, jsDelivr CDN (GitHub)
- **Quick authorization**: connect each cloud storage account in one click
- **Global acceleration**: GitHub images served via the jsDelivr CDN
- **History**: upload history kept locally for easy lookup
- **Responsive design**: desktop and mobile; **dark mode** follows the system theme

| Service | Free space | Notes |
|------|----------|------|
| **GitHub** | Unlimited | jsDelivr CDN global acceleration, most recommended |
| **Google Drive** | 15GB | Global access, fast |
| **OneDrive** | 5GB | Microsoft ecosystem, stable |
| **Dropbox** | 2GB | Stable and reliable, long-established |

Link formats: Markdown `![name](url)`, HTML `<img src="url">`, direct link `https://...`, CDN `cdn.jsdelivr.net/...` (GitHub only).

## Installation / Usage

### Option 1: Use it online

Visit the deployed GitHub Pages site (`https://<your-username>.github.io/weiruan-image`), choose a storage service, configure it, and start uploading.

### Option 2: Deploy to your own GitHub

1. Fork this repository to your account
2. In the fork, go to Settings -> Pages
3. Set Source to `Deploy from a branch`, Branch to `main`, directory `/ (root)`, and click Save

### Configuring each storage service

- **GitHub (Personal Access Token recommended)**: on the [GitHub token settings page](https://github.com/settings/tokens/new?scopes=repo&description=Image%20Hosting), check the `repo` scope, generate a token, and paste it into the configuration page
- **Google Drive**: in the [Google OAuth Playground](https://developers.google.com/oauthplayground/), choose `Drive API v3` -> `https://www.googleapis.com/auth/drive.file`, authorize, exchange for an access token, and paste it into the configuration page
- **OneDrive**: sign in to [Microsoft Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer) and copy the access token
- **Dropbox**: create an app (Full Dropbox) in the [Dropbox App Console](https://www.dropbox.com/developers/apps) and generate an access token in Settings

### Uploading

- **Drag and drop**: drag images onto the upload area
- **Paste**: copy an image and press `Ctrl+V` (`Cmd+V` on Mac)
- **Click**: click the upload area and choose image files

### Security notes and FAQ

- All tokens are stored only in the browser locally (localStorage) and are never uploaded to any third-party server; use least-privilege tokens and rotate them regularly
- Upload fails: check the token is correct, permissions are sufficient, the network is fine, and the file isn't over the size limit
- Images load slowly: GitHub + jsDelivr CDN is recommended

Tech stack: plain HTML/CSS/JavaScript with no framework; multi-cloud storage APIs (GitHub / Google Drive / Microsoft Graph / Dropbox); static hosting on GitHub Pages.

## Related projects

- [WeiRuan Toolbox (all tools)](https://weiruan.org/index.php/tools/)
- [weiruan-logo](https://github.com/weiruankeji2025/weiruan-logo) — free online logo generator
- [weiruan-tools](https://github.com/weiruankeji2025/weiruan-tools) — WeiRuan Toolbox online media toolkit

## License

[MIT](LICENSE)
