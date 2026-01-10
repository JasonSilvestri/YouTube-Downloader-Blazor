# Developer Checklist for Artifact Implementation

YouTube Video Downloader - Blazor Server Edition

**Workflow State:** [`COMPLETED`]

---

[`Home`](/README.md) » [`Artifacts`](./ARTIFACTS-BRIDGE.md) » **[`Check List`](./CHECKLIST.md)**

---

The following checklist outlines the key components and files that need to be implemented for the YouTube Downloader Blazor project. Each item should be reviewed and checked off as it is completed.

---


## 📄 File: `wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/CHECKLIST.md`:


* **Artifact ID:** `blazor_youtube_app`

* The App razor component for the YouTube Downloader Blazor project.

> ⚠️ 4 x open/close backtick fencing was used for this markdown code snippet to ensure all child code snippets are wrapped correctly.

````markdown

# Developer Checklist for Artifact Implementation

The **Jason Silvestri Open Project EXperiences (JSopX™)** now supports Claude Artifacts to help manage code and documentation artifacts used in our projects.

This section provides a checklist for developers to implement all artifacts.

---

[`Home`](/README.md) » [`Artifacts`](./ARTIFACTS-BRIDGE.md) » **[`Check List`](./CHECKLIST.md)**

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

#### **Artifact Read Me:**

**`yt-artifact-bridge.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-artifact-bridge/yt-artifact-bridge.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-artifact-bridge/yt-artifact-bridge.md.md)

---

## yt-workflow-states

**Artifact Purpose:** 

Workflow States in which any task or work item could be in at any given time.

#### **Artifact Read Me:**

**`yt-workflow-states.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-workflow-states/yt-workflow-states.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-workflow-states/yt-workflow-states.md.md)

---

## blazor_youtube_checklist

**Artifact Purpose:** 

Blazor YouTube Downloader Checklist developers can use for rapid copy/paste actions.

#### **Artifact Read Me:**

**`blazor_youtube_checklist.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_checklist/blazor_youtube_checklist.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_checklist/blazor_youtube_checklist.md.md)

---

## blazor_youtube_proj

**Artifact Purpose:** 

The Blazor YouTube Downloader Project File.

#### **Artifact Read Me:**

**`blazor_youtube_proj.csproj.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_proj/blazor_youtube_proj.csproj.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_proj/blazor_youtube_proj.csproj.md)

---

## blazor_youtube_program

**Artifact Purpose:** 

**Purpose:** Application configuration and startup.

#### **Artifact Read Me:**

**`blazor_youtube_program.cs.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_program/blazor_youtube_program.cs.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_program/blazor_youtube_program.cs.md)

---

## blazor_youtube_service

**Artifact Purpose:** 

Core business logic for YouTube operations.

#### **Artifact Read Me:**

**`blazor_youtube_service.cs.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_service/blazor_youtube_service.cs.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_service/blazor_youtube_service.cs.md)

---

## blazor_youtube_index

**Artifact Purpose:** 

Main UI component.

#### **Artifact Read Me:**

**`blazor_youtube_index.razor.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_index/blazor_youtube_index.razor.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_index/blazor_youtube_index.razor.md)

---

## blazor_youtube_host

**Artifact Purpose:** 

The Blazor YouTube Downloader Host file we update.

#### **Artifact Read Me:**

**`blazor_youtube_host.cshtml.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_host/blazor_youtube_host.cshtml.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_host/blazor_youtube_host.cshtml.md)

---

## blazor_youtube_app

**Artifact Purpose:** 

App razor component.

#### **Artifact Read Me:**

**`blazor_youtube_app.razor.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_app/blazor_youtube_app.razor.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_app/blazor_youtube_app.razor.md)

---

## blazor_youtube_layout

**Artifact Purpose:** 

MainLayout razor layout.

#### **Artifact Read Me:**

**`blazor_youtube_layout.razor.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_layout/blazor_youtube_layout.razor.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_layout/blazor_youtube_layout.razor.md)

--- 

## blazor_youtube_css

**Artifact Purpose:** 

site css component.

#### **Artifact Read Me:**

**`blazor_youtube_css.css.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_css/blazor_youtube_css.css.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_css/blazor_youtube_css.css.md)

---

## **Documentation Artifacts:**

## blazor_youtube_readme

**Artifact Purpose:** 

The complete setup guide for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`blazor_youtube_readme.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_readme/blazor_youtube_readme.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/blazor_youtube_readme/blazor_youtube_readme.md.md)

---

## yt-readme-short

**Artifact Purpose:** 

The README.md file for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-readme-short.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-readme-short/yt-readme-short.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-readme-short/yt-readme-short.md.md)

---

## yt-reinstallme

**Artifact Purpose:** 

The bare minimum installation guide for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-reinstallme.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-reinstallme/yt-reinstallme.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-reinstallme/yt-reinstallme.md.md)

---

## yt-redebriefme

**Artifact Purpose:** 

The bare minimum installation guide for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-redebriefme.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-redebriefme/yt-redebriefme.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-redebriefme/yt-redebriefme.md.md)

---

## yt-rediscovery

**Artifact Purpose:** 

The lessons learned, issues, solutions guide for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-rediscovery.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-rediscovery/yt-rediscovery.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-rediscovery/yt-rediscovery.md.md)

---

## yt-ddreferences

**Artifact Purpose:** 

The Developer diagnosis handbook (WDS!) guide for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-ddreferences.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-ddreferences/yt-ddreferences.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-ddreferences/yt-ddreferences.md.md)

---

## **Project Management Artifacts:**

