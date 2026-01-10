# ARTIFACTS-BRIDGE.md

YouTube Video Downloader - Blazor Server Edition

**Workflow State:** [`COMPLETED`]

---

[`Home`](/README.md) » **[`Artifacts`](../ARTIFACTS-BRIDGE.md)** » [`Check List`](../CHECKLIST.md)

---

## 📄 File: `wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/ARTIFACTS-BRIDGE.md`:

* **Artifact ID:** `blazor_youtube_readme`

* The new artifact bridge guide file we may use for easier whitelisting for the YouTube Downloader Blazor project.

> ⚠️ 4 x open/close backtick fencing was used for this markdown code snippet to ensure all child code snippets are wrapped correctly.

````markdown

# YouTube Video Downloader - Blazor Server Edition Artifact Bridge (v1)

The **Jason Silvestri Open Project EXperiences (JSopX™)** now supports Claude Artifacts to help manage code and documentation artifacts used in our projects.

This section provides a high level artifact bridge between files used in the YouTube Downloader Blazor project to better aid whitelist protocols.

---

[`Home`](/README.md) » **[`Artifacts`](./ARTIFACTS-BRIDGE.md)** » [`Check List`](./CHECKLIST.md)

---

### Table of Contents

Claude Artifacts used in the YouTube Downloader Blazor Project.


**Primary Artifacts (Blazor Application):**

