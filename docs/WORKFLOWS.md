# AI Video Factory — Workflow Registry

**Document Version:** 0.1  
**Status:** Initial Draft  
**Last Updated:** 2026-12-03

## 1. Purpose

This document is the central registry of automation workflows used by AI Video Factory.

It records each workflow's identity, responsibility, dependencies, inputs, outputs, and implementation status. Its purpose is to prevent duplicate functionality, maintain consistent naming, and make the automation system easier to understand, test, and maintain.

## 2. Workflow Design Principles

1. Each workflow must have a clearly defined responsibility.
2. Use descriptive workflow and node names. Avoid abbreviations.
3. Reuse existing functionality before creating new workflows.
4. Define and document workflow inputs and outputs.
5. Preserve content IDs across production stages.
6. Record errors and support safe retries.
7. Keep credentials and API keys out of workflow exports and Git.
8. Update this registry whenever a workflow is created, changed, or retired.

## 3. Workflow Status Definitions

| Status | Meaning |
|---|---|
| PLANNED | Designed but not created |
| IN_PROGRESS | Currently being developed |
| IMPLEMENTED | Workflow exists but acceptance testing is incomplete |
| TESTED | Acceptance criteria have been successfully tested |
| BLOCKED | Work cannot proceed because of an unresolved dependency |
| DEPRECATED | No longer recommended for use |

## 4. Workflow Registry

| Workflow ID | Workflow Name | Responsibility | Status |
|---|---|---|---|
| AVF-001 | AI Video Factory - Content Intake | Collect, validate, and register content ideas in Google Sheets | IMPLEMENTED |
| AVF-002 | AI Video Factory - Research and Script Generation | Research topics using Tavily, analyze evidence and generate scripts using Gemini | PLANNED |
| AVF-003 | AI Video Factory - Storyboard and Visual Generation | Convert approved scripts into scene plans and visual assets | PLANNED |
| AVF-004 | AI Video Factory - Narration and Subtitles | Generate narration and synchronized subtitles | PLANNED |
| AVF-005 | AI Video Factory - Video Rendering | Assemble media assets into videos using FFmpeg | PLANNED |
| AVF-006 | AI Video Factory - Quality Control and Approval | Validate completed videos and manage human publishing approval | PLANNED |
| AVF-007 | AI Video Factory - YouTube Publishing | Upload approved videos to YouTube | PLANNED |
| AVF-008 | AI Video Factory - Analytics | Collect and report video performance data | PLANNED |

**Status note:** AVF-001 has been created and its basic intake and duplicate-detection behavior has been demonstrated. Full production reliability testing remains outstanding.

## 5. Workflow Specifications

### AVF-001 — Content Intake

- **Purpose:** Register new educational video ideas.
- **Trigger:** Manual trigger during initial testing.
- **Inputs:** Topic and content details.
- **Dependencies:** n8n, Google Sheets.
- **Outputs:** Content record with a unique content ID.
- **Status:** IMPLEMENTED.
- **Testing note:** Basic duplicate detection demonstrated; concurrency and recovery testing remain outstanding.

### AVF-002 — Research and Script Generation

- **Purpose:** Research educational topics and produce evidence-based short-form scripts.
- **Trigger:** To be defined during implementation.
- **Inputs:** Content ID, topic, and content requirements.
- **Dependencies:** n8n, Tavily, Gemini API, Google Sheets.
- **Outputs:** Research notes, source URLs, validated script, updated content status.
- **Status:** PLANNED.
- **Quality rule:** Unsupported or conflicting factual claims must be flagged rather than automatically approved.

### AVF-003 — Storyboard and Visual Generation

- **Purpose:** Turn scripts into scene plans and visual assets.
- **Status:** PLANNED.
- **Dependencies:** Script output and selected image-generation provider.

### AVF-004 — Narration and Subtitles

- **Purpose:** Produce narration and synchronized subtitles.
- **Status:** PLANNED.
- **Dependencies:** Script, text-to-speech provider, subtitle generation tools.

### AVF-005 — Video Rendering

- **Purpose:** Assemble images, narration, subtitles, and transitions into the final video.
- **Status:** PLANNED.
- **Dependencies:** FFmpeg, project media files, scene metadata.

### AVF-006 — Quality Control and Approval

- **Purpose:** Validate video output and obtain human approval before publishing.
- **Status:** PLANNED.
- **Dependencies:** Rendered video, validation checks, approval mechanism.

### AVF-007 — YouTube Publishing

- **Purpose:** Publish approved videos to YouTube.
- **Status:** PLANNED.
- **Dependencies:** YouTube API, approved video, metadata, publishing approval.

### AVF-008 — Analytics

- **Purpose:** Collect and report video performance.
- **Status:** PLANNED.
- **Dependencies:** YouTube Analytics API and content records.

## 6. Change History

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-03 | Created initial workflow registry |

## 7. Maintenance Rules

Before creating a new workflow:

1. Search this registry for existing functionality.
2. Inspect the relevant n8n workflows and project documentation.
3. Define the new workflow's responsibility and dependencies.
4. Assign a unique workflow ID.
5. Update this document after implementation and testing.

The registry must reflect verified project state. Never mark a planned workflow as implemented or tested without evidence.
