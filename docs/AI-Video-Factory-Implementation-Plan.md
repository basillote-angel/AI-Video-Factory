# AI Video Factory

## Automated AI-Powered Video Content Creation System

**Document:** Master Implementation Plan\
**Version:** 0.1\
**Status:** Initial blueprint --- Phase 0 (Project Foundation)\
**Last updated:** 2026-12-01

------------------------------------------------------------------------

## 1. Project Overview

### 1.1 Project identity

-   **Project name:** AI Video Factory
-   **Formal description:** Automated AI-Powered Video Content Creation
    System
-   **Repository name:** `ai-video-factory`
-   **Initial platform:** YouTube Shorts
-   **Initial content niche:** Educational facts and interesting
    knowledge
-   **Initial format:** Faceless short-form videos using AI-generated
    images, narration, and subtitles

### 1.2 Vision

Build a reliable, maintainable, and affordable system that automates the
repeatable parts of producing original educational short-form
videos---from topic selection and research through scripting, visual
production, narration, subtitles, rendering, quality checks, approval,
and publishing.

The system should reduce repetitive manual work without sacrificing
factual accuracy, originality, viewer value, or quality.

### 1.3 Long-term direction

Start with YouTube Shorts. Once the workflow is stable, adapt the same
original content and production assets for TikTok, Facebook Reels, and
Instagram Reels. Keep the system platform-independent wherever practical
so that adding another platform does not require rebuilding the entire
production pipeline.

------------------------------------------------------------------------

## 2. Goals and Non-Goals

### 2.1 Initial goals

1.  Build a repeatable end-to-end workflow for educational short videos.
2.  Automate research assistance, script drafting, storyboarding, asset
    preparation, narration, subtitles, and rendering.
3.  Keep a human approval step before public publishing.
4.  Track every content item and its production status.
5.  Store active working files locally to control cost and avoid
    unnecessary cloud storage.
6.  Keep the implementation documented and version-controlled with Git.
7.  Make the workflow modular so individual tools or providers can be
    replaced.
8.  Validate each stage with small tests before connecting the full
    pipeline.

### 2.2 Non-goals for the first version

-   Fully autonomous public publishing without human review.
-   Supporting every social platform from day one.
-   Building a custom video editor.
-   Training or hosting large AI models locally on the current computer.
-   Adding Docker, databases, or cloud infrastructure before there is a
    clear need.
-   Generating large volumes of low-value, repetitive videos simply to
    increase upload frequency.
-   Storing every generated image, audio file, and intermediate video
    forever.

------------------------------------------------------------------------

## 3. Guiding Principles

1.  **Reliability before complexity.** Prefer the simplest solution that
    can be tested and maintained.
2.  **Low cost by default.** Prefer free or low-cost tools where quality
    is acceptable. Identify costs before adopting paid services.
3.  **Local-first production.** Keep working media and rendering on the
    local machine where practical.
4.  **Modular design.** Separate orchestration, research, AI generation,
    media processing, publishing, and analytics.
5.  **Human oversight.** Require review of facts, creative quality, and
    the final video before public release.
6.  **Document before expanding.** Record important architecture and
    workflow decisions.
7.  **Inspect before implementing.** Check the repository, existing
    workflows, scripts, and documentation before creating or changing a
    feature.
8.  **No invented project state.** Clearly distinguish what is verified,
    implemented, tested, planned, proposed, or still unknown.
9.  **Small, testable changes.** Implement one logical feature at a time
    and define how to verify it.
10. **Respect rights and platform policies.** Use appropriately licensed
    visuals, music, voices, and other assets. Review current platform
    rules before publishing.

------------------------------------------------------------------------

## 4. Current Environment

