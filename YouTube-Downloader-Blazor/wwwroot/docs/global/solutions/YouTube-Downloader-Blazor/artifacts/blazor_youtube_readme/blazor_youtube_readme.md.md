# RECREATEME.md

YouTube Video Downloader - Blazor Server Edition

**Workflow State:** [`COMPLETED`]

---

[`Home`](/README.md) » **[`Artifacts`](../ARTIFACTS-BRIDGE.md)** » [`Check List`](../CHECKLIST.md)

---

## 📄 File: `wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/RECREATEME.md`:

* **Artifact ID:** `blazor_youtube_readme`

* The Complete Recreation Guide file for the YouTube Downloader Blazor project.

> ⚠️ 4 x open/close backtick fencing was used for this markdown code snippet to ensure all child code snippets are wrapped correctly.

````markdown
# RECREATEME - Complete Recreation Guide

A modern, clean Blazor Server application for downloading videos from YouTube. This tool is specifically designed for content creators to download their own videos from their own channels.

**Workflow State:** [`COMPLETED`]

---

```bash
# For The Cool Kids: Clone This Repository
$ git clone https://github.com/JasonSilvestri/YouTube-Downloader-Blazor.git
```

---

[`Home`](/README.md) » **[`Current Directory`](./README.md)** » [`Artifacts`](/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/ARTIFACTS-BRIDGE.md) » [`Check List`](/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/CHECKLIST.md)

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
- **File Size Display**: See file sizes before downloading
- **Windows Compatible**: AAC audio encoding for perfect Windows compatibility
- **Auto FFmpeg**: Downloads FFmpeg binaries automatically on first use
- **Blazor Server**: Fast, efficient server-side rendering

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
    └── docs/
        └── global/                     # Docs relative to all solutions
            ├── common/                 # Common guidelines
            ├── solutions/              # Solution-specific docs
            ├── technologies/           # Project tech stacks
            ├── templates/              # Common doc templates
            └── vs-templates/           # VS project templates
