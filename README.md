# DittoDub Extension for Gemini CLI

Connect [Gemini CLI](https://geminicli.com) to [DittoDub](https://dittodub.com)'s hosted MCP server (`https://mcp.dittodub.com/mcp`) to manage video dubbing projects, review and edit transcripts, inspect connected YouTube videos, download localized deliverables, and preview credit usage before starting billable work.

## Features

- **Project discovery & status**: List workspace dubbing projects, check per-language progress, and inspect localized titles, descriptions, tags, and deliverables.
- **Deliverable downloads**: Generate fresh 15-minute signed download links for completed dubbed audio (MP3), subtitles (SRT/VTT), and translated thumbnails.
- **Connected YouTube videos**: Browse videos from YouTube channels linked to your DittoDub workspace and see which already have dubbing projects.
- **Transcript review & editing**: Read and edit source transcripts while awaiting creator review, approve transcripts to begin dubbing, and preview or apply corrections to dubbed-language transcripts.
- **Preview-first credit safety**: Every billable action (`create_project`, `add_project_languages`, `submit_transcript_for_human_review`, `update_language_transcript`, plus any early-access tools enabled for your workspace) defaults to `preview_only: true` and requires explicit confirmation and an `idempotency_key` to execute.

## Prerequisites

- [Gemini CLI](https://geminicli.com) installed with `git` available on your machine.
- A [DittoDub](https://dittodub.com) account with access to a workspace.
- Local web browser access for the OAuth 2.1 sign-in callback (interactive browser login is required on first authentication).

## Installation

Install the extension from GitHub:

```bash
gemini extensions install https://github.com/RedAvocado/dittodub-gemini-extension
```

Restart Gemini CLI after installing, then authenticate with your DittoDub account:

```text
/mcp auth dittodub
```

Your browser will open to sign in to DittoDub and select the workspace to authorize. Access tokens and refresh tokens are managed automatically by Gemini CLI via OAuth 2.1 (PKCE S256).

> **Note:** Available write tools depend on your DittoDub workspace role. Read-only viewers receive discovery, status, download, and transcript-reading tools. Workspaces with early access enabled may also see Speak, Captions, and Sound Effects tools automatically.

## Available Tools (Generally Available)

### Read-Only Tools
- `list_supported_locales` — List exact locale and dialect IDs accepted by DittoDub.
- `list_projects` — List or search dubbing projects in the authorized workspace.
- `list_youtube_videos` — List videos from connected YouTube channels and any matching projects.
- `get_usage` — View total, reserved, and available credits and billable seconds.
- `get_project` — Inspect a project's progress, target languages, localized metadata, deliverables, and optional multipart upload transfer state.
- `get_project_asset` — Get a fresh 15-minute signed download link for a completed audio, subtitle, or thumbnail deliverable.
- `get_transcript` — Read paged segments and speakers for a project's source transcript.
- `get_language_transcript` — Read paged segments for one dubbed language's transcript.

### Write & Preview-First Billable Tools
- `create_project` — Preview the credit quote or create a YouTube or multipart-upload dubbing project.
- `add_project_languages` — Preview the credit quote or add new target languages to an existing project.
- `submit_transcript_for_human_review` — Preview the credit quote or submit an eligible source transcript for human review.
- `update_transcript` — Edit source transcript text or speaker assignments while awaiting creator review.
- `approve_transcript` — Approve a reviewed source transcript and start dubbing.
- `update_language_transcript` — Preview credit usage or edit/re-voice segments in a completed dubbed-language transcript.

## Example Prompts

- *"Check my available DittoDub credits and list the supported Spanish and Japanese locales."*
- *"List my recent DittoDub projects and show which ones are awaiting creator transcript review."*
- *"Preview the credit cost to add French (`fr_fr`) to my latest DittoDub project without charging anything."*
- *"Get fresh download links for the completed Spanish audio and SRT subtitles on project `<project_id>`."*

## Read-Only Management Variant

If you only want read-only discovery, status, download, and transcript inspection without write tools, DittoDub also hosts `https://mcp.dittodub.com/mcp/management`.

## Documentation & Support

- MCP Documentation: https://dittodub.com/docs/mcp
- Website: https://dittodub.com
- Support: https://dittodub.com/help
- Privacy Policy: https://dittodub.com/legal/privacy-policy
- Terms of Service: https://dittodub.com/legal/terms-of-service

## License

MIT — see [LICENSE](./LICENSE).
