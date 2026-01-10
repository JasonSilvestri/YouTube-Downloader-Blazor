# JSopX.Claude - Tech Stack (v2)

> **Visual Studio 2026 / .NET 10+**

**Version:** 2.0 (Baseline)  
**Tech Stack:** .NET 10+ / Visual Studio 2026 / MAUI Hybrid  
**Status:** Complete Foundation - Ready for VS2026/.NET 10 Migration  
**Created:** January 2026

**Workflow State:** [`IN PROGRESS`]

---

[`Home`](/README.md)  » [`JSopX.Claude`](../README.md) 

---

## Prerequisites

### **`JSopX.Claude` (v2)** 
#### **Current Tech-Stack (VS2026/.NET 10+)**:

- **Windows** (v 11+)
- **Visual Studio 2026** (v 18.1)
- **.NET Framework** (v 10)
- **ASP.NET Core** (v 10)
- **.NET Core MAUI Hybrid** (v 10)
- **Node** (v 20.14.0)
- **npm** (v 10.8.1)
- **Bootstrap** (v 5.3.8)
- **Angular CLI** (v 18.0.3)
- **React** (v 18.2.0)
- **Vue** (v 3.4.21)
- **Vite** (v 5.2.8)
- **Python** (v 3.12.3x+)
- **Bash** (v 5.x+)
- **Powershell** (v 7.x+)

## Key Differences from `JSopX.Claude (v1)`

### Visual Studio 2026

- ✅ Uses `.slnx` format instead of `.sln`
- ❌ Cannot reference .NET 8 projects from .NET 10 projects
- ⚠️ Can open VS2022 projects but shows outdated warnings
- 🔄 Various property and class/project updates
- ✅ .NET MAUI (v10+) includes "Enlist Aspire Orchestration" option

### .NET 10+

- Breaking changes from .NET 9
- New minimal API improvements
- Enhanced MAUI performance
- Updated package versions required

## Installation

```bash
# Install Visual Studio 2026
winget install --id=Microsoft.VisualStudio.2026.Community -e

# Verify .NET 10 SDK
dotnet --version
# Should show 10.0.x

# Install MAUI workload
dotnet workload install maui
```

## Recommended Extensions

- MCP Server for MarkItDown
- GitHub Copilot
- ReSharper (optional)
- Productivity Power Tools

## See Also

- [Tech Stack v1](TECH_STACK_V1.md) - Legacy stack
- [Migration Guide](MIGRATION_GUIDE.md) - Upgrading from v1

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


