# JSopX.Claude - Tech Stack (v1)

> **Visual Studio 2022 / .NET 8-**

**Version:** 1.0 (Baseline)  
**Tech Stack:** .NET 8- / Visual Studio 2026 / MAUI Hybrid  
**Status:** Complete Foundation - Ready for VS2026/.NET 10 Migration  
**Created:** January 2026

**Workflow State:** [`IN PROGRESS`]

---

[`Home`](/README.md)  » [`JSopX.Claude`](../README.md) 

---
# Tech Stack v1 (Legacy)

> **Visual Studio 2022 / .NET 9**  
> Used for backward compatibility and legacy projects

## Prerequisites

### JSopX.Claude (v1) Tech-Stack (VS2022/.NET 8- )

> Claude ( _the AI_ ) only supports .NET Framework 8- or less for now, but it certainly isn't Claude's fault. Plus, Claude & Jason are working through it.

- **Windows** (v 10+)
- **Visual Studio 2022** (v 17.14.21)
- **.NET Framework** (v 9.2.1)
- **ASP.NET Core** (v 9.2.1)
- **.NET Core Blazor** (v 9.2.1)
- **.NET Core MAUI Hybrid** (v 9.2.1)
- **Node** (v 20.14.0)
- **npm** (v 10.8.1)
- **Bootstrap** (v 5.3)
- **Angular CLI** (v 18.0.3)
- **React** (v 18.2.0)
- **Vue** (v 3.4.21)
- **Vite** (v 5.2.8)
- **Python** (v 3.12.3x+)
- **Bash** (v 5.x+)
- **Powershell** (v 7.x+)

## Key Differences from JSopX.Claude (v1)

### Visual Studio 2022

- ✅ Uses `.sln` format
- ❌ Cannot reference .NET 10+ projects
- ❌ Cannot open VS2026 projects
- ⚠️ Various property and class/project differences from 2026
- ❌ .NET MAUI (v9-) do not have "Enlist Aspire Orchestration" option

### Installation for Backward Compatibility

```bash
# Install Visual Studio 2022 Community
winget install --id=Microsoft.VisualStudio.2022.Community -e

# Install .NET 9, 8, and 7 SDKs (~50 GB)
# Download from: https://dotnet.microsoft.com/download/dotnet
```

## When to Use JSopX.Claude (v1)

- Working with existing .NET 8/9 projects
- AI-assisted development with Claude
- Maintaining legacy applications
- Team members without VS2026

## Upgrade Path

See [Migration Guide](MIGRATION_GUIDE.md) for upgrading `JSopX.Claude (v1)` projects to `JSopX.Claude (v2)`.

---

[`Home`](/README.md)  » [`JSopX.Claude`](../README.md)

---

##### [JSopX.com](https://www.jsopx.com/) | [Jason's Official Website](https://www.jsilvestri.com/) | [X](https://www.x.com/JasonSilvestri) | [LinkedIn](http://www.linkedin.com/in/JasonSilvestri) | [GitHub](https://github.com/JasonSilvestri) | [Gmail](mailto:therealjasonsilvestri@gmail.com) | [Phone : 508-851-9445](phoneto:508-851-9445)

###### Developed with assistance from [Claude AI](https://claude.ai) by [Anthropic](https://www.anthropic.com)


###### Copyright © 2026 - All Rights Reserved by Jason Silvestri

[`⇧ Back to Top`]: #table-of-contents "Primary document table of contents"

<!-- Short Form LocalWorkflow States Links of all JSopX™ Workflow States -->
[`CREATED`]: ../docs/global/Common/WORKFLOWSTATES.md#created
[`QUEUED`]: ../docs/global/Common/WORKFLOWSTATES.md#queued
[`IN PROGRESS`]: ../docs/global/Common/WORKFLOWSTATES.md#in-progress
[`WAITING`]: ../docs/global/Common/WORKFLOWSTATES.md#waiting
[`PASSED`]: ../docs/global/Common/WORKFLOWSTATES.md#passed
[`FAILED`]: ../docs/global/Common/WORKFLOWSTATES.md#failed
[`REJECTED`]: ../docs/global/Common/WORKFLOWSTATES.md#rejected
[`CANCELLED`]: ../docs/global/Common/WORKFLOWSTATES.md#cancelled
[`SKIPPED`]: ../docs/global/Common/WORKFLOWSTATES.md#skipped
[`TIMEOUT`]: ../docs/global/Common/WORKFLOWSTATES.md#timeout
[`NETWORK ERROR`]: ../docs/global/Common/WORKFLOWSTATES.md#network-error
[`VALIDATION ERROR`]: ../docs/global/Common/WORKFLOWSTATES.md#validation-error
[`RETRYING`]: ../docs/global/Common/WORKFLOWSTATES.md#retrying
[`BLOCKED`]: ../docs/global/Common/WORKFLOWSTATES.md#blocked
[`COMPLETED`]: ../docs/global/Common/WORKFLOWSTATES.md#completed
[`TO DO`]: ../docs/global/Common/WORKFLOWSTATES.md#to-do
[`STARTED`]: ../docs/global/Common/WORKFLOWSTATES.md#started
[`PENDING`]: ../docs/global/Common/WORKFLOWSTATES.md#pending
[`EXPIRED`]: ../docs/global/Common/WORKFLOWSTATES.md#expired
[`APPROVED`]: ../docs/global/Common/WORKFLOWSTATES.md#approved
[`SENT`]: ../docs/global/Common/WORKFLOWSTATES.md#sent
[`RECEIVED`]: ../docs/global/Common/WORKFLOWSTATES.md#received
[`UNDER REVIEW`]: ../docs/global/Common/WORKFLOWSTATES.md#under-review
[`SOFT DELETE`]: ../docs/global/Common/WORKFLOWSTATES.md#soft-delete
[`HARD DELETE`]: ../docs/global/Common/WORKFLOWSTATES.md#hard-delete
[`UNKNOWN`]: ../docs/global/Common/WORKFLOWSTATES.md#unknown
[`NULL OR EMPTY`]: ../docs/global/Common/WORKFLOWSTATES.md#null-or-empty
[`ACTIVE`]: ../docs/global/Common/WORKFLOWSTATES.md#active