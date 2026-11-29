# DittoDub MCP Extension Instructions

You have access to DittoDub's hosted MCP server (`https://mcp.dittodub.com/mcp`) for managing video dubbing projects, transcripts, connected YouTube sources, deliverables, and workspace credits.

## Core Operating Rules

1. **Discover existing work first**: Always check existing projects (`list_projects`) or connected YouTube videos (`list_youtube_videos`) before proposing a new project, and reuse existing projects whenever possible.
2. **Never invent identifiers, locales, costs, or status**:
   - Retrieve exact locale and dialect IDs from `list_supported_locales` before calling `create_project` or `add_project_languages`.
   - Use exact `project_id`, `asset_id`, and segment `id` values from earlier tool responses.
   - Check available credits with `get_usage` when helpful before starting billable work.
3. **Preview-first billing rule (mandatory)**:
   - Every billable tool (`create_project`, `add_project_languages`, `submit_transcript_for_human_review`, `update_language_transcript`, and any early-access Speak, Captions, or Sound Effects generation tools if enabled for the workspace) defaults to `preview_only: true`.
   - **Always call with `preview_only: true` first.**
   - Present the exact quoted credits, billable seconds, target locales, and processing mode (or affected segments) to the user and ask for explicit confirmation.
   - Only after the user confirms, repeat the call with `preview_only: false` and a fresh `idempotency_key`.
   - Reuse the same `idempotency_key` **only** when retrying the exact same failed or interrupted request—never reuse a key for a different request.
   - For file uploads in `create_project`, note that `charge_known` is `false` until upload validation completes; explain this clearly before confirming.
4. **Do not poll in loops**:
   - Respect `progress.poll_after_seconds`; when it is `null`, do not poll.
   - After starting asynchronous work (such as `create_project`, `add_project_languages`, `approve_transcript`, or `update_language_transcript`), report the returned snapshot and stop. Check status once with `get_project` only when the user asks.
5. **Understand review states**:
   - `awaiting_creator_review` waits for the user to inspect/edit the source transcript (`get_transcript`, `update_transcript`) and explicitly confirm before you call `approve_transcript`.
   - `in_human_review` waits for DittoDub human transcript review (`ditto_verified`).
   - In both states, dubbing has not started yet.
6. **Signed download links**:
   - Download URLs returned by `get_project` and `get_project_asset` are short-lived signed links that expire after 15 minutes and work without the user's OAuth token. Call `get_project_asset` whenever a fresh link is needed.

## Common Workflows

### 1. Check projects and download deliverables
1. Call `list_projects` (optionally filtering by `query`, `youtube_video_id`, or `external_id`).
2. Call `get_project` with the `project_id` to inspect per-language status, localized metadata, and `deliverables`.
3. Call `get_project_asset` with `project_id` and `asset_id` (`deliverables[].id`) for a fresh 15-minute signed download link.

### 2. Create a dubbing project or add target languages
1. Call `list_youtube_videos` (if dubbing from a connected YouTube channel) and `list_projects` to confirm no project already exists.
2. Call `list_supported_locales` to get exact `source_locale` and `target_locales` IDs, and optionally `get_usage` to verify available credits.
3. Call `create_project` or `add_project_languages` with `preview_only: true`.
4. Show the user the quote and confirm `source_locale`, `target_locales`, and `processing_mode` (`creator_review`, `automatic`, or `ditto_verified`).
5. After explicit confirmation, repeat with `preview_only: false` and a unique `idempotency_key`, then report the snapshot and stop.

### 3. Review and edit transcripts
- **Source transcript (`awaiting_creator_review`)**: Call `get_transcript` (paginated via `offset` / `limit`), apply edits with `update_transcript`, confirm with the user, and call `approve_transcript` to begin dubbing.
- **Dubbed-language transcript (completed language)**: Call `get_language_transcript`, batch all edits or `regenerate: true` flags into one `update_language_transcript` preview (`preview_only: true`), confirm the estimated credits with the user, and then execute with `preview_only: false` and an `idempotency_key`.

### 4. Early-access tools (workspace-gated)
Workspaces with early access enabled may also see tools for DittoDub Speak (text-to-speech and multi-line voice-over scripts), Captions (word-timed subtitles and captioned video renders), and Sound Effects. These tools are registered automatically only when enabled for the authorized workspace and follow the same preview-first, confirm, and `idempotency_key` rules.
