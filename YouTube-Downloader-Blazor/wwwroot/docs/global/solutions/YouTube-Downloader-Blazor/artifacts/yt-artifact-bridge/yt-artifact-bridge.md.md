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

# YouTube Video Downloader - Blazor Server Edition Artifact Bridge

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

### **Primary Artifacts (Blazor Application):**

Primary artifacts created during the development of the YouTube Downloader Blazor project.

| #    | Artifact ID                                             | Artifact Creates                        | Condensed Description                                                           | Workflow States |
|:---- |:------------------------------------------------------- |:--------------------------------------- |:------------------------------------------------------------------------------- |:--------------- |
| `1`  | [`yt-workflow-states`](#yt-workflow-states)             | &nbsp;`WORKFLOWSTATES.md`&nbsp;         | Workflow States in which any task or work item could be in at any given time    | [`COMPLETED`]   |
| `2`  | [`yt-artifact-bridge`](#yt-artifact-bridge)             | &nbsp;`ARTIFACTS-BRIDGE.md`&nbsp;       | This document (markdown) that provides high level artifact bridge between files | [`COMPLETED`]   |
| `3`  | [`blazor_youtube_checklist`](#blazor_youtube_checklist) | &nbsp;`CHECKLIST.md`&nbsp;              | Workflow States in which any task or work item could be in at any given time    | [`COMPLETED`]   |
| `4`  | [`blazor_youtube_proj`](#blazor_youtube_proj)           | &nbsp;`YouTubeDownloader.csproj`&nbsp;  | Developer checklist of artifacts that must be implemented.                      | [`COMPLETED`]   |
| `5`  | [`blazor_youtube_program`](#blazor_youtube_program)     | &nbsp;`Program.cs`&nbsp;                | The Project Program file                                                        | [`COMPLETED`]   |
| `6`  | [`blazor_youtube_service`](#blazor_youtube_service)     | &nbsp;`YouTubeDownloadService.cs`&nbsp; | YouTube download service logic                                                  | [`COMPLETED`]   |
| `7`  | [`blazor_youtube_index`](#blazor_youtube_index)         | &nbsp;`Index.razor`&nbsp;               | Main UI component                                                               | [`COMPLETED`]   |
| `8`  | [`blazor_youtube_host`](#blazor_youtube_host)           | &nbsp;`_Host.cshtml`&nbsp;              | Blazor host page                                                                | [`COMPLETED`]   |
| `9`  | [`blazor_youtube_app`](#blazor_youtube_app)             | &nbsp;`App.razor`&nbsp;                 | Blazor application component                                                    | [`COMPLETED`]   |
| `10` | [`blazor_youtube_layout`](#blazor_youtube_layout)       | &nbsp;`MainLayout.razor`&nbsp;          | Main layout component                                                           | [`COMPLETED`]   |
| `11` | [`blazor_youtube_css`](#blazor_youtube_css)             | &nbsp;`site.css`&nbsp;                  | CSS styles for the application                                                  | [`COMPLETED`]   |

### **Documentation Artifacts:**

Documentation artifacts created during the development of the YouTube Downloader Blazor project.

| #    | Artifact ID                                       | Artifact Creates              | Condensed Description                                                                                       | Workflow States |
|:---- |:------------------------------------------------- |:----------------------------- |:----------------------------------------------------------------------------------------------------------- |:--------------- |
| `12` | [`blazor_youtube_readme`](#blazor_youtube_readme) | &nbsp;`RECREATEME.md`&nbsp;   | Complete setup guide for the YouTube Downloader Blazor project                                              | [`COMPLETED`]   |
| `13` | [`yt-readme-short`](#yt-readme-short)             | &nbsp;`README.md`&nbsp;       | Overview and quick start guide for the YouTube Downloader Blazor project                                    | [`COMPLETED`]   |
| `14` | [`yt-reinstallme`](#yt-reinstallme)               | &nbsp;`REINSTALLME.md`&nbsp;  | Bare minimum installation instructions for the YouTube Downloader Blazor project                            | [`COMPLETED`]   |
| `15` | [`yt-redebriefme`](#yt-redebriefme)               | &nbsp;`REDEBRIEFME.md`&nbsp;  | This document providing big picture overview of the YouTube Downloader Blazor project                       | [`COMPLETED`]   |
| `16` | [`yt-rediscovery`](#yt-rediscovery)               | &nbsp;`REDISCOVERY.md`&nbsp;  | Lessons learned, issues encountered, and solutions implemented during the YouTube Downloader Blazor project | [`COMPLETED`]   |
| `17` | [`yt-ddreferences`](#yt-ddreferences)             | &nbsp;`DDREFERENCES.md`&nbsp; | Developer diagnosis handbook for the YouTube Downloader Blazor project                                      | [`COMPLETED`]   |

### **Project Management Artifacts:**

Project documentation artifacts created during the development of the YouTube Downloader Blazor project.

| #    | Artifact ID                                 | Artifact Creates                 | Condensed Description                                                                        | Workflow States |
|:---- |:------------------------------------------- |:-------------------------------- |:-------------------------------------------------------------------------------------------- |:--------------- |
| `18` | [`yt-code-of-conduct`](#yt-code-of-conduct) | &nbsp;`CODE_OF_CONDUCT.md`&nbsp; | Community standards and guidelines for contributors to the YouTube Downloader Blazor project | [`COMPLETED`]   |
| `19` | [`yt-contributing`](#yt-contributing)       | &nbsp;`CONTRIBUTING.md`&nbsp;    | Contribution guidelines for the YouTube Downloader Blazor project                            | [`COMPLETED`]   |
| `20` | [`yt-funding`](#yt-funding)                 | &nbsp;`FUNDING.yml`&nbsp;        | Funding links and information for the YouTube Downloader Blazor project                      | [`COMPLETED`]   |
| `21` | [`yt-governance`](#yt-governance)           | &nbsp;`GOVERNANCE.md`&nbsp;      | Decision-making process and governance structure for the YouTube Downloader Blazor project   | [`COMPLETED`]   |
| `22` | [`yt-license`](#yt-license)                 | &nbsp;`LICENSE.txt`&nbsp;        | Legal terms and conditions for using the YouTube Downloader Blazor project                   | [`COMPLETED`]   |
| `23` | [`yt-security`](#yt-security)               | &nbsp;`SECURITY.md`&nbsp;        | Security policy and guidelines for the YouTube Downloader Blazor project                     | [`COMPLETED`]   |
| `24` | [`yt-support`](#support)                    | &nbsp;`SUPPORT.md`&nbsp;         | Support resources and contact information for the YouTube Downloader Blazor project          | [`COMPLETED`]   |

### **Misc Artifacts:**

One of artifacts created during the development of the YouTube Downloader Blazor project.

| #    | Artifact ID                                           | Artifact Creates                         | Condensed Description                                                | Workflow States |
|:---- |:----------------------------------------------------- |:---------------------------------------- |:-------------------------------------------------------------------- |:--------------- |
| `25` | [`yt-gitignore-snippet`](#yt-gitignore-snippet)       | &nbsp;`.gitignore.txt`&nbsp;             | Special git ignore settings                                          | [`PENDING`]     |
| `26` | [`yt-llms-txt`](#yt-llms-txt)                         | &nbsp;`yt-llms-txt.txt`&nbsp;            | New form of LLM txt support                                          | [`TO DO`]       |
| `26` | [`jsopx-claude-llms-txt`](#jsopx-claude-llms-txt)     | &nbsp;`jsopx-claude-llms-txt.txt`&nbsp;  | New form of LLM txt support                                          | [`TO DO`]       |
| `27` | [`yt-just-claude-template`](#yt-just-claude-template) | &nbsp;`yt-just-claude-template.md`&nbsp; | Test on something private Claude and Jason can share, but not store. | [`TO DO`]       |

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

## blazor_youtube_proj

**Artifact Purpose:** 

The Blazor YouTube Downloader Project File.

#### **Claude Artifact**:

**`blazor_youtube_proj`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_proj`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_proj)

#### **Artifact Creates**:

**`YouTubeDownloader.csproj`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/YouTube-Downloader-Blazor.csproj`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/YouTube-Downloader-Blazor.csproj)

#### **Artifact Static Copy**:

**`blazor_youtube_proj.csproj.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_proj/blazor_youtube_proj.csproj.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_proj/blazor_youtube_proj.csproj.txt)

#### **Artifact Read Me:**

**`blazor_youtube_proj.csproj.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_proj/blazor_youtube_proj.csproj.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_proj/blazor_youtube_proj.csproj.md)

---

## blazor_youtube_program

**Artifact Purpose:** 

**Purpose:** Application configuration and startup.

#### **Claude Artifact**:

**`blazor_youtube_program`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_program`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_program)

#### **Artifact Creates**:

**`Program.cs`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/Program.cs`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/Program.cs)

#### **Artifact Static Copy**:

**`blazor_youtube_program.cs.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_program/blazor_youtube_program.cs.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_program/blazor_youtube_program.cs.txt)

#### **Artifact Read Me:**

**`blazor_youtube_program.cs.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_program/blazor_youtube_program.cs.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_program/blazor_youtube_program.cs.md)

---

## blazor_youtube_service

**Artifact Purpose:** 

Core business logic for YouTube operations.

#### **Claude Artifact**:

**`blazor_youtube_service`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_service`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_service)

#### **Artifact Creates**:

**`YouTubeDownloadService.cs`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/Services/YouTubeDownloadService.cs`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/Services/YouTubeDownloadService.cs)

#### **Artifact Static Copy**:

**`blazor_youtube_service.cs.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_service/blazor_youtube_service.cs.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_service/blazor_youtube_service.cs.txt)

#### **Artifact Read Me:**

**`blazor_youtube_service.cs.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_service/blazor_youtube_service.cs.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_service/blazor_youtube_service.cs.md)

---

## blazor_youtube_index

**Artifact Purpose:** 

Main UI component.

#### **Claude Artifact**:

**`blazor_youtube_index`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_index`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_index)

#### **Artifact Creates**:

**`Index.razor`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/Components/Pages/Home.razor`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/Components/Pages/Home.razor)

#### **Artifact Static Copy**:

**`blazor_youtube_index.razor.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_index/blazor_youtube_index.razor.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_index/blazor_youtube_index.razor.txt)

#### **Artifact Read Me:**

**`blazor_youtube_index.razor.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_index/blazor_youtube_index.razor.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_index/blazor_youtube_index.razor.md)

---

## blazor_youtube_host

**Artifact Purpose:** 

The Blazor YouTube Downloader Host file we update.

#### **Claude Artifact**:

**`blazor_youtube_host`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_host`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_host)

#### **Artifact Creates**:

**`_Host.cshtml`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/Components/App.razor`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/Components/App.razor)

#### **Artifact Static Copy**:

**`blazor_youtube_host.cshtml.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_host/blazor_youtube_host.cshtml.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_host/blazor_youtube_host.cshtml.md)

#### **Artifact Read Me:**

**`blazor_youtube_host.cshtml.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_host/blazor_youtube_host.cshtml.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_host/blazor_youtube_host.cshtml.md)

---

## blazor_youtube_app

**Artifact Purpose:** 

App razor component.

#### **Claude Artifact**:

**`blazor_youtube_app`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_app`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_app)

#### **Artifact Creates**:

**`App.razor`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/Components/App.razor`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/Components/App.razor)

#### **Artifact Static Copy**:

**`blazor_youtube_app.razor.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_app/blazor_youtube_app.razor.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_app/blazor_youtube_app.razor.txt)

#### **Artifact Read Me:**

**`blazor_youtube_app.razor.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_app/blazor_youtube_app.razor.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_app/blazor_youtube_app.razor.md)

---

## blazor_youtube_layout

**Artifact Purpose:** 

MainLayout razor layout.

#### **Claude Artifact**:

**`blazor_youtube_layout`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_layout`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_layout)

#### **Artifact Creates**:

**`MainLayout.razor`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/Components/Layout/MainLayout.razor`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/Components/Layout/MainLayout.razor)

#### **Artifact Static Copy**:

**`blazor_youtube_layout.razor.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_layout/blazor_youtube_layout.razor.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_layout/blazor_youtube_layout.razor.txt)

#### **Artifact Read Me:**

**`blazor_youtube_layout.razor.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_layout/blazor_youtube_layout.razor.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_layout/blazor_youtube_layout.razor.md)

--- 

## blazor_youtube_css

**Artifact Purpose:** 

site css component.

#### **Claude Artifact**:

**`blazor_youtube_css`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_css`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_css)

#### **Artifact Creates**:

**`site.css`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/site.css`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/site.css)

#### **Artifact Static Copy**:

**`blazor_youtube_css.css.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_css/blazor_youtube_css.css.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_css/blazor_youtube_css.css.txt)

#### **Artifact Read Me:**

**`blazor_youtube_css.css.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_css/blazor_youtube_css.css.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_css/blazor_youtube_css.css.md)

---

## **Documentation Artifacts:**

## blazor_youtube_readme

**Artifact Purpose:** 

The complete setup guide for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`blazor_youtube_readme`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_readme`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=blazor_youtube_readme)

#### **Artifact Creates:**

**`RECREATEME.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/RECREATEME.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/RECREATEME.md)

#### **Artifact Static Copy:**

**`blazor_youtube_readme.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_readme/blazor_youtube_readme.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_readme/blazor_youtube_readme.md.txt)

#### **Artifact Read Me:**

**`blazor_youtube_readme.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_readme/blazor_youtube_readme.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_readme/blazor_youtube_readme.md.md)

---

## yt-readme-short

**Artifact Purpose:** 

The README.md file for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-readme-short`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-readme-short`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-readme-short)

#### **Artifact Creates:**

**`README.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/README.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/README.md)

#### **Artifact Static Copy:**

**`yt-readme-short.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-readme-short/yt-readme-short.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-readme-short/yt-readme-short.md.txt)

#### **Artifact Read Me:**

**`yt-readme-short.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-readme-short/yt-readme-short.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-readme-short/yt-readme-short.md.md)

---

## yt-reinstallme

**Artifact Purpose:** 

The bare minimum installation guide for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-reinstallme`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-reinstallme`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-reinstallme)

#### **Artifact Creates:**

**`REINSTALLME.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/REINSTALLME.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/REINSTALLME.md)

#### **Artifact Static Copy:**

**`yt-reinstallme.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-reinstallme/yt-reinstallme.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-reinstallme/yt-reinstallme.md.txt)

#### **Artifact Read Me:**

**`yt-reinstallme.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-reinstallme/yt-reinstallme.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-reinstallme/yt-reinstallme.md.md)

---

## yt-redebriefme

**Artifact Purpose:** 

The bare minimum installation guide for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-redebriefme`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-redebriefme`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-redebriefme)

#### **Artifact Creates:**

**`REDEBRIEFME.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/REDEBRIEFME.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/REDEBRIEFME.md)

#### **Artifact Static Copy:**

**`yt-redebriefme.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-redebriefme/yt-redebriefme.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-redebriefme/yt-redebriefme.md.txt)

#### **Artifact Read Me:**

**`yt-redebriefme.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-redebriefme/yt-redebriefme.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-redebriefme/yt-redebriefme.md.md)

---

## yt-rediscovery

**Artifact Purpose:** 

The lessons learned, issues, solutions guide for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-rediscovery`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-rediscovery`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-rediscovery)

#### **Artifact Creates:**

**`REDISCOVERY.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/REDISCOVERY.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/REDISCOVERY.md)

#### **Artifact Static Copy:**

**`yt-rediscovery.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-rediscovery/yt-rediscovery.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-rediscovery/yt-rediscovery.md.txt)

#### **Artifact Read Me:**

**`yt-rediscovery.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-rediscovery/yt-rediscovery.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-rediscovery/yt-rediscovery.md.md)

---

## yt-ddreferences

**Artifact Purpose:** 

The Developer diagnosis handbook (WDS!) guide for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-ddreferences`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-ddreferences`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-ddreferences)

#### **Artifact Creates:**

**`DDREFERENCES.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/DDREFERENCES.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/DDREFERENCES.md)

#### **Artifact Static Copy:**

**`yt-ddreferences.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-ddreferences/yt-ddreferences.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-ddreferences/yt-ddreferences.md.txt)