```

## 📦 Installation & Setup

### Step 1: Create New Blazor Server Project

```bash
dotnet new blazorserver -n YouTubeDownloader
cd YouTubeDownloader
```

### Step 2: Install NuGet Packages

```bash
dotnet add package YoutubeExplode
dotnet add package Xabe.FFmpeg
```

These packages provide:

- **YoutubeExplode**: YouTube video information and stream downloading
- **Xabe.FFmpeg**: FFmpeg wrapper for high-quality video+audio merging

### Step 3: Copy Files

Replace/add the following files from this artifact:

1. **YouTubeDownloader.csproj** - Replace existing
2. **Program.cs** - Replace existing
3. **Services/YouTubeDownloadService.cs** - Create new folder and file
4. **Pages/_Host.cshtml** - Replace existing
5. **Pages/Index.razor** - Replace existing
6. **Shared/App.razor** - Replace existing
7. **Shared/MainLayout.razor** - Replace existing
8. **wwwroot/css/site.css** - Replace existing

### Step 4: Build and Run

**CLI:**

```bash
dotnet build
dotnet run
```

**Manual:**

1. In Visual Studio, go to the top menu
2. Choose `Build` → `Build Solution` (or press Ctrl+Shift+B)
3. Once build completes, click the green play button (or press F5)
4. The application will launch in your default browser

The application will start and display the URL (typically https://localhost:5001 or http://localhost:5000).

## 🎯 Usage

1. **Enter YouTube URL**: Paste a YouTube video URL into the input field
2. **Load Video**: Click "Load Video" to fetch video information
3. **Check Quality Options**: 
   - If FFmpeg is available, you'll see a "High Quality" tab with merged video+audio
   - Green badge indicates FFmpeg is ready
   - Yellow warning means fallback to standard quality
4. **Choose Format**: Select from available tabs:
   - **High Quality** (if available): Best video merged with AAC audio via FFmpeg
   - **Video + Audio**: Combined streams (no merging required)
   - **Video Only**: High-quality video without audio
   - **Audio Only**: Audio streams for music/podcasts
5. **Select Quality**: Choose your preferred quality/size
6. **Download**: Click on your chosen option and wait for the download to complete

### First Run Note

On first run, the application will automatically download FFmpeg binaries (~50MB). This only happens once and enables high-quality downloads.

## 🔧 Technical Details

### Key Technologies

- **Blazor Server**: Microsoft's server-side web framework
- **YoutubeExplode**: Robust YouTube API library by Tyrrrz
- **Xabe.FFmpeg**: .NET wrapper for FFmpeg video processing
- **Bootstrap 5**: Modern, responsive UI framework
- **Bootstrap Icons**: Comprehensive icon library

### How It Works

1. User enters YouTube URL
2. `YouTubeDownloadService` queries YouTube using YoutubeExplode
3. Available streams are fetched and FFmpeg availability is checked
4. User selects desired stream (HQ merged or standard)
5. For HQ downloads:
   - Best video stream is downloaded
   - Best audio stream is downloaded
   - FFmpeg merges them with AAC encoding
6. For standard downloads:
   - File is downloaded directly
7. JavaScript interop triggers browser download
8. File is saved to user's downloads folder

### Performance Considerations

- **FFmpeg Auto-Download**: First run downloads ~50MB of FFmpeg binaries (one-time)
- **Temp Files**: HQ downloads use temp files which are automatically cleaned up
- **Progress Tracking**: Real-time progress for all download stages
- **Async/await**: Throughout for UI responsiveness
- **Memory Efficient**: Streams data rather than loading everything into memory
- **Blazor SignalR**: Maintains real-time UI updates

## 🐛 Troubleshooting

### "Could not load video information"

- Verify the YouTube URL is correct and accessible
- Check your internet connection
- Ensure the video isn't private or age-restricted

### Download Fails

- Some videos may have restrictions
- Very large videos might timeout (adjust if needed)
- Check browser console for JavaScript errors

### "FFmpeg not available" Warning

- This is normal on first run - FFmpeg will download automatically
- If download fails, check firewall/antivirus settings
- Manual fix: Download FFmpeg and set `FFmpeg.ExecutablesPath` in code

### High Quality Option Missing

- Video might not have separate video/audio streams
- Use standard quality options instead
- Some older videos only have muxed streams

### Port Already in Use

**CLI:**

```bash
dotnet run --urls "http://localhost:5001"
```

**Manual:**

1. In Visual Studio, right-click project → Properties
2. Navigate to Debug → General → Open debug launch profiles UI
3. Change "App URL" to desired port
4. Save and restart application

## 🔐 Security Notes

- This application runs locally on your machine
- No data is sent to external servers (except YouTube for video info)
- Downloads are temporary in server memory
- All processing happens server-side for security

## 📝 License

This project is for personal use only. Respect copyright laws and YouTube's Terms of Service.

## 🙏 Credits

- **YoutubeExplode** by Tyrrrz - Excellent YouTube API library
- **Xabe.FFmpeg** - .NET FFmpeg wrapper
- **Bootstrap** - UI Framework
- **Microsoft Blazor** - Web framework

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

## 🚀 Why This is Better Than Python/Bottle

1. **More Reliable FFmpeg**: Auto-downloads and configures FFmpeg vs system PATH hunting
2. **Better Error Handling**: Type-safe C# vs Python subprocess guessing
3. **Cleaner UI**: Modern Blazor components vs basic Bottle templates
4. **Progress Tracking**: Real-time updates for all stages including FFmpeg merge
5. **Cross-Platform**: Works consistently on Windows/Mac/Linux
6. **No System Dependencies**: Bundles everything needed (except .NET runtime)

## 🚀 Future Enhancements

Potential improvements you could add:

- Playlist support
- Download history
- Custom download location
- Format conversion (requires FFmpeg)
- Channel bulk downloads
- Download queue management

## 📞 Support

> ⚠️ By clicking any of the links below, you acknowledge that you will be leaving this repository and going to an external vendor's website and/or application. 

For issues or questions about the code, refer to:

- [YoutubeExplode Documentation](https://github.com/Tyrrrz/YoutubeExplode)
- [Blazor Documentation](https://docs.microsoft.com/en-us/aspnet/core/blazor/)
- [Bootstrap Documentation](https://getbootstrap.com/docs/)

---

[`Home`](/README.md) » **[`Current Directory`](./README.md)** » [`Artifacts`](/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/ARTIFACTS-BRIDGE.md) » [`Check List`](/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/CHECKLIST.md)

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
