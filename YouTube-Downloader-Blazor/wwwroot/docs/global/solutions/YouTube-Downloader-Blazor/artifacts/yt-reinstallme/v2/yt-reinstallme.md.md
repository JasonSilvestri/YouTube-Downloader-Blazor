# REINSTALLME.md

YouTube Video Downloader - Blazor Server Edition

**Workflow State:** [`COMPLETED`]

---

[`Home`](/README.md) » **[`Artifacts`](../ARTIFACTS-BRIDGE.md)** » [`Check List`](../CHECKLIST.md)

---

## 📄 File: `wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/REINSTALLME.md`:

* **Artifact ID:** `yt-reinstallme`

* The official Quick Installation Guid file for the YouTube Downloader Blazor project.

> ⚠️ 4 x open/close backtick fencing was used for this markdown code snippet to ensure all child code snippets are wrapped correctly.

````markdown
# REINSTALLME - Quick Installation Guide

## YouTube Video Downloader - Blazor Server Edition

Bare minimum steps to clone and run the YouTube Video Downloader.

**Workflow State:** [`COMPLETED`]

---

```bash
# For The Cool Kids: Clone This Repository
$ git clone https://github.com/JasonSilvestri/YouTube-Downloader-Blazor.git
```

---

[`Home`](/README.md) » **[`Current Directory`](./README.md)**

---

## Prerequisites

- .NET 8.0 SDK or later
- Git (for cloning) or web browser (for ZIP download)

## Quick Install Methods

### Method 1: Git Clone (Bash)

```bash
# Clone repository
git clone https://github.com/JasonSilvestri/YouTube-Downloader-Blazor.git

# Navigate to project
cd YouTube-Downloader-Blazor

# Restore dependencies
dotnet restore

# Build and run
dotnet run
```

### Method 2: Git Clone (PowerShell)

```powershell
# Clone repository
git clone https://github.com/JasonSilvestri/YouTube-Downloader-Blazor.git

# Navigate to project
cd YouTube-Downloader-Blazor

# Restore dependencies
dotnet restore

# Build and run
dotnet run
```

### Method 3: Git Clone (Node/npm)

```bash
# Clone repository
git clone https://github.com/JasonSilvestri/YouTube-Downloader-Blazor.git

# Navigate to project
cd YouTube-Downloader-Blazor

# Restore dependencies
dotnet restore

# Build and run
dotnet run
```

### Method 4: Download ZIP

1. Navigate to https://github.com/JasonSilvestri/YouTube-Downloader-Blazor
2. Click green "Code" button at top right
3. Select "Download ZIP"
4. Extract ZIP to desired location
5. Open terminal/command prompt in extracted folder
6. Run: `dotnet restore`
7. Run: `dotnet run`

## Manual Installation (Visual Studio)

1. **Clone or Download** repository (see methods above)
2. **Open Visual Studio**
3. **File** → **Open** → **Project/Solution**
4. Navigate to `YouTubeDownloader.csproj` and open
5. Visual Studio will restore packages automatically
6. Press **F5** or click green play button to run

## Access Application

Once running, open browser to:
- https://localhost:5001 (HTTPS)
- http://localhost:5000 (HTTP)

## First Run Note

FFmpeg binaries will download automatically on first use (~50MB). This is normal and only happens once.

## Quick Troubleshooting

**Port already in use?**
```bash
dotnet run --urls "http://localhost:5002"
```

**Build errors?**
```bash
dotnet clean
dotnet restore
dotnet build
```

**More help needed?**
See [RECREATEME.md](./RECREATEME.md) for detailed guide or [SUPPORT.md](./SUPPORT.md) for assistance.

---

## Development Credits

![Built with Claude](https://img.shields.io/badge/Built%20with-Claude-5A67D8)

**AI-Assisted Development:**
This project was developed with assistance from Claude (Anthropic's AI assistant), including:
- Architectural planning and migration from Python to Blazor
- FFmpeg integration strategy
- Comprehensive documentation suite
- Code generation and optimization

**Learn More:**
- [Claude.ai](https://claude.ai) - Anthropic's AI assistant
- [Anthropic](https://www.anthropic.com) - AI safety and research company

---

[`Home`](/README.md) » **[`Current Directory`](./REDEBRIEFME.md)**

---

##### [JSopX.com](https://www.jsopx.com/) | [Jason's Official Website](https://www.jsilvestri.com/) | [X](https://www.x.com/JasonSilvestri) | [LinkedIn](http://www.linkedin.com/in/JasonSilvestri) | [GitHub](https://github.com/JasonSilvestri) | [Gmail](mailto:therealjasonsilvestri@gmail.com) | [Phone : 508-851-9445](phoneto:508-851-9445)

###### Developed with assistance from [Claude AI](https://claude.ai) by [Anthropic](https://www.anthropic.com)

###### Copyright © 2026 - All Rights Reserved by Jason Silvestri

[`⇧ Back to Top`]: #table-of-contents "Primary document table of contents"

[`COMPLETED`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#completed
[`TO DO`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#to-do
[`PENDING`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#pending

````

---

[`Home`](/README.md) » **[`Artifacts`](../ARTIFACTS-BRIDGE.md)** » [`Check List`](../CHECKLIST.md)

---

##### [JSopX.com](https://www.jsopx.com/) | [Jason's Official Website](https://www.jsilvestri.com/) | [X](https://www.x.com/JasonSilvestri) | [LinkedIn](http://www.linkedin.com/in/JasonSilvestri) | [GitHub](https://github.com/JasonSilvestri) | [Gmail](mailto:therealjasonsilvestri@gmail.com) | [Phone : 508-851-9445](phoneto:508-851-9445)

###### Developed with assistance from [Claude AI](https://claude.ai) by [Anthropic](https://www.anthropic.com)


###### Copyright © 2026 - All Rights Reserved by Jason Silvestri


[`⇧ Back to Top`]: #table-of-contents "Primary document table of contents"

[`COMPLETED`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#completed
[`TO DO`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#to-do
[`PENDING`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#pending