#### **Artifact Read Me:**

**`yt-ddreferences.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-ddreferences/yt-ddreferences.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-ddreferences/yt-ddreferences.md.md)

---

## **Project Management Artifacts:**

## yt-code-of-conduct

**Artifact Purpose:** 

The Code of Conduct for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-code-of-conduct`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-code-of-conduct`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-code-of-conduct)

#### **Artifact Creates:**

**`CODE_OF_CONDUCT.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/CODE_OF_CONDUCT.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/CODE_OF_CONDUCT.md)

#### **Artifact Static Copy:**

**`yt-code-of-conduct.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-code-of-conduct/yt-code-of-conduct.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-code-of-conduct/yt-code-of-conduct.md.txt)

#### **Artifact Read Me:**

**`yt-code-of-conduct.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-code-of-conduct/yt-code-of-conduct.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-code-of-conduct/yt-code-of-conduct.md.md)

---

## yt-contributing

**Artifact Purpose:** 

The Contribution Guidelines for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-contributing`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-contributing`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-contributing)

#### **Artifact Creates:**

**`CONTRIBUTING.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/CONTRIBUTING.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/CONTRIBUTING.md)

#### **Artifact Static Copy:**

**`yt-contributing.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-contributing/yt-contributing.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-contributing/yt-contributing.md.txt)

