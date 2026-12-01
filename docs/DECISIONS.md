# AI Video Factory — Architecture and Technical Decision Log

**Project:** AI Video Factory  
**Document:** Decision Log  
**Version:** 0.1  
**Status:** Initial baseline

---

## 1. Purpose

This document records important technical and architectural decisions for AI Video Factory. It helps the project remain consistent, explains why choices were made, and prevents the same questions from being reconsidered without new evidence.

Record a decision here when it affects architecture, technology, security, recurring cost, data handling, or the production workflow.

## 2. Decision Status

| Status | Meaning |
|---|---|
| `PROPOSED` | A possible approach has been suggested but not approved |
| `ACCEPTED` | The approach has been chosen |
| `REJECTED` | The approach was considered and not selected |
| `SUPERSEDED` | A later decision replaced this one |
| `ON_HOLD` | The decision is postponed pending information or a dependency |

Do not mark a decision `ACCEPTED` merely because it appears in a plan. Confirm the choice with the project owner.

## 3. Decision Summary

| ID | Decision topic | Current position | Status |
|---|---|---|---|
| AVF-ADR-001 | Primary automation environment | Ubuntu on WSL2 is the chosen primary environment; leave the existing Windows n8n installation untouched | `ACCEPTED` |
| AVF-ADR-002 | Workflow orchestration | Use n8n to coordinate the production pipeline | `ACCEPTED` |
| AVF-ADR-003 | Video processing | Use FFmpeg for local video and audio rendering | `ACCEPTED` |
| AVF-ADR-004 | Custom helper logic | Use Node.js when workflow logic or file handling needs code outside n8n | `PROPOSED` |
| AVF-ADR-005 | Containerization | Do not add Docker until a concrete requirement justifies its resource and maintenance cost | `ACCEPTED` |
| AVF-ADR-006 | Initial publishing platform | Start with YouTube Shorts; consider other platforms after the initial workflow is reliable | `ACCEPTED` |
| AVF-ADR-007 | Publishing approval | Require human review before publishing during early development | `ACCEPTED` |
| AVF-ADR-008 | Active media storage | Keep active working media in the Ubuntu project workspace | `ACCEPTED` |
| AVF-ADR-009 | Content tracking tool | Use Google Sheets as the initial content tracker for the prototype | `ACCEPTED` |
| AVF-ADR-010 | AI and media providers | Research, language model, image, and text-to-speech providers are not selected | `ON_HOLD` |
| AVF-ADR-011 | n8n-to-FFmpeg integration | Verify Execute Command availability and security constraints; otherwise evaluate a restricted local Node.js service | `ON_HOLD` |
| AVF-ADR-012 | Git remote hosting | Use local Git as the baseline; choose a private remote host later if desired | `ON_HOLD` |
| AVF-ADR-013 | Media retention | Define cleanup rules that remove temporary assets while preserving important records and any required final-video backup | `PROPOSED` |

## 4. Recorded Decisions

### AVF-ADR-001 — Primary automation environment

- **Status:** `ACCEPTED`
- **Decision:** Use Ubuntu on WSL2 as the primary environment for AI Video Factory development and local automation.
- **Context:** The project has an existing n8n installation on Windows. The Ubuntu environment was prepared separately.
- **Reason:** Keep the project environment organized and avoid changing the existing Windows installation unnecessarily.
- **Consequences:** Access the Ubuntu-hosted n8n instance through the Windows browser at `http://localhost:5678` when the service is running. Keep project files in the Ubuntu filesystem for active processing.
- **Revisit when:** WSL2 limitations materially affect reliability, performance, or deployment.

### AVF-ADR-002 — Workflow orchestration

- **Status:** `ACCEPTED`
- **Decision:** Use n8n to coordinate workflow stages, triggers, integrations, and status updates.
- **Reason:** It provides a visual workflow environment suitable for learning and connecting the production stages.
- **Consequences:** Keep media-heavy processing in dedicated tools rather than treating n8n as a video editor.
- **Revisit when:** Workflow complexity or operational requirements exceed what the current setup can reliably support.

### AVF-ADR-003 — Video processing

- **Status:** `ACCEPTED`
- **Decision:** Use FFmpeg for assembling and encoding video and audio.
- **Evidence:** FFmpeg was installed in Ubuntu and a basic 1080 × 1920, 30 FPS, 3-second H.264 MP4 test render completed successfully.
- **Reason:** FFmpeg is suitable for scripted local media processing and can be invoked by automation.
- **Consequences:** Rendering commands and templates should be version-controlled and tested with small sample assets before full production.
- **Revisit when:** A specific rendering requirement cannot be met reliably with the current FFmpeg approach.