The following reflects the environment reported and verified during
initial setup. Recheck it before making environment-dependent changes.

  ------------------------------------------------------------------------------------------
  Component                           Current state
  ----------------------------------- ------------------------------------------------------
  Operating system                    Windows 11 Home Single Language, version 25H2

  Hardware                            Intel Pentium Silver N6000, 4 cores / 4 logical
                                      processors

  Memory                              16 GB RAM

  Graphics                            Intel UHD integrated graphics

  Virtualization                      Enabled

  Linux environment                   WSL2 with Ubuntu

  Ubuntu username                     `angelrosebasillote`

  Project directory                   `/home/angelrosebasillote/Projects/AI-Video-Factory`

  Node.js in Ubuntu                   v22.23.5 via NVM

  npm                                 Installed with Node.js

  n8n in Ubuntu                       v2.34.4, globally installed

  FFmpeg in Ubuntu                    v8.0.1, installed system-wide at `/usr/bin/ffmpeg`

  Docker                              Not installed/confirmed; defer installation

  Windows n8n                         A separate installation was previously present; do not
                                      alter it without checking first
  ------------------------------------------------------------------------------------------

### 4.1 Environment notes

-   Ubuntu is the primary environment for this project.
-   Windows n8n and Ubuntu n8n are separate installations. Avoid mixing
    their configuration or data.
-   The n8n web interface is accessed from the Windows browser at
    `http://localhost:5678` when the Ubuntu n8n process is running.
-   If n8n is started in a foreground terminal, that terminal must
    remain open while n8n is running.
-   WSL2 may stop when Windows shuts down or sleeps; plan for a reliable
    startup procedure later.
-   FFmpeg is installed system-wide. It is not stored inside the project
    directory.
-   Do not assume that n8n's Execute Command node is available or
    enabled. Verify the installed n8n version's behavior and security
    settings before choosing an integration method.
-   Docker is deferred because the current machine has modest CPU
    resources and the project does not yet require containers.

------------------------------------------------------------------------

## 5. Target Technical Architecture

### 5.1 Main components

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  n8n                                 Workflow orchestration, scheduling,
                                      routing, status updates, and
                                      integrations

  Node.js                             Custom scripts and local helper
                                      services

  FFmpeg                              Video and audio processing,
                                      composition, encoding, and
                                      rendering

  AI language model                   Research assistance, script
                                      drafting, scene descriptions,
                                      metadata, and structured outputs

  Image generation provider           Create or source visual assets for
                                      scenes

  Text-to-speech provider             Generate narration audio

  Subtitle generation/timing          Produce subtitle text and align it
                                      with narration

  Content tracker                     Track topics, sources, scripts,
                                      assets, production status, and
                                      publication details

  Git                                 Version-control source code,
                                      documentation, workflow exports,
                                      and configuration templates

  YouTube integration                 Upload approved videos and record
                                      publication metadata

  Analytics                           Track video performance and inform
                                      future content decisions
  -----------------------------------------------------------------------

### 5.2 Architecture rules

-   n8n coordinates tasks; it should not become the video editor.
-   FFmpeg performs media composition and rendering.
-   Node.js handles custom logic that is awkward or unsafe to implement
    directly inside n8n.
-   Pass file paths and metadata between workflow stages instead of
    passing large video binaries through n8n whenever possible.
-   Store API credentials in n8n credentials or another secure secret
    store---not in workflow exports, source files, or Git.
-   Use provider-independent interfaces where reasonable so a service
    can be replaced without redesigning the whole system.
-   Keep the content record and production status separate from
    temporary media files.

### 5.3 Rendering target for the initial format

These are initial project defaults, not universal platform requirements:

-   Aspect ratio: 9:16 vertical
-   Resolution: 1080 × 1920
-   Frame rate: 30 FPS
-   Container: MP4
-   Video codec: H.264
-   Audio: AAC
-   Typical target duration: approximately 40--60 seconds
-   Typical storyboard: approximately 5--8 scenes

Actual duration, bitrate, loudness, and platform-specific requirements
should be tested and adjusted based on content quality and current
platform guidance.

------------------------------------------------------------------------

## 6. End-to-End Production Pipeline

Each content item should move through a controlled sequence.

### Stage 1 --- Topic intake