#### **Artifact Read Me:**

**`yt-contributing.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-contributing/yt-contributing.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-contributing/yt-contributing.md.md)

---

## yt-funding

**Artifact Purpose:** 

The Funding file for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-funding`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-funding`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-funding)

#### **Artifact Creates:**

**`FUNDING.yml`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/FUNDING.yml`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/FUNDING.yml)

#### **Artifact Static Copy:**

**`yt-funding.yml.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-funding/yt-funding.yml.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-funding/yt-funding.yml.txt)

#### **Artifact Read Me:**

**`yt-funding.yml.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-funding/yt-funding.yml.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-funding/yt-funding.yml.md)

---

## yt-governance

**Artifact Purpose:** 

The Governance Guidelines for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-governance`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-governance`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-governance)

#### **Artifact Creates:**

**`GOVERNANCE.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/GOVERNANCE.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/GOVERNANCE.md)

#### **Artifact Static Copy:**

**`yt-governance.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-governance/yt-governance.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-governance/yt-governance.md.txt)

#### **Artifact Read Me:**

**`yt-governance.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-governance/yt-governance.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-governance/yt-governance.md.md)

---

## yt-license

**Artifact Purpose:** 

The License file for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-license`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-license`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-license)

#### **Artifact Creates:**

**`LICENSE.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/LICENSE.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/LICENSE.txt)

