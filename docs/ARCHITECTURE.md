# AI Video Factory — System Architecture

**Project:** AI Video Factory  
**Formal description:** Automated AI-Powered Video Content Creation System  
**Document:** System Architecture  
**Version:** 0.2  
**Status:** Proposed architecture; implementation details must be verified as the project develops.

---

## 1. Purpose

This document explains the main components of AI Video Factory and how information and media move through the production process. It is intended to be the technical reference for understanding the system before implementing or changing workflows.

The system is designed to automate the creation of educational short-form videos while keeping human review and approval in the process.

## 2. System Architecture Diagram

The diagram gives a high-level view of the system: inputs enter the production workflow, n8n coordinates the stages, supporting tools process content and media, and approved videos move to publishing and analytics.

![AI Video Factory system architecture and data flow](architecture-diagram.png)

### Main areas

- **Users and triggers:** A content operator supplies a topic or idea. A scheduled n8n trigger may start a workflow.
- **Production system:** n8n coordinates the workflow. Research, script generation, visual generation, narration, subtitles, and rendering are separate stages.
- **Supporting components:** Node.js can provide custom logic and file handling; FFmpeg processes media; local storage holds working assets; and a content tracker records status and metadata.
- **Output and distribution:** A person reviews the rendered video before it is uploaded to YouTube Shorts. Analytics can collect performance information after publishing.

## 3. End-to-End Data Flow

The data flow describes the sequence followed by one video from its initial idea to performance tracking.

| Step | Stage | Input | Main action | Output / artifact |
|---:|---|---|---|---|
| 1 | Intake | Topic or content idea | Create a content record and unique content ID | Content record |
| 2 | Research | Topic and research instructions | Gather relevant facts and source references | Research notes and source links |
| 3 | Script | Research notes | Draft and review a short-form script | Script file |
| 4 | Storyboard | Approved script | Divide the script into scenes and visual prompts | Storyboard |
| 5 | Visual assets | Scene prompts | Generate or obtain suitable images | Image files |
| 6 | Narration | Approved script | Generate voice narration using text-to-speech | Audio file |
| 7 | Subtitles | Script and narration | Create captions and synchronize their timing | Subtitle file |
| 8 | Rendering | Images, audio, subtitles, and render settings | Use FFmpeg to assemble the video | MP4 video |
| 9 | Quality control | Rendered video | Check format, duration, audio, captions, and visual output | QC result |
| 10 | Human approval | QC-passed video | Review and approve or return for correction | Approval status |
| 11 | Publishing | Approved video and publishing metadata | Upload to YouTube; initially use unlisted publishing during testing | Video ID and URL |
| 12 | Analytics | Published video reference | Record available performance metrics | Analytics record |

### How data moves between stages

1. Each stage receives the previous stage's output plus the settings it needs.
2. The workflow should store files in the project workspace and pass file paths and metadata between automation steps, rather than moving large video files through every n8n node.
3. The content tracker should record the content ID, current status, important file paths, source references, approval state, and publishing URL or video ID.
4. If a stage fails, the workflow should record the error and preserve enough state to retry or investigate without silently starting the entire production again.
5. Publishing should not happen until quality checks pass and a human has approved the video.

## 4. Component Responsibilities

| Component | Responsibility |
|---|---|
| n8n | Orchestrates workflow steps, triggers, integrations, and status transitions |
| Node.js | Provides custom logic, file operations, and helper services where needed |
| FFmpeg | Combines images, narration, subtitles, and other media into the final video |
| AI services | Support research, script generation, and image generation through providers selected later |
| Text-to-speech service | Converts approved script text into narration audio |
| Local project storage | Holds research files, images, audio, subtitles, temporary files, and rendered output |
| Content tracker | Stores content IDs, statuses, metadata, source links, and publishing information |
| YouTube integration | Uploads approved videos and may provide performance data |

The exact AI providers, tracking tool, and n8n-to-FFmpeg integration method are still decisions to be confirmed. Do not treat a proposed component as implemented until it has been installed, configured, and tested.

## 5. Technology and Runtime Environment

| Technology | Intended role | Current project status |
|---|---|---|
| Ubuntu on WSL2 | Primary local development and automation environment | Installed |
| Node.js and npm | Runtime for custom scripts and services | Installed |
| n8n | Workflow automation and orchestration | Installed in Ubuntu; workflow implementation is pending |
| FFmpeg | Local media processing and rendering | Installed and basic test render completed |
| Git | Version control for source code and documentation | Planned / verify repository state |
| YouTube API or supported upload integration | Video publishing | Not configured |

## 6. Video Output Profile

The initial target format is:

- Orientation: vertical, 9:16
- Resolution: 1080 × 1920
- Frame rate: 30 FPS
- Container: MP4
- Video codec: H.264
- Audio: AAC where supported by the chosen render settings
- Typical target duration: approximately 40–60 seconds

These are initial project targets, not universal platform requirements. The final settings should be validated against the publishing platform and the actual content format.

## 7. Workflow and Reliability Principles

- **Human approval:** Keep a person in the publishing approval loop during early development.
- **Traceability:** Give every video a unique content ID and record its stage, files, sources, and publishing reference.
- **Recoverability:** Record errors and make stages retryable where practical.
- **Local-first processing:** Keep active media processing in the Ubuntu project workspace to reduce unnecessary transfers and recurring storage costs.
- **Modular design:** Keep research, scripting, media generation, rendering, review, and publishing as distinct stages.
- **Security:** Keep API keys, passwords, OAuth tokens, and other secrets out of Git and workflow exports.
- **Evidence-based status:** Label features as planned, in progress, implemented, and tested accurately.

## 8. File and Data Handling

Use the project workspace for active production assets. n8n should generally pass file paths and structured metadata to local processing tools. Avoid sending large media binaries through multiple workflow nodes unless a specific integration requires it.

After successful publication, temporary files and intermediate media may be deleted according to a documented cleanup policy. Preserve useful project records such as scripts, research references, content metadata, approval history, and the published video URL or ID. Keep a final MP4 backup only if the chosen storage policy requires it.

## 9. Open Architecture Decisions

The following items remain to be selected or verified:

- Research sources and fact-checking approach
- AI model and provider for script generation
- Image generation provider and licensing approach
- Text-to-speech provider
- Subtitle generation and synchronization method
- n8n integration method for local FFmpeg execution
- Content tracking solution
- Human approval interface
- YouTube upload integration and API configuration
- Media retention and cleanup policy

## 10. Implementation Status

The local foundation has been started: Ubuntu WSL2, Node.js, n8n, and FFmpeg have been installed, and a basic FFmpeg test video was rendered successfully. The complete automated production workflow, external AI providers, approval process, and publishing integration are not yet confirmed as implemented.

Update this section whenever the verified project state changes.

---

**Document maintenance:** Update this file when the architecture, component responsibilities, data flow, or technology decisions change. Record significant decisions in the project's decision log and keep this document consistent with the implementation plan and feature inventory.