-   Capture a topic idea or candidate question.
-   Check whether it fits the educational niche.
-   Assign a unique content ID, for example `AVF-00001`.
-   Check for duplicate or overly similar topics.
-   Record the idea and its initial status.

**Output:** A tracked content idea.

### Stage 2 --- Research and fact validation

-   Gather information from credible sources.
-   Prefer primary sources and reputable reference material where
    possible.
-   Record source titles, URLs, access dates, and the claims they
    support.
-   Identify uncertain, disputed, or time-sensitive claims.
-   Do not allow an AI-generated statement to count as evidence by
    itself.
-   Flag claims that require human verification.

**Output:** A research record with evidence and unresolved questions.

### Stage 3 --- Script generation

-   Draft a strong opening hook.
-   Explain the central idea clearly and accurately.
-   Use concise language suitable for spoken narration.
-   Avoid unsupported claims, fabricated quotations, and misleading
    framing.
-   Include a clear ending or takeaway.
-   Estimate spoken duration.
-   Link factual statements to the research record.

**Output:** A reviewable script.

### Stage 4 --- Storyboarding

-   Divide the script into scenes.
-   Define the purpose and duration of each scene.
-   Write a visual description for each scene.
-   Specify image-generation prompts or identify suitable licensed
    assets.
-   Keep visual style consistent throughout the video.
-   Avoid visuals that imply facts not supported by the script.

**Output:** A scene-by-scene storyboard and asset list.

### Stage 5 --- Visual asset production

-   Generate or source the required images.
-   Check relevance, visual quality, consistency, and rights.
-   Use clear filenames tied to the content ID and scene number.
-   Regenerate or replace assets that fail review.

**Output:** Approved scene images or visual assets.

### Stage 6 --- Narration

-   Convert the approved script into speech.
-   Choose a voice and speaking style suitable for educational content.
-   Check pronunciation, pacing, clipping, and audio quality.
-   Keep the narration file associated with the content ID.

**Output:** Narration audio.

### Stage 7 --- Subtitle creation and timing

-   Generate subtitle text from the approved script or narration.
-   Align subtitle timing to the spoken audio.
-   Check spelling, punctuation, line length, and readability.
-   Ensure subtitles remain within safe screen areas.

**Output:** Timed subtitle file, such as SRT or ASS.

### Stage 8 --- Video rendering

Use FFmpeg to combine:

-   Scene images or clips
-   Motion effects or transitions, where appropriate
-   Narration audio
-   Subtitles
-   Optional licensed background music or sound effects

Render to the target vertical format and encoding settings.

**Output:** A complete draft MP4.

### Stage 9 --- Quality control

Automated checks should verify, where practical:

-   File exists and can be decoded.
-   Resolution and aspect ratio are correct.
-   Duration is within the intended range.
-   Audio stream exists and is audible.
-   Subtitle file is present and timing is valid.
-   No scene or audio file is missing.
-   Output filename and content ID match.

Human review should verify:

-   Factual accuracy and source support.
-   Clear narration and pronunciation.
-   Readable subtitles.
-   Appropriate visuals and pacing.
-   No accidental blank frames, awkward cuts, or rendering defects.
-   No rights or policy concerns.

**Output:** QC result and a reviewable video.

### Stage 10 --- Human approval

-   Send the draft video and review information to the chosen approval
    channel.
-   Allow approval, rejection, or a request for changes.
-   Do not publish publicly unless approval is recorded.
-   Keep a record of who or what approved the item and when.

**Output:** Approved or returned-for-revision content.

### Stage 11 --- Publishing

-   Initially upload approved videos as **unlisted** for controlled
    testing.
-   Verify title, description, tags or other metadata, visibility, and
    video processing.
-   Record the YouTube video ID, URL, upload date, and visibility.
-   Public publishing should be a deliberate later step after the
    process is reliable.

**Output:** Published video record.

### Stage 12 --- Analytics and improvement

-   Collect available performance metrics.
-   Track views, watch time, retention, engagement, and other relevant
    metrics where available.