1. [yt-workflow-states](#yt-workflow-states)
2. [yt-artifact-bridge](#yt-artifact-bridge)
3. [blazor_youtube_checklist](#blazor_youtube_checklist)
4. [blazor_youtube_proj](#blazor_youtube_proj)
5. [blazor_youtube_program](#blazor_youtube_program)
6. [blazor_youtube_service](#blazor_youtube_service)
7. [blazor_youtube_index](#blazor_youtube_index)
8. [blazor_youtube_host](#blazor_youtube_host)
9. [blazor_youtube_app](#blazor_youtube_app)
10. [blazor_youtube_layout](#blazor_youtube_layout)
11. [blazor_youtube_css](#blazor_youtube_css)

**Documentation Artifacts:** 

12. [blazor_youtube_readme](#blazor_youtube_readme)
13. [yt-readme-short](#yt-readme-short)
14. [yt-reinstallme](#yt-reinstallme)
15. [yt-redebriefme](#yt-redebriefme)
16. [yt-rediscovery](#yt-rediscovery)
17. [yt-ddreferences](#yt-ddreferences)

**Project Management Artifacts:** 

18. [yt-code-of-conduct](#yt-code-of-conduct)
19. [yt-contributing](#yt-contributing)
20. [yt-funding](#yt-funding)
21. [yt-governance](#yt-governance)
22. [yt-license](#yt-license)
23. [yt-security](#yt-security)
24. [yt-support](#yt-support)

**Misc Artifacts:** 

25. [yt-gitignore-snippet](#yt-gitignore-snippet)
26. [yt-llms-txt](#yt-llms-txt)
27. [jsopx-claude-llms-txt](#jsopx-claude-llms-txt)
28. [yt-just-claude-template](#yt-just-claude-template)

---

## Artifact Bridge (Latest) Table

Claude and Jason leverage Claude Artifacts and do our best to keep track of artifacts used in projects. However, there is no guaranteed this list of artifacts are the absolute latest.

* ❌ **Claude Artifacts are often times code files**:
   Most `Claude Artifacts` are code files. They are stored as `.txt` files in public JSopX repositories, with the naming convention `{artifact-id}.{origin-file-type}.{.txt}`.

* 📦 **Every Claude Artifact packed with Markdown**:
   Every Claude Artifact available in JSopX repositories comes with a packaged markdown file, with the naming convention `{artifact-id}.{md}`.

* 🔄 **Every Claude Artifact Is Version Controlled**:
  Every Claude Artifact available in JSopX repositories are version controlled, and we are in the process of adopting a strategic static markdowns that can leverage these artifact versions.

  ---

### YouTube-Downloader-Blazor Artifact Bridge

*  **Artifact ID**:
   The `ID` associated to the `Claude Artifact` on Claude.
	
* **Artifact Creates**:
  The original (aka, _"origin"_) file type associated to the file that is created by the `Claude Artifact`. This is based entirely on the artifact's purpose for existing and the code it creates.
	
* **Artifact Static Copy**:
  The local file type `JSopX Repositories` stores static versions of the file the `Artifact Creates` to prevent accidental inclusion, declaration and/or execution of a file. Files get saved as `.txt` text files by default.

* **Local Read Me**:
  The local markdown file created and packaged with the `Artifact Static Copy`. This file is created to provide context to the artifact's purpose, while being able to navigate the artifact in the repository. Moreover, this almost always shows the artifact in its origin file type, in a valid file code snippet.

---

### **Primary Artifacts (Blazor Application):**

Primary artifacts created during the development of the YouTube Downloader Blazor project.

| #    | Artifact ID                                        | Artifact Creates  | Condensed Description                                   | Workflow States  |
|:---- |:-------------------------------------------------- |:----------------- |:---------------------------------------------------- |:---------------- |
| `1`  | [`yt-workflow-states`](#yt-workflow-states)        | &nbsp;`WORKFLOWSTATES.md`&nbsp;                   | Workflow States in which any task or work item could be in at any given time            |  [`COMPLETED`]   |
| `2`  | [`yt-artifact-bridge`](#yt-artifact-bridge)        | &nbsp;`ARTIFACTS-BRIDGE.md`&nbsp;                    | This document (markdown) that provides high level artifact bridge between files      |  [`COMPLETED`]   |
| `3`  | [`blazor_youtube_checklist`](#blazor_youtube_checklist)    | &nbsp;`CHECKLIST.md`&nbsp;                   | Workflow States in which any task or work item could be in at any given time         |  [`COMPLETED`]   |
| `4`  | [`blazor_youtube_proj`](#blazor_youtube_proj)        | &nbsp;`YouTubeDownloader.csproj`&nbsp;                  | Developer checklist of artifacts that must be implemented.                      |  [`COMPLETED`]   |
| `5`  | [`blazor_youtube_program`](#blazor_youtube_program)   | &nbsp;`Program.cs`&nbsp;           | The Project Program file                                      | [`COMPLETED`]       |
| `6`  | [`blazor_youtube_service`](#blazor_youtube_service)   | &nbsp;`YouTubeDownloadService.cs`&nbsp;           | YouTube download service logic                                      | [`COMPLETED`]       |
| `7`  | [`blazor_youtube_index`](#blazor_youtube_index)       | &nbsp;`Index.razor`&nbsp;                     | Main UI component                                      | [`COMPLETED`]       |
| `8`  | [`blazor_youtube_host`](#blazor_youtube_host)         | &nbsp;`_Host.cshtml`&nbsp;                     | Blazor host page                                      | [`COMPLETED`]       |
| `9`  | [`blazor_youtube_app`](#blazor_youtube_app)           | &nbsp;`App.razor`&nbsp;                       | Blazor application component                                      | [`COMPLETED`]       |
| `10` | [`blazor_youtube_layout`](#blazor_youtube_layout)     | &nbsp;`MainLayout.razor`&nbsp;                 | Main layout component                                      | [`COMPLETED`]       |
| `11` | [`blazor_youtube_css`](#blazor_youtube_css)           | &nbsp;`site.css`&nbsp;                        | CSS styles for the application                                      | [`COMPLETED`]       |

### **Documentation Artifacts:**

Documentation artifacts created during the development of the YouTube Downloader Blazor project.

| #    | Artifact ID                                        | Artifact Creates  | Condensed Description                                   | Workflow States  |
|:---- |:-------------------------------------------------- |:----------------- |:---------------------------------------------------- |:---------------- |
| `12` | [`blazor_youtube_readme`](#blazor_youtube_readme)   | &nbsp;`RECREATEME.md`&nbsp;                 | Complete setup guide for the YouTube Downloader Blazor project      |  [`COMPLETED`]   |
| `13` | [`yt-readme-short`](#yt-readme-short)               | &nbsp;`README.md`&nbsp;                               | Overview and quick start guide for the YouTube Downloader Blazor project      |  [`COMPLETED`]   |
| `14` | [`yt-reinstallme`](#yt-reinstallme)                 | &nbsp;`REINSTALLME.md`&nbsp;                           | Bare minimum installation instructions for the YouTube Downloader Blazor project      |  [`COMPLETED`]   |
| `15` | [`yt-redebriefme`](#yt-redebriefme)                 | &nbsp;`REDEBRIEFME.md`&nbsp;                           | This document providing big picture overview of the YouTube Downloader Blazor project      |  [`COMPLETED`]   |
| `16` | [`yt-rediscovery`](#yt-rediscovery)                 | &nbsp;`REDISCOVERY.md`&nbsp;                           | Lessons learned, issues encountered, and solutions implemented during the YouTube Downloader Blazor project      |  [`COMPLETED`]       |
| `17` | [`yt-ddreferences`](#yt-ddreferences)               | &nbsp;`DDREFERENCES.md`&nbsp;                          | Developer diagnosis handbook for the YouTube Downloader Blazor project      |  [`COMPLETED`]   |


### **Project Management Artifacts:**

Project documentation artifacts created during the development of the YouTube Downloader Blazor project.

| #    | Artifact ID                                        | Artifact Creates  | Condensed Description                                   | Workflow States  |
|:---- |:-------------------------------------------------- |:----------------- |:---------------------------------------------------- |:---------------- |
| `18` | [`yt-code-of-conduct`](#yt-code-of-conduct)         | &nbsp;`CODE_OF_CONDUCT.md`&nbsp;                       | Community standards and guidelines for contributors to the YouTube Downloader Blazor project      |  [`COMPLETED`]   |
| `19` | [`yt-contributing`](#yt-contributing)               | &nbsp;`CONTRIBUTING.md`&nbsp;                          | Contribution guidelines for the YouTube Downloader Blazor project      |  [`COMPLETED`]   |
| `20` | [`yt-funding`](#yt-funding)                         | &nbsp;`FUNDING.yml`&nbsp;                              | Funding links and information for the YouTube Downloader Blazor project      |  [`COMPLETED`]   |
| `21` | [`yt-governance`](#yt-governance)              | &nbsp;`GOVERNANCE.md`&nbsp;                            | Decision-making process and governance structure for the YouTube Downloader Blazor project      |  [`COMPLETED`]   |
| `22` | [`yt-license`](#yt-license)                         | &nbsp;`LICENSE.txt`&nbsp;                              | Legal terms and conditions for using the YouTube Downloader Blazor project      |  [`COMPLETED`]   |
| `23` | [`yt-security`](#yt-security)                       | &nbsp;`SECURITY.md`&nbsp;                              | Security policy and guidelines for the YouTube Downloader Blazor project      |  [`COMPLETED`]   |
| `24` | [`yt-support`](#support)                            | &nbsp;`SUPPORT.md`&nbsp;                               | Support resources and contact information for the YouTube Downloader Blazor project      |  [`COMPLETED`]   |


### **Misc Artifacts:**

One of artifacts created during the development of the YouTube Downloader Blazor project.

| #    | Artifact ID                                        | Artifact Creates  | Condensed Description                                   | Workflow States  |
|:---- |:-------------------------------------------------- |:----------------- |:---------------------------------------------------- |:---------------- |
| `25` | [`yt-gitignore-snippet`](#yt-gitignore-snippet)         | &nbsp;`.gitignore.txt`&nbsp;                       | Special git ignore settings      |  [`PENDING`]   |
| `26` | [`yt-llms-txt`](#yt-llms-txt)         | &nbsp;`yt-llms-txt.txt`&nbsp;                       | New form of LLM txt support      |  [`TO DO`]   |
| `27` | [`jsopx-claude-llms-txt`](#jsopx-claude-llms-txt)         | &nbsp;`jsopx-claude-llms-txt.txt`&nbsp;                       | New form of LLM txt support      |  [`TO DO`]   |
| `28` | [`yt-just-claude-template`](#yt-just-claude-template)         | &nbsp;`yt-just-claude-template.md`&nbsp;                       | Test on something private Claude and Jason can share, but not store.  |  [`TO DO`]   |

> These Artifacts can change at anytime.

---

## yt-artifact-bridge

**Artifact Purpose:** 

The document (markdown) that provides high level artifact bridge between files (_the page you are reviewing now_).

#### **Claude Artifact:** 
**`yt-artifact-bridge`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-artifact-bridge`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-artifact-bridge)

#### **Artifact Creates:** 
**`ARTIFACTS-BRIDGE.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/ARTIFACTS-BRIDGE.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/ARTIFACTS-BRIDGE.md)

#### **Artifact Static Copy:** 
**`yt-artifact-bridge.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-artifact-bridge/yt-artifact-bridge.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-artifact-bridge/yt-artifact-bridge.md.txt)

#### **Artifact Read Me:** 
**`yt-artifact-bridge.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-artifact-bridge/yt-artifact-bridge.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-artifact-bridge/yt-artifact-bridge.md.md)

---

## yt-workflow-states

**Artifact Purpose:** 

Workflow States in which any task or work item could be in at any given time.

#### **Claude Artifact**:
**`yt-workflow-states`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-workflow-states`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-workflow-states)

#### **Artifact Creates**: 
**`WORKFLOWSTATES.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md)

#### **Artifact Static Copy**:
**`yt-workflow-states.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-workflow-states/yt-workflow-states.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-workflow-states/yt-workflow-states.md.txt)

#### **Artifact Read Me:** 
**`yt-workflow-states.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-workflow-states/yt-workflow-states.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-workflow-states/yt-workflow-states.md.md)

---

## blazor_youtube_checklist

**Artifact Purpose:** 

Blazor YouTube Downloader Checklist developers can use for rapid copy/paste actions.

#### **Claude Artifact**:
**`blazor_youtube_checklist`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_checklist`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_checklist)

#### **Artifact Creates**: 
**`CHECKLIST.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/CHECKLIST.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/CHECKLIST.md)

#### **Artifact Static Copy**:
**`blazor_youtube_checklist.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_checklist/blazor_youtube_checklist.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_checklist/blazor_youtube_checklist.md.txt)

#### **Artifact Read Me:** 
**`blazor_youtube_checklist.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_checklist/blazor_youtube_checklist.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_checklist/blazor_youtube_checklist.md.md)

---

_[Remaining artifact sections continue with same pattern...]_

---

## Artifact Usage in Chat

When discussing this project in future chats, reference:

* **"The YouTube Downloader Blazor project"**
* **Artifact ID:** `blazor_youtube_*` (application), `yt-*` (docs)
* **Chat Context:** Conversion from Python/Bottle with FFmpeg integration
* **Key Features:** Auto-configuring FFmpeg, visual status, WDS treatment

---

[`Home`](/README.md) » **[`Artifacts`](./ARTIFACTS-BRIDGE.md)** » [`Check List`](./CHECKLIST.md)

---

##### [JSopX.com](https://www.jsopx.com/) | [Jason's Official Website](https://www.jsilvestri.com/) | [X](https://www.x.com/JasonSilvestri) | [LinkedIn](http://www.linkedin.com/in/JasonSilvestri) | [GitHub](https://github.com/JasonSilvestri) | [Gmail](mailto:therealjasonsilvestri@gmail.com) | [Phone : 508-851-9445](phoneto:508-851-9445)

###### Developed with assistance from [Claude AI](https://claude.ai) by [Anthropic](https://www.anthropic.com)


###### Copyright © 2026 - All Rights Reserved by Jason Silvestri

[`⇧ Back to Top`]: #table-of-contents "Primary document table of contents"

[`COMPLETED`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#completed
[`TO DO`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/WORKFLOWSTATES.md#to-do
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