#### **Artifact Static Copy:**

**`yt-license.txt.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-license/yt-license.txt.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-license/yt-license.txt.txt)

#### **Artifact Read Me:**

**`yt-license.txt.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-license/yt-license.txt.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-license/yt-license.txt.md)

---

## yt-security

**Artifact Purpose:** 

The Security Policy for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-security`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-security`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-security)

#### **Artifact Creates:**

**`SECURITY.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/SECURITY.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/SECURITY.md)

#### **Artifact Static Copy:**

**`yt-security.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-security/yt-security.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-security/yt-security.md.txt)

#### **Artifact Read Me:**

**`yt-security.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-security/yt-security.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-security/yt-security.md.md)

---

## yt-support

**Artifact Purpose:** 

The Support file for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-support`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-support`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-support)

#### **Artifact Creates:**

**`SUPPORT.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/SUPPORT.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/SUPPORT.md)

#### **Artifact Static Copy:**

**`yt-support.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-support/yt-support.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-support/yt-support.md.txt)

#### **Artifact Read Me:**

**`yt-support.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-support/yt-support.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-support/yt-support.md.md)

---

## **Misc Artifacts:**

## yt-gitignore-snippet

**Artifact Purpose:** 

The Support file for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-gitignore-snippet`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-gitignore-snippet`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-gitignore-snippet)