-   Compare performance across topics and creative approaches.
-   Use results to improve future scripts and production decisions.
-   Avoid making decisions from very small or misleading samples.

**Output:** Performance record and improvement ideas.

------------------------------------------------------------------------

## 7. Content Tracking and Data Model

### 7.1 Initial tracking approach

Start with a simple spreadsheet or similarly lightweight tracker. Google
Sheets is a candidate for the prototype, but the final choice remains
open. Move to a database such as PostgreSQL only when the workflow's
data volume or complexity justifies it.

### 7.2 Suggested content fields

-   `content_id`
-   `topic`
-   `working_title`
-   `niche_or_category`
-   `status`
-   `research_sources`
-   `research_notes`
-   `script_version`
-   `storyboard_path`
-   `image_asset_paths`
-   `narration_path`
-   `subtitle_path`
-   `rendered_video_path`
-   `qc_status`
-   `approval_status`
-   `platform`
-   `platform_video_id`
-   `published_url`
-   `published_at`
-   `analytics_last_checked_at`
-   `notes`
-   `created_at`
-   `updated_at`

Keep the data model small at first. Add fields only when a real workflow
requirement needs them.

### 7.3 Suggested production statuses

`IDEA` → `RESEARCHED` → `SCRIPTED` → `STORYBOARDED` → `PRODUCED` →
`QC_PASSED` → `APPROVED` → `PUBLISHED` → `ANALYZED`

Additional exception statuses may include `NEEDS_REVISION`, `BLOCKED`,
and `CANCELLED`.

A status must represent a real, verifiable state---not simply that a
workflow node ran.

------------------------------------------------------------------------

## 8. File and Storage Management

### 8.1 Working directory

The intended project directory is:

`/home/angelrosebasillote/Projects/AI-Video-Factory`

The following is a proposed repository layout. Verify the current
directory before creating, moving, or deleting anything.

``` text
AI-Video-Factory/
├── README.md
├── CHANGELOG.md
├── .gitignore
├── docs/
│   ├── IMPLEMENTATION_PLAN.md
│   ├── ARCHITECTURE.md
│   ├── ENVIRONMENT.md
│   ├── WORKFLOWS.md
│   ├── DATA_MODEL.md
│   ├── TESTING.md
│   ├── SECURITY.md
│   ├── TROUBLESHOOTING.md
│   ├── FEATURES.md
│   └── decisions/
├── workflows/
│   └── n8n/
├── scripts/
├── research/
├── images/
├── audio/
├── subtitles/
├── output/
├── temp/
└── logs/
```

### 8.2 Storage policy

-   Keep active production files in the Ubuntu project directory for
    local processing.
-   Keep lightweight records, scripts, source references, metadata, and
    project documentation.
-   Treat generated images, audio, intermediate renders, and temporary
    files as disposable unless needed for a specific reason.
-   After successful publishing, temporary media may be deleted only
    after confirming the final upload is accessible and the required
    metadata and records are saved.
-   Decide separately whether to retain a final MP4 backup.
-   Do not use Git to store large generated media or temporary files by
    default.
-   Cloud storage is optional and should be introduced only if backup,
    access, or retention needs justify its cost.

### 8.3 File naming

Use content IDs and clear scene identifiers. Example:

``` text
AVF-00001/
├── research.md
├── script-v01.md
├── storyboard-v01.json
├── images/
│   ├── scene-01.png
│   └── scene-02.png
├── audio/
│   └── narration-v01.wav
├── subtitles/
│   └── subtitles-v01.srt
└── output/
    └── AVF-00001-draft-v01.mp4
```

This is an example structure for a content item; it does not mean all
these files or folders have already been created.

------------------------------------------------------------------------

## 9. Git and Documentation Strategy

### 9.1 Git purpose

Git is the project's change history and source of truth for code and
documentation. It helps prevent accidental overwrites, duplicated work,
and uncertainty about which implementation or plan is current.

### 9.2 What belongs in Git

