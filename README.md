**[中文](README.md) | [English](README.en.md)**

# 图床工具 (Image Hosting Tool)

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-image)](https://github.com/weiruankeji2025/weiruan-image)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![官网](https://img.shields.io/badge/官网-weiruan.org-blue)](https://weiruan.org)

一款支持多云存储的免费图床工具，支持 GitHub、Google Drive、OneDrive、Dropbox，提供拖拽上传、粘贴上传，自动生成 Markdown 链接。

## 功能亮点

- **多云存储**：支持 GitHub、Google Drive、OneDrive、Dropbox
- **多种上传方式**：拖拽上传、点击上传、Ctrl+V 粘贴上传
- **多种链接格式**：Markdown、HTML、直链、jsDelivr CDN（GitHub）
- **快速授权**：一键连接各云存储账号
- **全球加速**：GitHub 使用 jsDelivr CDN 全球加速
- **历史记录**：本地保存上传历史，方便查找
- **响应式设计**：支持桌面端和移动端；**暗色模式**自动适配系统主题

| 服务 | 免费空间 | 特点 |
|------|----------|------|
| **GitHub** | 无限制 | jsDelivr CDN 全球加速，最推荐 |
| **Google Drive** | 15GB | 全球访问，速度快 |
| **OneDrive** | 5GB | 微软生态，稳定 |
| **Dropbox** | 2GB | 稳定可靠，老牌服务 |

链接格式：Markdown `![name](url)`、HTML `<img src="url">`、直链 `https://...`、CDN `cdn.jsdelivr.net/...`（GitHub 专用）。

## 安装 / 使用

### 方式一：在线使用

访问部署好的 GitHub Pages 站点（`https://你的用户名.github.io/weiruan-image`），选择存储服务并配置后即可开始上传。

### 方式二：部署到自己的 GitHub

1. Fork 本仓库到你的账号
2. 进入 Fork 的仓库，Settings -> Pages
3. Source 选择 `Deploy from a branch`，Branch 选择 `main`、目录 `/ (root)`，点击 Save

### 配置各存储服务

- **GitHub（推荐 Personal Access Token）**：在 [GitHub Token 设置页面](https://github.com/settings/tokens/new?scopes=repo&description=Image%20Hosting) 勾选 `repo` 权限生成 Token，复制到配置页面
- **Google Drive**：在 [Google OAuth Playground](https://developers.google.com/oauthplayground/) 选择 `Drive API v3` -> `https://www.googleapis.com/auth/drive.file` 授权后交换 Access Token，复制到配置页面
- **OneDrive**：在 [Microsoft Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer) 登录后复制 Access Token
- **Dropbox**：在 [Dropbox App Console](https://www.dropbox.com/developers/apps) 创建 App（Full Dropbox），在 Settings 中生成 Access Token

### 使用方法

- **拖拽上传**：直接将图片拖拽到上传区域
- **粘贴上传**：复制图片后按 `Ctrl+V`（Mac 为 `Cmd+V`）
- **点击上传**：点击上传区域选择图片文件

### 安全说明与常见问题

- 所有 Token 仅保存在浏览器本地（localStorage），不会上传到任何第三方服务器；建议使用最小权限 Token 并定期更换
- 上传失败：检查 Token 是否正确、权限是否足够、网络是否正常、文件大小是否超过限制
- 图片加载慢：推荐使用 GitHub + jsDelivr CDN

技术架构：纯 HTML/CSS/JavaScript 无框架依赖；多云存储 API（GitHub / Google Drive / Microsoft Graph / Dropbox）；GitHub Pages 静态托管。

## 相关项目

- [威软工具箱（全部工具）](https://weiruan.org/index.php/tools/)
- [weiruan-logo](https://github.com/weiruankeji2025/weiruan-logo) — 免费在线 Logo 生成器
- [weiruan-tools](https://github.com/weiruankeji2025/weiruan-tools) — 威软 Toolbox 在线媒体工具箱

## License

[MIT](LICENSE)