#### **Artifact Creates:**

**`.gitignore`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/.gitignore`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/.gitignore)

#### **Artifact Static Copy:**

**`yt-gitignore-snippet.txt.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-gitignore-snippet/yt-gitignore-snippet.txt.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-gitignore-snippet/yt-gitignore-snippet.txt.txt)

#### **Artifact Read Me:**

**`yt-gitignore-snippet.txt.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-gitignore-snippet/yt-gitignore-snippet.txt.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-gitignore-snippet/yt-gitignore-snippet.txt.md)

---

## yt-llms-txt

**Artifact Purpose:** 

The new LLM support txt file for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-llms-txt`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-llms-txt`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-llms-txt)

#### **Artifact Creates:**

**`yt-llms-txt.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/yt-llms-txt.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/yt-llms-txt.txt)

#### **Artifact Static Copy:**

**`yt-llms-txt.txt.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-llms-txt/yt-llms-txt.txt.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-llms-txt/yt-llms-txt.txt.txt)

#### **Artifact Read Me:**

**`yt-llms-txt.txt.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-llms-txt/yt-llms-txt.txt.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-llms-txt/yt-llms-txt.txt.md)

---

## jsopx-claude-llms-txt

**Artifact Purpose:** 

The new LLM support txt file for the  JSopX.Claude - Enterprise MAUI Hybrid Application Suite project.

