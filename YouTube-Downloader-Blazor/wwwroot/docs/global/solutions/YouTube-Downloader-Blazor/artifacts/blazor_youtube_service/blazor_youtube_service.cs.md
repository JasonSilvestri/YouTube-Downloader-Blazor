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
using System;
using Xabe.FFmpeg;
using Xabe.FFmpeg.Downloader;
using YoutubeExplode;
using YoutubeExplode.Common;
using YoutubeExplode.Videos;
using YoutubeExplode.Videos.Streams;

namespace YouTube_Downloader_Blazor.Services;

public class YouTubeDownloadService
{
    private readonly YoutubeClient _youtube = new();
    private bool _ffmpegInitialized = false;
    private bool _ffmpegAvailable = false;

    public async Task<bool> EnsureFFmpegAsync()
    {
        if (_ffmpegInitialized) return _ffmpegAvailable;

        try
        {
            // Try to find FFmpeg in system PATH first
            var ffmpegPath = FFmpeg.ExecutablesPath;
            if (string.IsNullOrEmpty(ffmpegPath))
            {
                // Download FFmpeg binaries automatically
                await FFmpegDownloader.GetLatestVersion(FFmpegVersion.Official);
            }
            _ffmpegAvailable = true;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"FFmpeg initialization failed: {ex.Message}");
            _ffmpegAvailable = false;
        }

        _ffmpegInitialized = true;
        return _ffmpegAvailable;
    }

    public async Task<VideoInfo?> GetVideoInfoAsync(string url)
    {
        try
        {
            var video = await _youtube.Videos.GetAsync(url);
            var streamManifest = await _youtube.Videos.Streams.GetManifestAsync(video.Id);

            var muxedStreams = streamManifest.GetMuxedStreams().OrderByDescending(s => s.VideoQuality).ToList();
            var videoStreams = streamManifest.GetVideoOnlyStreams().OrderByDescending(s => s.VideoQuality).ToList();
            var audioStreams = streamManifest.GetAudioOnlyStreams().OrderByDescending(s => s.Bitrate).ToList();

            // Check FFmpeg availability for HQ option
            var ffmpegReady = await EnsureFFmpegAsync();

            return new VideoInfo
            {
                Title = video.Title,
                Author = video.Author.ChannelTitle,
                Duration = video.Duration?.ToString(@"hh\:mm\:ss") ?? "Unknown",
                ThumbnailUrl = video.Thumbnails.GetWithHighestResolution().Url,
                FFmpegAvailable = ffmpegReady,
                MuxedStreams = muxedStreams.Select(s => new StreamOption
                {
                    Quality = s.VideoQuality.Label,
                    Format = s.Container.Name,
                    Size = $"{s.Size.MegaBytes:F2} MB",
                    StreamInfo = s,
                    IsHighQuality = false
                }).ToList(),
                VideoStreams = videoStreams.Select(s => new StreamOption
                {
                    Quality = s.VideoQuality.Label,
                    Format = s.Container.Name,
                    Size = $"{s.Size.MegaBytes:F2} MB",
                    StreamInfo = s,
                    IsHighQuality = false
                }).ToList(),
                AudioStreams = audioStreams.Select(s => new StreamOption
                {
                    Quality = $"{s.Bitrate.KiloBitsPerSecond:F0} kbps",
                    Format = s.Container.Name,
                    Size = $"{s.Size.MegaBytes:F2} MB",
                    StreamInfo = s,
                    IsHighQuality = false
                }).ToList(),
                // Add HQ merged option if FFmpeg is available
                HighQualityOption = ffmpegReady && videoStreams.Any() && audioStreams.Any()
                    ? new StreamOption
                    {
                        Quality = videoStreams.First().VideoQuality.Label,
                        Format = "mp4 (HQ Merged)",
                        Size = $"~{(videoStreams.First().Size.MegaBytes + audioStreams.First().Size.MegaBytes):F2} MB",
                        StreamInfo = null, // Special case - we'll handle this differently
                        IsHighQuality = true
                    }
                    : null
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

    public async Task<byte[]?> DownloadHighQualityAsync(string videoUrl, IProgress<double>? progress = null)
    {
        try
        {
            if (!await EnsureFFmpegAsync())
            {
                throw new InvalidOperationException("FFmpeg is not available");
            }

            var video = await _youtube.Videos.GetAsync(videoUrl);
            var streamManifest = await _youtube.Videos.Streams.GetManifestAsync(video.Id);

            // Get best video and audio streams
            var videoStream = streamManifest.GetVideoOnlyStreams()
                .Where(s => s.Container.Name == "mp4")
                .OrderByDescending(s => s.VideoQuality)
                .FirstOrDefault();

            var audioStream = streamManifest.GetAudioOnlyStreams()
                .OrderByDescending(s => s.Bitrate)
                .FirstOrDefault();

            if (videoStream == null || audioStream == null)
            {
                throw new InvalidOperationException("Could not find suitable video or audio stream");
            }

            // Download video and audio to temp files
            var tempDir = Path.Combine(Path.GetTempPath(), "youtube_download_" + Guid.NewGuid());
            Directory.CreateDirectory(tempDir);

            try
            {
                var videoPath = Path.Combine(tempDir, "video.mp4");
                var audioPath = Path.Combine(tempDir, $"audio.{audioStream.Container.Name}");
                var outputPath = Path.Combine(tempDir, "output.mp4");

                // Download video (50% of progress)
                progress?.Report(0.1);
                using (var videoFileStream = File.Create(videoPath))
                {
                    var videoProgress = new Progress<double>(p => progress?.Report(p * 0.4));
                    await _youtube.Videos.Streams.CopyToAsync(videoStream, videoFileStream, videoProgress);
                }

                // Download audio (next 40% of progress)
                progress?.Report(0.5);
                using (var audioFileStream = File.Create(audioPath))
                {
                    var audioProgress = new Progress<double>(p => progress?.Report(0.4 + (p * 0.3)));
                    await _youtube.Videos.Streams.CopyToAsync(audioStream, audioFileStream, audioProgress);
                }

                // Merge with FFmpeg (final 10%)
                progress?.Report(0.8);
                var conversion = await FFmpeg.Conversions.FromSnippet.AddAudio(videoPath, audioPath, outputPath);

                // Set output format and codec settings for Windows compatibility
                conversion.SetOutput(outputPath);
                conversion.AddParameter("-c:v copy"); // Copy video stream (no re-encode)
                conversion.AddParameter("-c:a aac"); // Convert audio to AAC
                conversion.AddParameter("-b:a 192k"); // Audio bitrate
                conversion.AddParameter("-movflags +faststart"); // Enable fast start for streaming

                await conversion.Start();

                progress?.Report(0.95);

                // Read merged file
                var result = await File.ReadAllBytesAsync(outputPath);

                progress?.Report(1.0);

                return result;
            }
            finally
            {
                // Cleanup temp directory
                try
                {
                    Directory.Delete(tempDir, true);
                }
                catch
                {
                    // Best effort cleanup
                }
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error in HQ download: {ex.Message}");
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
    public bool FFmpegAvailable { get; set; }
    public List<StreamOption> MuxedStreams { get; set; } = new();
    public List<StreamOption> VideoStreams { get; set; } = new();
    public List<StreamOption> AudioStreams { get; set; } = new();
    public StreamOption? HighQualityOption { get; set; }
}

public class StreamOption
{
    public string Quality { get; set; } = string.Empty;
    public string Format { get; set; } = string.Empty;
    public string Size { get; set; } = string.Empty;
    public IStreamInfo? StreamInfo { get; set; }
    public bool IsHighQuality { get; set; }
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
