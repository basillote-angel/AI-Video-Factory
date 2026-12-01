# AI Video Factory

**Automated AI-Powered Video Content Creation System**

AI Video Factory is a local-first automation project for producing educational short-form videos. It is designed to coordinate the content-production process—from topic intake and research through scripting, visuals, narration, subtitles, rendering, quality review, and publishing.

The initial target is **YouTube Shorts**, with the architecture intended to support adaptation to other short-form platforms later.

> **Project status:** Foundation and documentation setup. The production pipeline is planned; individual features must be verified against the feature inventory before being marked implemented or tested.

## Project goals

- Build a repeatable workflow for producing useful, engaging educational videos.
- Automate routine production steps while retaining human review and approval.
- Keep the initial system simple, reliable, and affordable.
- Use local tools for orchestration and media processing where practical.
- Maintain clear documentation and a feature inventory to prevent duplicated or conflicting work.

## Initial content direction

- **Niche:** Educational facts and interesting knowledge.
- **Format:** Faceless videos using AI-generated images, narration, and subtitles.
- **Initial platform:** YouTube Shorts.
- **Initial output target:** Vertical 1080 × 1920 MP4, 30 FPS, approximately 40–60 seconds. These are project targets and may be adjusted after testing and platform review.

## Planned production workflow

1. Receive a topic or content idea.
2. Research the topic and validate factual claims.
3. Generate a script and opening hook.
4. Create a scene-by-scene storyboard.
5. Generate or obtain suitable visual assets.
6. Generate narration.
7. Create subtitles synchronized with the narration.
8. Render the video using FFmpeg.
9. Run technical and editorial quality checks.
10. Request human review and approval.
11. Publish to YouTube, initially using an unlisted review stage.
12. Record results and use analytics to improve future content.

The workflow is orchestrated by n8n. Node.js helper scripts and FFmpeg handle custom processing and media rendering where appropriate. The exact integration between n8n and FFmpeg remains subject to testing and is recorded in the decision log.

## Technology and environment

| Component | Current project direction |
|---|---|
| Operating environment | Ubuntu on WSL2 (Windows 11 host) |
| Workflow orchestration | n8n |
| Runtime and helper logic | Node.js |
| Video rendering | FFmpeg |
| Version control | Git |
| Initial publishing target | YouTube Shorts |

The project currently uses a local Ubuntu WSL2 environment. Docker has deliberately been deferred to avoid adding operational overhead before it is needed.

## Repository structure

```text
AI-Video-Factory/
├── README.md
├── .gitignore
├── docs/
│   ├── AI-Video-Factory-Implementation-Plan.md
│   ├── ARCHITECTURE.md
│   ├── architecture-diagram.png
│   ├── DECISIONS.md
│   └── FEATURES.md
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

Some directories are currently placeholders for future implementation. Their presence does not mean the corresponding pipeline features are complete.

## Documentation

The `docs/` directory is the project's reference point:

- **[Implementation Plan](docs/AI-Video-Factory-Implementation-Plan.md):** Phases, planned work, dependencies, and implementation sequence.
- **[Architecture](docs/ARCHITECTURE.md):** System components, responsibilities, and data flow.
- **[Feature Inventory](docs/FEATURES.md):** Feature IDs, status, dependencies, and acceptance criteria.
- **[Decision Log](docs/DECISIONS.md):** Accepted decisions, proposals, and unresolved technical choices.

Consult these documents and inspect the existing repository and n8n workflows before implementing or proposing a feature. Update the relevant documentation when a feature or technical decision changes.

## Development principles

1. **Inspect before changing.** Check the implementation plan, feature inventory, decision log, source files, and existing workflows before adding functionality.
2. **Avoid duplicate features.** Reuse or extend existing capabilities where appropriate rather than creating overlapping implementations.
3. **Build incrementally.** Implement one small, testable unit at a time.
4. **Verify honestly.** Distinguish planned, implemented, and tested work. Do not mark a feature complete without evidence and its acceptance checks.
5. **Keep a human in the loop.** Require review and approval before public publishing during the initial stages.
6. **Protect credentials.** Never commit API keys, passwords, OAuth tokens, or private configuration. Keep secrets in local environment configuration and exclude them from Git.
7. **Keep generated assets out of source control by default.** Large or temporary media belongs in the designated local directories unless a small test fixture is deliberately selected for version control.

## Getting started

### Prerequisites

The current development environment is Ubuntu under WSL2, with Node.js, npm, n8n, FFmpeg, and Git used by the project. Verify installed versions in the environment before running workflows.

### Local project directory

```bash
cd ~/Projects/AI-Video-Factory
```

### Verify tools

```bash
node --version
npm --version
n8n --version
ffmpeg -version | head -n 1
git --version
```

n8n is accessed from the Windows browser through:

```text
http://localhost:5678
```

Start n8n using the method configured in the local Ubuntu environment. Keep the terminal or service running while you use the local instance.

## Git and contribution workflow

The `main` branch is intended to hold the stable project state. Make small, focused changes and use descriptive commit messages, for example:

```text
docs: add project architecture
feat: add content intake workflow
test: verify vertical video rendering
```

Before committing, inspect the staged changes:

```bash
git status
git diff --cached
```

Do not commit secrets, personal n8n instance data, temporary files, or generated production media.

## Current status and next milestone

The repository foundation is being assembled. The implementation plan, architecture, feature inventory, and decision log are present in `docs/`. Node.js, n8n, and FFmpeg have previously been installed in the Ubuntu environment, and a basic FFmpeg test video has been rendered successfully.

The next milestone is to complete and review the repository documentation, make the initial Git commit, then begin the first small n8n workflow. Tool availability and workflow behavior must be checked in the actual local environment before relying on them.

## License

No license has been selected yet. Until one is added, do not assume this project grants permission to reuse, redistribute, or commercially exploit its source or generated assets.
