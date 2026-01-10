# YouTubeDownloadService.cs

YouTube Video Downloader - Blazor Server Edition

**Workflow State:** [`COMPLETED`]

---

[`Home`](/README.md) » **[`Artifacts`](../ARTIFACTS-BRIDGE.md)** » [`Check List`](../CHECKLIST.md)

---

## 📄 File: `Services/YouTubeDownloadService.cs`:

* **Artifact ID:** `blazor_youtube_service`

* The main Program.cs file for the YouTube Downloader Blazor project.

```csharp
using YoutubeExplode;
using YoutubeExplode.Videos;
using YoutubeExplode.Videos.Streams;

namespace YouTubeDownloader.Services;

public class YouTubeDownloadService
{
    private readonly YoutubeClient _youtube = new();

    public async Task<VideoInfo?> GetVideoInfoAsync(string url)
    {
        try
        {
            var video = await _youtube.Videos.GetAsync(url);
            var streamManifest = await _youtube.Videos.Streams.GetManifestAsync(video.Id);

            var muxedStreams = streamManifest.GetMuxedStreams().OrderByDescending(s => s.VideoQuality).ToList();
            var videoStreams = streamManifest.GetVideoOnlyStreams().OrderByDescending(s => s.VideoQuality).ToList();
            var audioStreams = streamManifest.GetAudioOnlyStreams().OrderByDescending(s => s.Bitrate).ToList();

            return new VideoInfo
            {
                Title = video.Title,
                Author = video.Author.ChannelTitle,
                Duration = video.Duration?.ToString(@"hh\:mm\:ss") ?? "Unknown",
                ThumbnailUrl = video.Thumbnails.GetWithHighestResolution().Url,
                MuxedStreams = muxedStreams.Select(s => new StreamOption
                {
                    Quality = s.VideoQuality.Label,
                    Format = s.Container.Name,
                    Size = $"{s.Size.MegaBytes:F2} MB",
                    StreamInfo = s
                }).ToList(),
                VideoStreams = videoStreams.Select(s => new StreamOption
                {
                    Quality = s.VideoQuality.Label,
                    Format = s.Container.Name,
                    Size = $"{s.Size.MegaBytes:F2} MB",
                    StreamInfo = s
                }).ToList(),
                AudioStreams = audioStreams.Select(s => new StreamOption
                {
                    Quality = $"{s.Bitrate.KiloBitsPerSecond:F0} kbps",
                    Format = s.Container.Name,
                    Size = $"{s.Size.MegaBytes:F2} MB",
                    StreamInfo = s
                }).ToList()
            };
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error getting video info: {ex.Message}");
            return null;
        }
    }

    public async Task<byte[]?> DownloadVideoAsync(IStreamInfo streamInfo, IProgress<double>? progress = null)
    {
        try
        {
            using var memoryStream = new MemoryStream();
            await _youtube.Videos.Streams.CopyToAsync(streamInfo, memoryStream, progress);
            return memoryStream.ToArray();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error downloading video: {ex.Message}");
            return null;
        }
    }
}

public class VideoInfo
{
    public string Title { get; set; } = string.Empty;
    public string Author { get; set; } = string.Empty;
    public string Duration { get; set; } = string.Empty;
    public string ThumbnailUrl { get; set; } = string.Empty;
    public List<StreamOption> MuxedStreams { get; set; } = new();
    public List<StreamOption> VideoStreams { get; set; } = new();
    public List<StreamOption> AudioStreams { get; set; } = new();
}

public class StreamOption
{
    public string Quality { get; set; } = string.Empty;
    public string Format { get; set; } = string.Empty;
    public string Size { get; set; } = string.Empty;
    public IStreamInfo? StreamInfo { get; set; }
}


```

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
