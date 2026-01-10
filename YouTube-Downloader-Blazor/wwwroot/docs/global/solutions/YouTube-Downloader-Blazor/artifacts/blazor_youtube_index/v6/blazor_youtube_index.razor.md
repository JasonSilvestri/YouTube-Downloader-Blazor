# Index.razor

YouTube Video Downloader - Blazor Server Edition

**Workflow State:** [`COMPLETED`]

---

[`Home`](/README.md) » **[`Artifacts`](../ARTIFACTS-BRIDGE.md)** » [`Check List`](../CHECKLIST.md)

---

## 📄 File: `Components/Pages/Index.razor`:

* **Artifact ID:** `blazor_youtube_index`

* The Index Razor file for the YouTube Downloader Blazor project.

```razor
@page "/"
@rendermode InteractiveServer

@using YouTube_Downloader_Blazor.Services
@using YouTube_Downloader_Blazor.Components
@using Microsoft.JSInterop
@inject YouTubeDownloadService DownloadService
@inject IJSRuntime JS

<PageTitle>YouTube Video Downloader</PageTitle>

<div class="container mt-5">
    <div class="row justify-content-center">
        <div class="col-lg-10">

            <!-- Terms of Service Notice -->
            <div class="alert alert-warning shadow-sm mb-4">
                <h5 class="alert-heading"><i class="bi bi-info-circle-fill me-2"></i>Terms of Service Notice</h5>
                <p class="mb-0">
                    This tool is intended <strong>solely for downloading your own content</strong> from your own YouTube channel.
                    By using this application, you acknowledge that:
                </p>
                <ul class="mb-0 mt-2">
                    <li>You own the copyright to the videos you are downloading</li>
                    <li>You will not share this tool or use it to download others' content</li>
                    <li>Any misuse is your sole responsibility</li>
                    <li>YouTube's Terms of Service permits creators to download their own content</li>
                </ul>
            </div>

            <div class="card shadow-lg">
                <div class="card-header bg-danger text-white">
                    <h3 class="mb-0"><i class="bi bi-youtube me-2"></i>YouTube Video Downloader</h3>
                </div>
                <div class="card-body">

                    <!-- URL Input -->
                    <div class="mb-4">
                        <label for="videoUrl" class="form-label fw-bold">YouTube Video URL</label>
                        <div class="input-group input-group-lg">
                            <span class="input-group-text"><i class="bi bi-link-45deg"></i></span>
                            <input type="text"
                                   class="form-control"
                                   id="videoUrl"
                                   @bind="videoUrl"
                                   placeholder="https://www.youtube.com/watch?v=..."
                                   @bind:event="oninput">
                            <button class="btn btn-danger"
                                    @onclick="LoadVideoInfo"
                                    disabled="@isLoading">
                                @if (isLoading)
                                {
                                    <span class="spinner-border spinner-border-sm me-2"></span>
                                }
                                <i class="bi bi-search me-2"></i>Load Video
                            </button>
                        </div>
                        @if (!string.IsNullOrEmpty(errorMessage))
                        {
                            <div class="alert alert-danger mt-3" role="alert">
                                <i class="bi bi-exclamation-triangle-fill me-2"></i>@errorMessage
                            </div>
                        }
                    </div>

                    <!-- Video Info Display -->
                    @if (videoInfo != null)
                    {
                        <div class="video-info mb-4">
                            <div class="row">
                                <div class="col-md-4">
                                    <img src="@videoInfo.ThumbnailUrl" class="img-fluid rounded shadow" alt="Video thumbnail">
                                </div>
                                <div class="col-md-8">
                                    <h4 class="mb-3">@videoInfo.Title</h4>
                                    <p class="mb-2"><strong>Channel:</strong> @videoInfo.Author</p>
                                    <p class="mb-2"><strong>Duration:</strong> @videoInfo.Duration</p>
                                </div>
                            </div>
                        </div>

                        <!-- Download Options -->
                        <!-- FFmpeg Status Badge -->
                        @if (videoInfo.FFmpegAvailable && videoInfo.HighQualityOption != null)
                        {
                            <div class="alert alert-success mb-3">
                                <i class="bi bi-check-circle-fill me-2"></i>
                                <strong>High Quality Mode Available!</strong> FFmpeg is ready for best quality downloads.
                            </div>
                        }
                        else if (!videoInfo.FFmpegAvailable)
                        {
                            <div class="alert alert-warning mb-3">
                                <i class="bi bi-exclamation-triangle-fill me-2"></i>
                                <strong>Standard Quality Mode:</strong> FFmpeg not available. Using standard quality streams.
                            </div>
                        }

                        <div class="download-options">
                            <ul class="nav nav-tabs mb-3" role="tablist">
                                @if (videoInfo.HighQualityOption != null)
                                {
                                    <li class="nav-item">
                                        <button class="nav-link @(activeTab == "hq" ? "active" : "")"
                                                @onclick="@(() => activeTab = "hq")">
                                            <i class="bi bi-award-fill me-2"></i>High Quality
                                            <span class="badge bg-success ms-2">Best</span>
                                        </button>
                                    </li>
                                }
                                <li class="nav-item">
                                    <button class="nav-link @(activeTab == "muxed" ? "active" : "")"
                                            @onclick="@(() => activeTab = "muxed")">
                                        <i class="bi bi-file-earmark-play me-2"></i>Video + Audio
                                    </button>
                                </li>
                                <li class="nav-item">
                                    <button class="nav-link @(activeTab == "video" ? "active" : "")"
                                            @onclick="@(() => activeTab = "video")">
                                        <i class="bi bi-film me-2"></i>Video Only
                                    </button>
                                </li>
                                <li class="nav-item">
                                    <button class="nav-link @(activeTab == "audio" ? "active" : "")"
                                            @onclick="@(() => activeTab = "audio")">
                                        <i class="bi bi-music-note me-2"></i>Audio Only
                                    </button>
                                </li>
                            </ul>


                            <div class="tab-content">
                                @if (activeTab == "hq" && videoInfo.HighQualityOption != null)
                                {
                                    <div class="list-group">
                                        <button class="list-group-item list-group-item-action d-flex justify-content-between align-items-center"
                                                @onclick="() => DownloadHighQuality()"
                                                disabled="@isDownloading">
                                            <div>
                                                <strong>@videoInfo.HighQualityOption.Quality</strong> - @videoInfo.HighQualityOption.Format
                                                <span class="badge bg-success ms-2">FFmpeg Merged</span>
                                                <span class="badge bg-secondary ms-2">@videoInfo.HighQualityOption.Size</span>
                                                <br />
                                                <small class="text-muted">Best video quality + AAC audio (Windows compatible)</small>
                                            </div>
                                            <i class="bi bi-download"></i>
                                        </button>
                                    </div>
                                }
                                @if (activeTab == "muxed" && videoInfo.MuxedStreams.Any())
                                {
                                    <div class="list-group">
                                        @foreach (var stream in videoInfo.MuxedStreams)
                                        {
                                            <button class="list-group-item list-group-item-action d-flex justify-content-between align-items-center"
                                                    @onclick="() => DownloadStream(stream)"
                                                    disabled="@isDownloading">
                                                <div>
                                                    <strong>@stream.Quality</strong> - @stream.Format
                                                    <span class="badge bg-secondary ms-2">@stream.Size</span>
                                                </div>
                                                <i class="bi bi-download"></i>
                                            </button>
                                        }
                                    </div>
                                }
                                @if (activeTab == "video" && videoInfo.VideoStreams.Any())
                                {
                                    <div class="list-group">
                                        @foreach (var stream in videoInfo.VideoStreams)
                                        {
                                            <button class="list-group-item list-group-item-action d-flex justify-content-between align-items-center"
                                                    @onclick="() => DownloadStream(stream)"
                                                    disabled="@isDownloading">
                                                <div>
                                                    <strong>@stream.Quality</strong> - @stream.Format
                                                    <span class="badge bg-secondary ms-2">@stream.Size</span>
                                                </div>
                                                <i class="bi bi-download"></i>
                                            </button>
                                        }
                                    </div>
                                }
                                @if (activeTab == "audio" && videoInfo.AudioStreams.Any())
                                {
                                    <div class="list-group">
                                        @foreach (var stream in videoInfo.AudioStreams)
                                        {
                                            <button class="list-group-item list-group-item-action d-flex justify-content-between align-items-center"
                                                    @onclick="() => DownloadStream(stream)"
                                                    disabled="@isDownloading">
                                                <div>
                                                    <strong>@stream.Quality</strong> - @stream.Format
                                                    <span class="badge bg-secondary ms-2">@stream.Size</span>
                                                </div>
                                                <i class="bi bi-download"></i>
                                            </button>
                                        }
                                    </div>
                                }
                            </div>

                            @if (isDownloading)
                            {
                                <div class="mt-4">
                                    <div class="d-flex justify-content-between mb-2">
                                        <span>Downloading...</span>
                                        <span>@downloadProgress.ToString("F0")%</span>
                                    </div>
                                    <div class="progress" style="height: 25px;">
                                        <div class="progress-bar progress-bar-striped progress-bar-animated bg-danger"
                                             style="width: @(downloadProgress)%">
                                        </div>
                                    </div>
                                </div>
                            }
                        </div>
                    }
                </div>
            </div>
        </div>
    </div>
</div>

@code {
    private string videoUrl = string.Empty;
    private VideoInfo? videoInfo;
    private string errorMessage = string.Empty;
    private bool isLoading = false;
    private bool isDownloading = false;
    private double downloadProgress = 0;
    private string activeTab = "hq";

    private async Task LoadVideoInfo()
    {
        if (string.IsNullOrWhiteSpace(videoUrl))
        {
            errorMessage = "Please enter a valid YouTube URL";
            return;
        }

        isLoading = true;
        errorMessage = string.Empty;
        videoInfo = null;
        StateHasChanged();

        try
        {
            videoInfo = await DownloadService.GetVideoInfoAsync(videoUrl);

            if (videoInfo == null)
            {
                errorMessage = "Could not load video information. Please check the URL and try again.";
            }
            else
            {
                // Set default tab based on what's available
                if (videoInfo.HighQualityOption != null)
                {
                    activeTab = "hq";
                }
                else if (videoInfo.MuxedStreams.Any())
                {
                    activeTab = "muxed";
                }
                else if (videoInfo.VideoStreams.Any())
                {
                    activeTab = "video";
                }
                else if (videoInfo.AudioStreams.Any())
                {
                    activeTab = "audio";
                }
            }
        }
        catch (Exception ex)
        {
            errorMessage = $"Error: {ex.Message}";
        }
        finally
        {
            isLoading = false;
            StateHasChanged();
        }
    }

    private async Task DownloadHighQuality()
    {
        if (videoInfo == null) return;

        isDownloading = true;
        downloadProgress = 0;
        StateHasChanged();

        var progress = new Progress<double>(p =>
        {
            downloadProgress = p * 100;
            InvokeAsync(StateHasChanged);
        });

        try
        {
            var data = await DownloadService.DownloadHighQualityAsync(videoUrl, progress);

            if (data != null)
            {
                var fileName = $"{SanitizeFileName(videoInfo!.Title)}.mp4";
                await JS.InvokeVoidAsync("downloadFile", fileName, Convert.ToBase64String(data));
            }
            else
            {
                errorMessage = "High quality download failed. Please try a standard quality option.";
            }
        }
        catch (Exception ex)
        {
            errorMessage = $"Download error: {ex.Message}";
        }
        finally
        {
            isDownloading = false;
            downloadProgress = 0;
            StateHasChanged();
        }
    }

    private async Task DownloadStream(StreamOption stream)
    {
        if (stream.StreamInfo == null) return;

        isDownloading = true;
        downloadProgress = 0;
        StateHasChanged();

        var progress = new Progress<double>(p =>
        {
            downloadProgress = p * 100;
            InvokeAsync(StateHasChanged);
        });

        try
        {
            var data = await DownloadService.DownloadVideoAsync(stream.StreamInfo, progress);

            if (data != null)
            {
                var fileName = $"{SanitizeFileName(videoInfo!.Title)}.{stream.Format}";
                await JS.InvokeVoidAsync("downloadFile", fileName, Convert.ToBase64String(data));
            }
            else
            {
                errorMessage = "Download failed. Please try again.";
            }
        }
        catch (Exception ex)
        {
            errorMessage = $"Download error: {ex.Message}";
        }
        finally
        {
            isDownloading = false;
            downloadProgress = 0;
            StateHasChanged();
        }
    }

    private string SanitizeFileName(string fileName)
    {
        var invalid = Path.GetInvalidFileNameChars();
        return string.Join("_", fileName.Split(invalid, StringSplitOptions.RemoveEmptyEntries)).TrimEnd('.');
    }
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
