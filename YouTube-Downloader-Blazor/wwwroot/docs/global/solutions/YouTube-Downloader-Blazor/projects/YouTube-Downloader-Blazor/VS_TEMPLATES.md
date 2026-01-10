# JSopX.Claude - Visual Studio Template Use (v1)

**Version:** 1.0 (Baseline)  
**Tech Stack:** .NET 8 / Visual Studio 2022 / Blazor Server  
**Status:** Complete Foundation - Ready for VS2026/.NET 10 Migration  
**Created:** January 2026

**Workflow State:** [`COMPLETED`]

---

[`Home`](/README.md)  » [`JSopX.Claude`](../README.md) » **[`Artifacts`](./README.md)**

---


# JSopX™ Organization

> **Enterprise-grade applications built with modern .NET stack**

## About

JSopX™ is a collection of production-ready applications and libraries built with clean architecture principles, comprehensive logging, and security best practices.

## Active Solutions

- **[JSopX.Claude](../solutions/JSopX.Claude/README.md)** - Cross-platform MAUI Hybrid application with secure authentication
- **JSopX.MessageBoard** - *(Coming Soon)* Message board application
- **JSopX.Docs** - Organization-wide documentation system

## Technology Standards

- **[Tech Stack v2 (Current)](TECH_STACK_V2.md)** - VS2026 / .NET 10
- **[Tech Stack v1 (Legacy)](TECH_STACK_V1.md)** - VS2022 / .NET 9
- **[Migration Guide](MIGRATION_GUIDE.md)** - v1 → v2 upgrade path

## Architecture Principles

See [ARCHITECTURE.md](ARCHITECTURE.md) for:

- Clean architecture patterns
- Repository pattern implementation
- Separation of concerns
- Dependency injection practices

## Security

All JSopX™ projects follow our [Security Policy](SECURITY_POLICY.md).

## Contributing

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) and [Governance](GOVERNANCE.md) guidelines.

## Project Structure

Each JSopX™ solution follows this structure:

```

JSopX.SolutionName/              # Top-level solution
├── JSopX.SolutionName.sln      # Solution file
└── src/
    ├── JSopX.SolutionName.ProjectA/
    │   ├── JSopX.SolutionName.ProjectA.slnx
    │   └── JSopX.SolutionName.ProjectA/
    │       └── JSopX.SolutionName.ProjectA.csproj
    └── JSopX.SolutionName.ProjectB/
        └── ...

See [VS_TEMPLATES.md](VS_TEMPLATES.md) for Visual Studio project templates.

```

---

*This document serves as the complete reference for JSopX.Claude v1. All implementation details are contained in the referenced artifacts. For questions or issues discovered during VS2026/.NET 10 migration, document them and we'll update this guide for v2.*

---

[`Home`](/README.md)  » [`JSopX.Claude`](../README.md) » **[`Artifacts`](./README.md)**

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