### AVF-ADR-004 — Custom helper logic

- **Status:** `PROPOSED`
- **Decision under consideration:** Use Node.js for custom file operations, validation, or a local helper service when n8n nodes are insufficient.
- **Reason:** Keep complex or reusable logic outside large visual workflows.
- **Open question:** Which operations actually need a Node.js helper? Avoid building a service before a real requirement exists.

### AVF-ADR-005 — Containerization

- **Status:** `ACCEPTED`
- **Decision:** Do not install Docker as a project prerequisite yet.
- **Reason:** The current computer has modest CPU resources, and the existing WSL2 setup can run the initial tools without adding container administration.
- **Consequences:** Reconsider Docker only when isolation, repeatable deployment, or a required integration makes it worthwhile.

### AVF-ADR-006 — Initial publishing platform

- **Status:** `ACCEPTED`
- **Decision:** Build and validate the first end-to-end publishing workflow for YouTube Shorts.
- **Reason:** Starting with one platform reduces integration and testing complexity.
- **Consequences:** Design content records so additional platforms can be added later without duplicating the entire production pipeline.

### AVF-ADR-007 — Human approval before publishing

- **Status:** `ACCEPTED`
- **Decision:** Require explicit human approval before a video is published during early development.
- **Reason:** Research accuracy, media quality, captions, and platform settings need review while the pipeline is being validated.
- **Consequences:** The workflow must distinguish a successful render from an approved video. A rendered video must not automatically be treated as publishable.

### AVF-ADR-008 — Active media storage

- **Status:** `ACCEPTED`
- **Decision:** Store active production files in the Ubuntu project workspace.
- **Reason:** Local processing avoids unnecessary uploads and recurring cloud-storage costs.
- **Consequences:** Keep large media files out of Git. Back up important source code and documentation separately.

### AVF-ADR-009 — Initial content tracking tool

- **Status:** `ACCEPTED`
- **Date:** 2026-12-02
- **Context:** The project needs a simple, accessible tracker for submitted educational video ideas and their production status.
- **Options considered:**
  1. Google Sheets
  2. n8n Data Tables
  3. Local CSV file
- **Decision:** Use Google Sheets as the initial content tracker for the prototype.
- **Reason:** Google Sheets provides a convenient interface for viewing, editing, and organizing content records while allowing n8n to automate record creation and updates.
- **Consequences:** The initial n8n intake workflow will integrate with Google Sheets. Google authentication and duplicate-handling behavior must be configured and tested. Reconsider the storage approach if reliability, scale, or maintenance requirements justify migration.
- **Revisit when:** The tracker becomes difficult to maintain, automation reliability is insufficient, or the project's data requirements outgrow the spreadsheet approach.

## 5. Open Decisions to Resolve

| ID | Question | Information needed before deciding |
|---|---|---|
| AVF-ADR-010 | Which AI providers should be used? | Compare output quality, factual reliability, licensing, API cost, and rate limits |
| AVF-ADR-011 | How should n8n invoke FFmpeg? | Inspect installed n8n version and available nodes; verify security restrictions; test a controlled approach |
| AVF-ADR-012 | Where should the Git remote live? | Decide whether private off-device backup is wanted and compare provider options |
| AVF-ADR-013 | What should be retained after publication? | Define which records, scripts, source references, final videos, and temporary assets must be kept |

## 6. Decision Record Template

Copy this template for each new decision.

### AVF-ADR-XXX — [Decision title]

- **Status:** `PROPOSED`
- **Date:**
- **Context:** What problem or choice requires a decision?
- **Options considered:**
  1.
  2.
- **Decision:** What was selected?
- **Reason:** Why is this the best choice for the current project?
- **Consequences:** What changes, trade-offs, costs, or risks follow?
- **Evidence / tests:** What supports this decision?
- **Revisit when:** What new condition would justify reviewing it?

## 7. Change History

| Date | Version | Change |
|---|---|---|
| 2026-12-01 | 0.1 | Created initial decision log and recorded current project choices and unresolved decisions |

---

**Maintenance rule:** Update this log when a significant technical choice is made, changed, or rejected. Keep it consistent with `IMPLEMENTATION_PLAN.md`, `ARCHITECTURE.md`, and `FEATURES.md`. Never present a proposed option as an accepted decision.
