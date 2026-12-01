# AI Video Factory — Feature Inventory

**Project:** AI Video Factory  
**Document:** Feature Inventory  
**Version:** 0.1  
**Status:** Initial baseline  
**Purpose:** Track planned and implemented capabilities so the project does not build duplicate features or mistake proposals for completed work.

---

## 1. How to Use This Document

This file is the working register of project features. Before implementing a feature:

1. Search this inventory for an existing feature that already covers the same purpose.
2. Inspect the related source code, n8n workflows, scripts, and documentation.
3. If the capability already exists, improve or extend it instead of creating a duplicate.
4. Update the feature's status and implementation location only after checking the actual project.
5. Record significant architectural or technology choices in the decision log.

**Important:** A feature marked `PLANNED` is not implemented. A feature should be marked `IMPLEMENTED` only when the code or workflow exists. Mark it `TESTED` only after its acceptance criteria have been exercised successfully.

## 2. Status Definitions

| Status | Meaning |
|---|---|
| `PLANNED` | Agreed as part of the intended system, but implementation has not started |
| `IN_PROGRESS` | Work has started; the feature is not complete |
| `IMPLEMENTED` | The code or workflow exists, but testing may still be incomplete |
| `TESTED` | The acceptance criteria have been tested successfully |
| `BLOCKED` | Work cannot proceed because a dependency or decision is unresolved |
| `DEPRECATED` | The feature is no longer part of the intended system |

## 3. Feature Register

The statuses below describe the initial project plan, not a fresh inspection of the current repository. Verify the actual files and workflows before changing any status to `IMPLEMENTED` or `TESTED`.

| ID | Feature | Purpose | Initial status | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| AVF-F001 | Content intake | Accept a topic or video idea and create a content record | `PLANNED` | n8n; content tracker | A new idea receives a unique content ID and is recorded once |
| AVF-F002 | Content ID and status tracking | Track each video's identity and production stage | `PLANNED` | Content tracker | Each record has a unique ID and a valid status; status changes are traceable |
| AVF-F003 | Research and source capture | Gather factual information and retain source references | `PLANNED` | Research sources; selected AI/research tools | Research output includes usable source links and separates supported facts from uncertain claims |
| AVF-F004 | Script generation | Turn reviewed research into a short educational script | `PLANNED` | AVF-F003; selected language model | Script meets the target format and can be traced to research notes |
| AVF-F005 | Storyboard generation | Divide the approved script into scenes and visual prompts | `PLANNED` | AVF-F004 | Every scene maps to a section of the script and has a visual description |
| AVF-F006 | Image asset generation | Create or obtain visuals for storyboard scenes | `PLANNED` | AVF-F005; selected image provider | Required scene assets are saved and associated with the correct content ID |
| AVF-F007 | Narration generation | Convert approved script text into voice audio | `PLANNED` | AVF-F004; selected text-to-speech provider | A playable narration file is produced and associated with the content ID |
| AVF-F008 | Subtitle generation and timing | Create captions synchronized to narration | `PLANNED` | AVF-F004; AVF-F007; subtitle method | Subtitle file is generated and timing is checked against the narration |
| AVF-F009 | Video rendering | Combine visuals, narration, subtitles, and render settings | `PLANNED` | AVF-F006; AVF-F007; AVF-F008; FFmpeg | A playable vertical MP4 is rendered using the project's configured output profile |
| AVF-F010 | Automated quality checks | Detect common technical problems before review | `PLANNED` | AVF-F009 | Checks report video dimensions, duration, audio presence, file readability, and subtitle presence |
| AVF-F011 | Human review and approval | Require a person to approve or return a video for correction | `PLANNED` | AVF-F010; selected approval interface | Publishing is prevented until an explicit approval is recorded |
| AVF-F012 | YouTube publishing | Upload an approved video to YouTube | `PLANNED` | AVF-F011; YouTube integration and credentials | Upload result, video ID, URL, and publishing state are recorded |
| AVF-F013 | Analytics capture | Store available performance information for published videos | `PLANNED` | AVF-F012; analytics access | Metrics are associated with the correct content ID and video ID |
| AVF-F014 | Failure logging and retry handling | Make workflow failures visible and recoverable | `PLANNED` | n8n; logging approach; stage tracking | Failures record the affected content ID, stage, and error; retry does not silently duplicate publishing |
| AVF-F015 | Temporary asset cleanup | Remove eligible temporary files after successful production or publishing | `PLANNED` | File manifest; retention policy; successful completion checks | Cleanup only removes approved temporary paths and preserves required records and retained outputs |
| AVF-F016 | Workflow and configuration documentation | Document workflow purpose, inputs, outputs, dependencies, and settings | `PLANNED` | Git; documentation | Each production workflow has a corresponding maintained document |

## 4. Shared Content Lifecycle

Use these lifecycle labels consistently in the tracker and workflows:

`IDEA` → `RESEARCHED` → `SCRIPTED` → `STORYBOARDED` → `PRODUCED` → `QC_PASSED` → `APPROVED` → `PUBLISHED` → `ANALYZED`

A workflow may also use an explicit failure or correction state, such as `FAILED` or `NEEDS_REVISION`, once the state model is implemented and documented. Do not silently skip approval or quality-control stages.

## 5. Feature Change Log

| Date | Feature ID | Change | Reason |
|---|---|---|---|
| 2026-12-01 | AVF-F001–AVF-F016 | Created initial feature inventory | Establish a single register for planned capabilities and duplicate-work prevention |

Update this table when features are added, removed, split, merged, or materially redefined.

## 6. Rules for Adding or Changing Features

Before adding a new feature, answer:

- Does an existing feature already provide this capability?
- Is this a new capability, or merely an implementation detail of an existing feature?
- Which existing features depend on it?
- What files, scripts, services, or n8n workflows will own it?
- How will it be tested?
- Does it require a new external service, credential, or recurring cost?

If two features overlap, prefer merging or clarifying their boundaries rather than maintaining two competing implementations.

## 7. Implementation Record Template

Copy this section when a feature needs a more detailed implementation record.

### [Feature ID] — [Feature name]

- **Purpose:**
- **Status:**
- **Owner / responsible workflow:**
- **Implementation location:**
- **Dependencies:**
- **Inputs:**
- **Outputs:**
- **Failure handling:**
- **Security or cost considerations:**
- **Acceptance criteria:**
- **Test evidence:**
- **Related documentation:**
- **Last verified:**

---

**Maintenance rule:** Keep this inventory consistent with `README.md`, `IMPLEMENTATION_PLAN.md`, and `ARCHITECTURE.md`. When the actual implementation changes, update the relevant feature record in the same work session.
