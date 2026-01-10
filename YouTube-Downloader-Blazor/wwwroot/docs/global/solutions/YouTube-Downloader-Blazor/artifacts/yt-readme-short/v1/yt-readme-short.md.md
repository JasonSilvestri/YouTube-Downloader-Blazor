# README.md

YouTube Video Downloader - Blazor Server Edition

**Workflow State:** [`COMPLETED`]

---

[`Home`](/README.md) » **[`Artifacts`](../ARTIFACTS-BRIDGE.md)** » [`Check List`](../CHECKLIST.md)

---

## 📄 File: `wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/README.md`:

* **Artifact ID:** `yt-readme-short`

* The official read me for the YouTube Downloader Blazor project.

> ⚠️ 4 x open/close backtick fencing was used for this markdown code snippet to ensure all child code snippets are wrapped correctly.

````markdown
# YouTube Video Downloader - Blazor Server Edition

A modern, clean Blazor Server application for downloading videos from YouTube. This tool is specifically designed for content creators to download their own videos from their own channels.

---

```bash
# For The Cool Kids: Clone This Repository
$ git clone https://github.com/JasonSilvestri/YouTube-Downloader-Blazor.git
```

---

[`Home`](/README.md) » **[`Current Directory`](./README.md)**

---

## ⚠️ Important Legal Notice

**This application is intended SOLELY for downloading your own content from your own YouTube channel.**

By using this application, you acknowledge that:
- You own the copyright to the videos you are downloading
- You will not share this tool or use it to download others' content without permission
- Any misuse is your sole responsibility
- YouTube's Terms of Service permits creators to download their own content

## 🚀 Features

- **High Quality Downloads**: Automatic FFmpeg integration for best quality video+audio merging
- **Smart Fallback**: Falls back to standard streams if FFmpeg unavailable
- **Modern UI**: Clean, responsive Bootstrap 5 interface with gradient background
- **Real-time Progress**: Visual progress bar during downloads
- **Multiple Formats**: Download video+audio, video-only, or audio-only streams
- **Quality Options**: Choose from all available quality levels
- **Windows Compatible**: AAC audio encoding for perfect Windows compatibility
- **Auto FFmpeg**: Downloads FFmpeg binaries automatically on first use

## 📋 Prerequisites

- .NET 8.0 SDK or later
- Windows, macOS, or Linux
- Modern web browser (Chrome, Edge, Firefox, Safari)

## 🛠️ Project Structure

```
YouTubeDownloader/
├── Program.cs                          # Application entry point
├── YouTubeDownloader.csproj            # Project file with dependencies
├── Services/
│   └── YouTubeDownloadService.cs       # Core download logic
├── Pages/
│   ├── _Host.cshtml                    # Blazor host page
│   └── Index.razor                     # Main download page
├── Shared/
│   ├── App.razor                       # Root component
│   └── MainLayout.razor                # App layout
└── wwwroot/
    └── css/
        └── site.css                    # Custom styles
```

## 📚 Documentation

This project includes comprehensive documentation:

### Quick Start Guides
- **[REINSTALLME.md](./REINSTALLME.md)** - Bare minimum installation guide
- **[RECREATEME.md](./RECREATEME.md)** - Complete setup and recreation guide

### Reference Documentation
- **[REDEBRIEFME.md](./REDEBRIEFME.md)** - Big picture overview and architecture
- **[REDISCOVERY.md](./REDISCOVERY.md)** - Known issues, solutions, and discoveries
- **[DDREFERENCES.md](./DDREFERENCES.md)** - Developer diagnosis references

### Project Information
- **[CONTRIBUTING.md](./CONTRIBUTING.md)** - How to contribute
- **[CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)** - Community standards
- **[SECURITY.md](./SECURITY.md)** - Security policy and reporting
- **[GOVERNANCE.md](./GOVERNANCE.md)** - Project governance
- **[SUPPORT.md](./SUPPORT.md)** - Getting help
- **[LICENSE.txt](./LICENSE.txt)** - License terms

## 🎯 Quick Start

### Step 1: Clone Repository

**CLI:**
```bash
git clone https://github.com/JasonSilvestri/YouTube-Downloader-Blazor.git
cd YouTube-Downloader-Blazor
```

**Manual:**
1. Navigate to repository on GitHub
2. Click green "Code" button
3. Select "Download ZIP"
4. Extract to desired location
5. Open extracted folder

### Step 2: Install Dependencies

**CLI:**
```bash
dotnet restore
```

**Manual:**
1. Open solution in Visual Studio
2. Visual Studio will automatically restore packages on first load
3. If not, right-click solution → "Restore NuGet Packages"

### Step 3: Build and Run

**CLI:**
```bash
dotnet build
dotnet run
```

**Manual:**
1. In Visual Studio, go to top menu
2. Choose `Build` → `Build Solution` (or press Ctrl+Shift+B)
3. Click the green play button (or press F5)
4. Application will start in your default browser

The application will start and display the URL (typically https://localhost:5001 or http://localhost:5000).

**Note:** On first run, FFmpeg binaries will download automatically (~50MB). This is a one-time process.

## 🎯 Usage

1. **Enter YouTube URL** in the input field
2. **Load Video** to fetch information and check quality options
3. **Choose Format** from available tabs (High Quality, Video+Audio, Video Only, Audio Only)
4. **Select Quality** option that suits your needs
5. **Download** and wait for completion

## 🐛 Troubleshooting

For common issues and solutions, see:
- **[REDISCOVERY.md](./REDISCOVERY.md)** - Known issues and fixes
- **[SUPPORT.md](./SUPPORT.md)** - Getting help
- **[RECREATEME.md](./RECREATEME.md)** - Detailed troubleshooting section

## 🙏 Credits

- **YoutubeExplode** by Tyrrrz - Excellent YouTube API library
- **Xabe.FFmpeg** - .NET FFmpeg wrapper
- **Bootstrap** - UI Framework
- **Microsoft Blazor** - Web framework

## 📞 Support

For support, see [SUPPORT.md](./SUPPORT.md) or contact:

**Jason Silvestri**  
Email: [therealjasonsilvestri@gmail.com](mailto:therealjasonsilvestri@gmail.com)  
Website: [https://www.jsilvestri.com/](https://www.jsilvestri.com/)

## 📝 License

This project is for personal use only. See [LICENSE.txt](./LICENSE.txt) for details.

---

**Remember: Only use this tool for downloading your own content from your own YouTube channel.**

---

[`Home`](/README.md) » **[`Current Directory`](./README.md)**

---

##### [JSopX.com](https://www.jsopx.com/) | [Jason's Official Website](https://www.jsilvestri.com/) | [X](https://www.x.com/JasonSilvestri) | [LinkedIn](http://www.linkedin.com/in/JasonSilvestri) | [GitHub](https://github.com/JasonSilvestri) | [Gmail](mailto:therealjasonsilvestri@gmail.com) | [Phone : 508-851-9445](phoneto:508-851-9445)

###### Copyright © 2026 - All Rights Reserved by Jason Silvestri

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
