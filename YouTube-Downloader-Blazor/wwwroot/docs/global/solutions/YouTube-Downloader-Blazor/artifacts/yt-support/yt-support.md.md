# SUPPORT.md
YouTube Video Downloader - Blazor Server Edition

**Workflow State:** [`COMPLETED`]

---

[`Home`](/README.md) » **[`Artifacts`](../ARTIFACTS-BRIDGE.md)** » [`Check List`](../CHECKLIST.md)

---

## 📄 File: `wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/SUPPORT.md`:

* **Artifact ID:** `yt-support`

* The support file for the YouTube Downloader Blazor project.

> ⚠️ 4 x open/close backtick fencing was used for this markdown code snippet to ensure all child code snippets are wrapped correctly.

````markdown
# Support

## YouTube Video Downloader - Blazor Server Edition

A modern, clean Blazor Server application for downloading videos from YouTube. This tool is specifically designed for content creators to download their own videos from their own channels.

**Workflow State:** [`COMPLETED`]

---

```bash
# For The Cool Kids: Clone This Repository
$ git clone https://github.com/JasonSilvestri/YouTube-Downloader-Blazor.git
```

---

[`Home`](/README.md) » **[`Current Directory`](./README.md)**

---

## Getting Help

Thank you for using the YouTube Video Downloader - Blazor Server Edition. This document will help you get the support you need.

## Documentation Resources

Before reaching out for support, please check these resources:

### Quick Start
* **[README.md](./README.md)** - Project overview and quick introduction
* **[REINSTALLME.md](./REINSTALLME.md)** - Bare minimum installation guide
* **[RECREATEME.md](./RECREATEME.md)** - Complete setup and recreation guide

### Advanced Documentation
* **[REDEBRIEFME.md](./REDEBRIEFME.md)** - Big picture overview and architecture
* **[REDISCOVERY.md](./REDISCOVERY.md)** - Known issues, solutions, and discoveries
* **[DDREFERENCES.md](./DDREFERENCES.md)** - Developer diagnosis references

### Project Information
* **[CONTRIBUTING.md](./CONTRIBUTING.md)** - How to contribute
* **[CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)** - Community standards
* **[SECURITY.md](./SECURITY.md)** - Security policy and reporting
* **[GOVERNANCE.md](./GOVERNANCE.md)** - Project governance

## Common Issues

### "Could not load video information"

**Symptoms:** Error message when entering YouTube URL

**Solutions:**
1. Verify the URL is correct and properly formatted
2. Check internet connection
3. Ensure video isn't private, deleted, or age-restricted
4. Try a different video to isolate the issue

**See:** [REDISCOVERY.md](./REDISCOVERY.md) for more details

### "FFmpeg not available" Warning

**Symptoms:** Yellow warning, no High Quality option

**Solutions:**
1. Wait for first-run FFmpeg download (automatic)
2. Check firewall/antivirus isn't blocking download
3. Verify disk space available (~50MB needed)
4. Use standard quality options as fallback

**See:** [RECREATEME.md](./RECREATEME.md) - Troubleshooting section

### Download Fails or Hangs

**Symptoms:** Progress bar stops, error message appears

**Solutions:**
1. Try a different quality/format option
2. Check available disk space
3. Verify video URL is still valid
4. Check browser console for JavaScript errors
5. Restart the application

### Port Already in Use

**Symptoms:** Application won't start, port error message

**Solutions:**
```bash
# Use a different port
dotnet run --urls "http://localhost:5001"
```

**See:** [RECREATEME.md](./RECREATEME.md) - Troubleshooting section

## Getting Support

### For Technical Issues

1. **Check Documentation First**
   * Review relevant documentation above
   * Search [REDISCOVERY.md](./REDISCOVERY.md) for similar issues

2. **Gather Information**
   * Error messages (exact text)
   * Steps to reproduce
   * Environment details:
     * OS and version
     * .NET version (`dotnet --version`)
     * Browser and version
   * Screenshots if applicable

3. **Contact Support**
   * **Email:** [therealjasonsilvestri@gmail.com](mailto:therealjasonsilvestri@gmail.com)
   * **Subject:** Include "YouTube Downloader Support" in subject line
   * **Include:** All information gathered above

### For Feature Requests

1. Check [CONTRIBUTING.md](./CONTRIBUTING.md) for contribution guidelines
2. Describe the feature and use case clearly
3. Explain why it would be valuable
4. Email: [therealjasonsilvestri@gmail.com](mailto:therealjasonsilvestri@gmail.com)

### For Security Issues

**DO NOT** create public issues for security vulnerabilities.

See [SECURITY.md](./SECURITY.md) for proper reporting procedures.

## Response Times

As this is a private project with limited resources:

* **Critical Security Issues:** Within 24 hours
* **Bug Reports:** 3-5 business days
* **Feature Requests:** As time permits
* **General Questions:** Within 1 week

## Self-Help Resources

### YouTube API / YoutubeExplode
* [YoutubeExplode Documentation](https://github.com/Tyrrrz/YoutubeExplode)
* [YoutubeExplode Issues](https://github.com/Tyrrrz/YoutubeExplode/issues)

### FFmpeg
* [Xabe.FFmpeg Documentation](https://github.com/tomaszzmuda/Xabe.FFmpeg)
* [FFmpeg Official Documentation](https://ffmpeg.org/documentation.html)

### Blazor / .NET
* [Blazor Documentation](https://docs.microsoft.com/en-us/aspnet/core/blazor/)
* [.NET Documentation](https://docs.microsoft.com/en-us/dotnet/)

### Bootstrap
* [Bootstrap Documentation](https://getbootstrap.com/docs/)

## Community Standards

When seeking support:

* Be respectful and professional
* Provide complete information
* Be patient - responses may take time
* Follow up if issue is resolved
* Consider contributing solutions back to documentation

See [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md) for complete community standards.

## Feedback

Your feedback helps improve this project:

* Found a bug? Report it!
* Have a suggestion? Share it!
* Fixed something yourself? Consider contributing!

See [CONTRIBUTING.md](./CONTRIBUTING.md) for contribution guidelines.

## Contact Information

**Project Maintainer:** Jason Silvestri

**Email:** [therealjasonsilvestri@gmail.com](mailto:therealjasonsilvestri@gmail.com)  
**Phone:** [508-851-9445](tel:508-851-9445)  
**Website:** [https://www.jsilvestri.com/](https://www.jsilvestri.com/)  
**GitHub:** [https://github.com/JasonSilvestri](https://github.com/JasonSilvestri)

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