#### **Claude Artifact:**

**`jsopx-claude-llms-txt`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=jsopx-claude-llms-txt`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=jsopx-claude-llms-txt)

#### **Artifact Creates:**

**`jsopx-claude-llms-txt.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/jsopx-claude-llms-txt.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/jsopx-claude-llms-txt.txt)

#### **Artifact Static Copy:**

**`jsopx-claude-llms-txt.txt.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/jsopx-claude-llms-txt/jsopx-claude-llms-txt.txt.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/jsopx-claude-llms-txt/jsopx-claude-llms-txt.txt.txt)

#### **Artifact Read Me:**

**`jsopx-claude-llms-txt.txt.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/jsopx-claude-llms-txt/jsopx-claude-llms-txt.txt.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/jsopx-claude-llms-txt/jsopx-claude-llms-txt.txt.md)

---

## yt-just-claude-template

**Artifact Purpose:** 

The test private Claude/Jason file for the YouTube Downloader Blazor project.

#### **Claude Artifact:**

**`yt-just-claude-template`** 
[`https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-just-claude-template`](https://claude.ai/chat/eba27c7b-f54c-4613-9cf9-f729d0c9f3dd?artifactId=yt-just-claude-template)

#### **Artifact Creates:**

**`yt-just-claude-template.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/yt-just-claude-template.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/tree/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/projects/YouTube-Downloader-Blazor/yt-just-claude-template.md)

#### **Artifact Static Copy:**

**`yt-just-claude-template.md.txt`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-just-claude-template/yt-just-claude-template.md.txt`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-just-claude-template/yt-just-claude-template.md.txt)

#### **Artifact Read Me:**

**`yt-just-claude-template.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-just-claude-template/yt-just-claude-template.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-just-claude-template/yt-just-claude-template.md.md)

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