-   Source code and scripts
-   Project documentation
-   Sanitized n8n workflow exports
-   Tests and small test fixtures
-   Rendering templates and reusable configuration
-   `.env.example` files containing placeholder values only
-   Decision records and changelog

### 9.3 What must not be committed

-   API keys, passwords, access tokens, OAuth secrets, or private
    credentials
-   Real `.env` files
-   n8n databases or personal instance data
-   `node_modules/`
-   Temporary media and large generated assets
-   Logs containing sensitive information
-   Final videos, unless a small deliberate test fixture is needed

### 9.4 Branch and commit approach

-   `main` should contain the stable project state.
-   Use short-lived branches for larger or risky changes, for example
    `feature/script-generation`.
-   Make small commits that describe one logical change.
-   Example commit messages:
    -   `docs: add master implementation plan`
    -   `docs: document local environment`
    -   `feat: add ffmpeg render test`
    -   `fix: correct subtitle timing`

### 9.5 Documentation rules

-   Keep `README.md` as the project entry point.
-   Keep `docs/IMPLEMENTATION_PLAN.md` as the master roadmap.
-   Record important technical choices in `docs/decisions/`.
-   Update feature status when implementation changes.
-   Update documentation in the same change as the feature whenever
    practical.
-   Mark unknown or undecided details as `TBD`; do not present guesses
    as verified facts.

------------------------------------------------------------------------

## 10. Feature Inventory and Duplicate Prevention

Maintain `docs/FEATURES.md` as the feature register.

Each feature should have:

-   Feature ID
-   Name
-   Purpose
-   Status
-   Implementation location
-   Dependencies
-   Acceptance criteria
-   Related documentation
-   Notes or known limitations

Suggested statuses:

  Status          Meaning
  --------------- --------------------------------------------------------
  `PLANNED`       Agreed as part of the roadmap, not started
  `IN_PROGRESS`   Currently being implemented
  `IMPLEMENTED`   Code or workflow exists
  `TESTED`        Acceptance checks have passed
  `DEPRECATED`    Retired and should not be used for new work
  `BLOCKED`       Cannot proceed until a dependency or issue is resolved

Before proposing or implementing a feature:

1.  Inspect the feature register.
2.  Search the repository for existing scripts and workflows.
3.  Check whether an existing feature can be extended.
4.  Identify overlap with planned or implemented functionality.
5.  Record the decision before creating a parallel implementation.

Do not treat `IMPLEMENTED` as equivalent to `TESTED`.

------------------------------------------------------------------------

## 11. Implementation Roadmap

The roadmap is staged. Complete and verify the foundations before moving
into more complex automation.

### Phase 0 --- Project foundation and documentation

**Purpose:** Establish a reliable project structure and source of truth.

Tasks:

-   [ ] Confirm the project directory and inspect its current contents.
-   [ ] Verify Git is installed.
-   [ ] Initialize a Git repository only if one does not already exist.
-   [ ] Create and review `.gitignore`.
-   [ ] Create `README.md`.
-   [ ] Save this master plan as `docs/IMPLEMENTATION_PLAN.md`.
-   [ ] Create `docs/FEATURES.md`.
-   [ ] Create `docs/decisions/` and a decision-log template.
-   [ ] Record the verified environment in `docs/ENVIRONMENT.md`.
-   [ ] Make the initial documentation commit.
-   [ ] Verify repository status and confirm no secrets or generated
    media are staged.

**Exit criteria:** The repository has a documented baseline, a clean Git
history, and a feature register.

### Phase 1 --- Core infrastructure

**Purpose:** Confirm that the local tools can work together safely.

Tasks:

-   [ ] Verify Ubuntu, Node.js, npm, n8n, and FFmpeg versions.
-   [ ] Document how to start and stop n8n.
-   [ ] Verify the project directory is accessible to the chosen
    execution method.
-   [ ] Test a small Node.js script from the project directory.
-   [ ] Verify whether n8n's Execute Command node is available and
    permitted.
-   [ ] If it is unavailable or unsuitable, evaluate a restricted local
    Node.js rendering service.