## yt-code-of-conduct

**Artifact Purpose:** 

The Code of Conduct for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-code-of-conduct.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-code-of-conduct/yt-code-of-conduct.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-code-of-conduct/yt-code-of-conduct.md.md)

---

## yt-contributing

**Artifact Purpose:** 

The Contribution Guidelines for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-contributing.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-contributing/yt-contributing.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-contributing/yt-contributing.md.md)

---

## yt-funding

**Artifact Purpose:** 

The Funding file for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-funding.yml.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-funding/yt-funding.yml.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-funding/yt-funding.yml.md)

---

## yt-governance

**Artifact Purpose:** 

The Governance Guidelines for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-governance.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-governance/yt-governance.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-governance/yt-governance.md.md)

---

## yt-license

**Artifact Purpose:** 

The License file for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-license.txt.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-license/yt-license.txt.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-license/yt-license.txt.md)

---

## yt-security

**Artifact Purpose:** 

The Security Policy for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-security.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-security/yt-security.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-security/yt-security.md.md)

---

## yt-support

**Artifact Purpose:** 

The Support file for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-support.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-support/yt-support.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-support/yt-support.md.md)

---

## **Misc Artifacts:**

## yt-gitignore-snippet

**Artifact Purpose:** 

The Support file for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-gitignore-snippet.txt.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-gitignore-snippet/yt-gitignore-snippet.txt.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-gitignore-snippet/yt-gitignore-snippet.txt.md)

---

## yt-llms-txt

**Artifact Purpose:** 

The new LLM support txt file for the YouTube Downloader Blazor project.

#### **Artifact Read Me:**

**`yt-llms-txt.txt.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-llms-txt/yt-llms-txt.txt.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-llms-txt/yt-llms-txt.txt.md)

---

## jsopx-claude-llms-txt

**Artifact Purpose:** 

The new LLM support txt file for the  JSopX.Claude - Enterprise MAUI Hybrid Application Suite project.

#### **Artifact Read Me:**

**`jsopx-claude-llms-txt.txt.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/jsopx-claude-llms-txt/jsopx-claude-llms-txt.txt.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/jsopx-claude-llms-txt/jsopx-claude-llms-txt.txt.md)

---

## yt-just-claude-template

**Artifact Purpose:** 

The test private Claude/Jason file for the YouTube Downloader Blazor project.

**`yt-just-claude-template.md.md`** 
[`https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-just-claude-template/yt-just-claude-template.md.md`](https://github.com/JasonSilvestri/YouTube-Downloader-Blazor/blob/master/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/yt-just-claude-template/yt-just-claude-template.md.md)

---

[`Home`](/README.md) » [`Artifacts`](./ARTIFACTS-BRIDGE.md) » **[`Check List`](./CHECKLIST.md)**

---

##### [JSopX.com](https://www.jsopx.com/) | [Jason's Official Website](https://www.jsilvestri.com/) | [X](https://www.x.com/JasonSilvestri) | [LinkedIn](http://www.linkedin.com/in/JasonSilvestri) | [GitHub](https://github.com/JasonSilvestri) | [Gmail](mailto:therealjasonsilvestri@gmail.com) | [Phone : 508-851-9445](phoneto:508-851-9445)

###### Developed with assistance from [Claude AI](https://claude.ai) by [Anthropic](https://www.anthropic.com)

###### Copyright © 2026 - All Rights Reserved by Jason Silvestri

[`⇧ Back to Top`]: #table-of-contents "Primary document table of contents"

[`COMPLETED`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#completed

[`TO DO`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#to-do

[`PENDING`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#pending

````

[`⇧ Back to Top`]


---

[`Home`](/README.md) » [`Artifacts`](./ARTIFACTS-BRIDGE.md) » **[`Check List`](./CHECKLIST.md)**

---

##### [JSopX.com](https://www.jsopx.com/) | [Jason's Official Website](https://www.jsilvestri.com/) | [X](https://www.x.com/JasonSilvestri) | [LinkedIn](http://www.linkedin.com/in/JasonSilvestri) | [GitHub](https://github.com/JasonSilvestri) | [Gmail](mailto:therealjasonsilvestri@gmail.com) | [Phone : 508-851-9445](phoneto:508-851-9445)

###### Developed with assistance from [Claude AI](https://claude.ai) by [Anthropic](https://www.anthropic.com)


###### Copyright © 2026 - All Rights Reserved by Jason Silvestri

[`⇧ Back to Top`]: #table-of-contents "Primary document table of contents"

[`COMPLETED`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#completed
[`TO DO`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#to-do
[`PENDING`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#pending

``````

---

[`Home`](/README.md) » [`Artifacts`](../ARTIFACTS-BRIDGE.md) » **[`Check List`](../CHECKLIST.md)**

---

##### [JSopX.com](https://www.jsopx.com/) | [Jason's Official Website](https://www.jsilvestri.com/) | [X](https://www.x.com/JasonSilvestri) | [LinkedIn](http://www.linkedin.com/in/JasonSilvestri) | [GitHub](https://github.com/JasonSilvestri) | [Gmail](mailto:therealjasonsilvestri@gmail.com) | [Phone : 508-851-9445](phoneto:508-851-9445)
###### Developed with assistance from [Claude AI](https://claude.ai) by [Anthropic](https://www.anthropic.com)
###### Copyright © 2026 - All Rights Reserved by Jason Silvestri


[`⇧ Back to Top`]: #table-of-contents "Primary document table of contents"

[`COMPLETED`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#completed
[`TO DO`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#to-do
[`PENDING`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#pending