-   [ ] Define safe input validation and output-folder rules for
    rendering.
-   [ ] Add a repeatable test that creates a short sample MP4.
-   [ ] Document expected output and troubleshooting steps.

**Exit criteria:** A documented, repeatable local test can render a
sample video without manual guesswork.

### Phase 2 --- Content intake and management

**Purpose:** Track ideas and prevent duplicate content work.

Tasks:

-   [ ] Choose the initial tracking tool.
-   [ ] Define the minimum content record.
-   [ ] Create unique content IDs.
-   [ ] Implement the production status lifecycle.
-   [ ] Create a basic n8n intake workflow.
-   [ ] Add duplicate-topic checks.
-   [ ] Test creating, updating, and retrieving content records.

**Exit criteria:** A new topic can be recorded, assigned an ID, and
tracked through status changes.

### Phase 3 --- Research and script generation

**Purpose:** Produce useful, evidence-backed scripts.

Tasks:

-   [ ] Choose the language model and provider.
-   [ ] Define acceptable research sources and source-record format.
-   [ ] Design structured research output.
-   [ ] Design the script format and quality checklist.
-   [ ] Generate a script from a researched topic.
-   [ ] Link claims to supporting sources.
-   [ ] Add human fact-checking and script approval.
-   [ ] Test with several topics and review factual quality.

**Exit criteria:** The system can produce a reviewable script with
traceable sources and a clear human verification step.

### Phase 4 --- Storyboarding and visual generation

**Purpose:** Convert approved scripts into coherent visual scenes.

Tasks:

-   [ ] Define a storyboard schema.
-   [ ] Set scene-count and visual-style guidelines.
-   [ ] Choose an image generation or licensed-asset provider.
-   [ ] Define asset naming and storage conventions.
-   [ ] Generate or source images for each scene.
-   [ ] Review visual accuracy, consistency, quality, and usage rights.
-   [ ] Test a complete storyboard with a small number of scenes.

**Exit criteria:** An approved script can produce a complete, reviewable
storyboard and scene assets.

### Phase 5 --- Narration and subtitles

**Purpose:** Produce clear narration and readable, synchronized
subtitles.

Tasks:

-   [ ] Choose a text-to-speech approach.
-   [ ] Compare local and cloud voice quality, cost, and reliability.
-   [ ] Define voice and pronunciation guidelines.
-   [ ] Generate narration from an approved script.
-   [ ] Choose a subtitle creation and timing method.
-   [ ] Generate and validate subtitle files.
-   [ ] Review audio quality, pacing, pronunciation, and subtitle
    readability.

**Exit criteria:** A script can be converted into narration and
correctly timed subtitles.

### Phase 6 --- Automated video rendering

**Purpose:** Assemble the assets into a consistent vertical video.

Tasks:

-   [ ] Define a rendering configuration.
-   [ ] Create reusable FFmpeg templates.
-   [ ] Combine images, narration, and subtitles.
-   [ ] Add motion and transitions only where they improve the result.
-   [ ] Add optional licensed music only after rights and audio mixing
    are checked.
-   [ ] Validate resolution, frame rate, codecs, duration, and audio.
-   [ ] Make rendering repeatable from a content record and asset paths.
-   [ ] Test failure handling for missing or invalid assets.

**Exit criteria:** A complete draft video can be rendered repeatably
from approved production assets.

### Phase 7 --- Quality control and human approval

**Purpose:** Prevent defective or unreviewed videos from being
published.

Tasks:

-   [ ] Implement automated file and media checks.
-   [ ] Create a human review checklist.
-   [ ] Choose an approval channel, with Telegram as a candidate.
-   [ ] Send draft videos and review context for approval.
-   [ ] Support approve, reject, and request-revision outcomes.
-   [ ] Record the decision and prevent unapproved publishing.

**Exit criteria:** A draft cannot proceed to publishing unless required
automated checks pass and approval is recorded.

### Phase 8 --- YouTube publishing

**Purpose:** Publish approved videos in a controlled way.

Tasks:

-   [ ] Review current YouTube API requirements and quotas.
-   [ ] Set up credentials securely.
-   [ ] Define metadata templates.
-   [ ] Upload approved videos as unlisted initially.
-   [ ] Verify upload processing and the resulting video URL.
-   [ ] Record video ID, URL, visibility, and upload timestamp.
-   [ ] Test retries and error handling.
-   [ ] Consider public publishing only after unlisted uploads are
    reliable.

**Exit criteria:** An approved video can be uploaded as unlisted and its
publication record saved.

### Phase 9 --- Analytics

**Purpose:** Measure performance and improve future content.

Tasks:

-   [ ] Identify the metrics available through the selected platform
    integration.
-   [ ] Define a practical analytics collection schedule.
-   [ ] Store metrics with collection timestamps.
-   [ ] Create basic summaries and comparisons.
-   [ ] Use results to inform content improvements without overreacting
    to small samples.

**Exit criteria:** Published videos have a repeatable analytics record
and a basic performance summary.

### Phase 10 --- Expansion and optimization

**Purpose:** Improve efficiency and adapt the system to additional
channels.

Potential tasks:

-   [ ] Improve throughput and resource use.
-   [ ] Add stronger retry, alerting, and recovery behavior.
-   [ ] Add additional content formats.
-   [ ] Adapt publishing for TikTok, Facebook Reels, and Instagram
    Reels.
-   [ ] Add optional cloud backup or archival.
-   [ ] Consider a database if the tracker becomes limiting.
-   [ ] Reassess Docker or other deployment options only when they solve
    a real operational problem.

**Exit criteria:** The original workflow is stable and additional
platforms or capabilities can be added without destabilizing the core
system.

------------------------------------------------------------------------

## 12. Quality Standards

Every published video should meet these minimum standards:

### Content

-   Provides a clear educational takeaway.
-   Uses factual claims that can be checked against recorded sources.
-   Avoids fabricated facts, unsupported certainty, and misleading
    clickbait.
-   Is sufficiently original and useful rather than repetitive or
    mass-produced filler.

### Audio and visuals

-   Narration is understandable and appropriately paced.
-   Visuals support the story and do not misrepresent the facts.
-   Assets are appropriately licensed or otherwise cleared for the
    intended use.
-   Music and sound effects do not overpower narration.

### Subtitles and rendering

-   Subtitles are accurate, synchronized, readable, and positioned
    safely.
-   The video has the intended vertical dimensions and playback format.
-   There are no missing scenes, unintended blank frames, broken audio,
    or corrupted output.

### Publishing

-   Metadata is checked.
-   Human approval is recorded.
-   Visibility is intentional.
-   The resulting platform URL and video ID are stored.

------------------------------------------------------------------------

## 13. Security and Reliability

-   Never commit credentials or private tokens to Git.
-   Use n8n's credential management for supported integrations.
-   Keep workflow exports sanitized.
-   Restrict local rendering inputs to expected project directories.
-   Validate filenames and parameters passed to FFmpeg.
-   Avoid constructing shell commands directly from untrusted user or
    AI-generated text.
-   Use explicit timeouts and error handling for long-running tasks.
-   Keep logs useful but free of secrets.
-   Back up documentation and source code through Git.
-   Do not delete source assets until the final output and required
    records have been verified.
-   Test recovery behavior before enabling unattended or scheduled
    production.

------------------------------------------------------------------------

## 14. AI-Assisted Development Protocol

Any AI assistant helping with this repository must follow these rules.

### Before making a change

1.  Read `README.md` and the relevant sections of this implementation
    plan.
2.  Inspect `docs/FEATURES.md`.
3.  Inspect the relevant architecture, workflow, script, and decision
    documents.
4.  Search the repository for existing or overlapping functionality.
5.  Confirm the actual current files and tool versions when they matter.
6.  State assumptions and unknowns explicitly.

### Before significant implementation

Explain:

-   What will be changed.
-   Why the change is needed.
-   Which files or workflows will be affected.
-   Dependencies and likely costs.
-   Risks and security considerations.
-   How the result will be tested.
-   Which documentation or feature statuses must be updated.

### During implementation

-   Work on one logical feature at a time.
-   Prefer small changes that can be tested immediately.
-   Do not replace working functionality without explaining the reason
    and obtaining agreement when the change is significant.
-   Do not create a second implementation before checking whether one
    already exists.
-   Do not claim a command, workflow, or feature works unless it has
    been tested or clearly label it as unverified.
-   Do not expose or commit secrets.

### After implementation

Report:

-   Files created or modified.
-   What was implemented.
-   Tests performed and their actual results.
-   What remains untested or incomplete.
-   Documentation and feature-register updates.
-   The next recommended step.

------------------------------------------------------------------------

## 15. Open Decisions

These decisions are not finalized. Keep them as `TBD` until researched
and agreed.

  -----------------------------------------------------------------------
  Decision                            Current position
  ----------------------------------- -----------------------------------
  Language model/provider             TBD

  Research sources and research       TBD
  method                              

  Image generation provider or asset  TBD
  source                              

  Text-to-speech provider             TBD

  Subtitle timing method              TBD

  n8n-to-FFmpeg integration           Verify Execute Command
                                      availability; otherwise evaluate a
                                      restricted Node.js service

  Content tracker                     Lightweight spreadsheet is the
                                      initial direction; exact tool TBD

  Human approval channel              Telegram is a candidate

  YouTube API and upload setup        TBD

  Git remote hosting                  Local Git first; private remote
                                      backup can be considered

  Final MP4 retention                 TBD

  Temporary media cleanup timing      Delete only after successful upload
                                      and record verification

  Public publishing automation        Deferred until unlisted publishing
                                      is reliable

  Docker                              Deferred unless a clear need
                                      emerges
  -----------------------------------------------------------------------

Record each finalized decision in `docs/decisions/` with its context,
options considered, decision, rationale, and date.

------------------------------------------------------------------------

## 16. Minimum Viable Product (MVP)

The first useful version should do one thing reliably: produce a single
educational short video from a tracked topic and prepare it for human
approval.

MVP capabilities:

1.  Record a topic and assign a content ID.
2.  Gather and record research sources.
3.  Generate a script for human fact-checking.
4.  Create a simple storyboard.
5.  Prepare scene images.
6.  Generate narration.
7.  Create timed subtitles.
8.  Render a vertical MP4 with FFmpeg.
9.  Run basic automated quality checks.
10. Present the video for human approval.
11. Keep the approved output and production record.

YouTube upload can follow after the local production and review process
is repeatable. The MVP is not complete merely because a workflow runs;
it is complete when the output meets the agreed quality checks and can
be reproduced.

------------------------------------------------------------------------

## 17. Immediate Next Actions

Work through these in order:

1.  Confirm the current project directory and inspect its contents
    before changing anything.
2.  Check whether Git is installed.
3.  Check whether the directory is already a Git repository.
4.  Create or review `.gitignore` so credentials, temporary media, logs,
    and generated outputs are excluded appropriately.
5.  Save this document as `docs/IMPLEMENTATION_PLAN.md`.
6.  Create the initial `README.md`.
7.  Create `docs/FEATURES.md` and a decision-log template.
8.  Record the verified environment in `docs/ENVIRONMENT.md`.
9.  Make the first Git commit.
10. Verify the repository status and confirm the commit contains no
    secrets or unnecessary media.
11. Continue to Phase 1 only after the Phase 0 exit criteria are met.

**Important:** Do not run `git init`, overwrite files, or delete
existing folders until the current repository state and contents have
been inspected.

------------------------------------------------------------------------

## 18. Change Log

  -----------------------------------------------------------------------
  Version                 Date                    Changes
  ----------------------- ----------------------- -----------------------
  0.1                     2026-12-01              Initial master
                                                  implementation plan and
                                                  project blueprint

  -----------------------------------------------------------------------
