# Lovable API — Endpoint-by-Endpoint Reference

> **Companion to [`lovable-api.md`](./lovable-api.md).** That document covers
> the auth model, refresh strategy, and the two API surfaces in the abstract.
> This one walks every public endpoint with method, path, headers, request
> body, response body, real example, and operational notes.
>
> Source of truth: `@lovable.dev/sdk` v0.1.8 (`dist/index.d.ts` + the
> compiled JS), supplemented by live network captures against
> `https://api.lovable.dev` and `https://lovable.dev` between 2026-04-30 and
> the date of this commit. JSON response examples are real responses,
> redacted only where account-specific (project ids are kept where they help
> understand the schema).

## Conventions

- **Base URLs**
  - Public/SDK: `https://api.lovable.dev`
  - Internal/App: `https://lovable.dev`
- **Auth header (one of)**
  - `Authorization: Bearer <firebase_id_token>`
  - `Lovable-API-Key: lov_...` (public surface only)
- **Always set `Accept: application/json`** for JSON endpoints. The SDK does
  this for you.
- **SDK 0.1.8+ sends `X-Client-Source`** (`sdk` by default). `lovagentic`
  sets this to `cli` so Lovable observability can distinguish agent runs.
- **Content type for POST/PUT bodies** is `application/json` unless noted.
- **All timestamps** are ISO 8601 strings (`2026-04-30T19:32:22.200Z`).
- **All IDs** are opaque strings; sometimes UUIDs, sometimes Firebase doc
  ids, sometimes ULIDs prefixed `workspace_…`. Don't pattern-match on them.

Errors come through as `{ "type": "...", "message": "...", "details": "..." }`
with the matching HTTP status. The SDK wraps them in `ApiError(status, message, type, detail)`.

---

## Table of contents

- [User & workspaces](#user--workspaces)
  - [GET /v1/me](#get-v1me)
  - [GET /v1/workspaces](#get-v1workspaces)
  - [GET /v1/workspaces/{wsId}](#get-v1workspaceswsid)
  - [GET /v1/workspaces/{wsId}/knowledge](#getput-v1workspaceswsidknowledge)
  - [PUT /v1/workspaces/{wsId}/knowledge](#getput-v1workspaceswsidknowledge)
  - [PUT /v1/workspaces/{wsId}/folders/{folderId}/visibility](#put-v1workspaceswsidfoldersfolderidvisibility)
- [Workspace memberships (no `/v1`)](#workspace-memberships-no-v1)
  - [GET /workspaces/{wsId}/memberships](#get-workspaceswsidmemberships)
  - [POST /workspaces/{wsId}/memberships](#post-workspaceswsidmemberships)
  - [DELETE /workspaces/{wsId}/memberships/{userId}](#delete-workspaceswsidmembershipsuserid)
- [Projects](#projects)
  - [GET /v1/workspaces/{wsId}/projects](#get-v1workspaceswsidprojects)
  - [POST /v1/workspaces/{wsId}/projects](#post-v1workspaceswsidprojects)
  - [GET /v1/projects/{pid}](#get-v1projectspid)
  - [PUT /v1/projects/{pid}/visibility](#put-v1projectspidvisibility)
  - [GET /v1/projects/{pid}/knowledge](#getput-v1projectspidknowledge)
  - [PUT /v1/projects/{pid}/knowledge](#getput-v1projectspidknowledge)
- [Library & templates](#library--templates)
  - [GET /v1/workspaces/{wsId}/available-library-projects](#get-v1workspaceswsidavailable-library-projects)
  - [GET /v1/workspaces/{wsId}/available-template-projects](#get-v1workspaceswsidavailable-template-projects)
- [Messages & chat](#messages--chat)
  - [POST /v1/projects/{pid}/messages](#post-v1projectspidmessages)
  - [GET /v1/projects/{pid}/messages](#get-v1projectspidmessages)
  - [GET /v1/projects/{pid}/messages/{mid}](#get-v1projectspidmessagesmid)
  - [POST /v1/projects/{pid}/messages/stream (SSE)](#post-v1projectspidmessagesstream-sse)
- [Edits & git](#edits--git)
  - [GET /v1/projects/{pid}/edits](#get-v1projectspidedits)
  - [GET /v1/projects/{pid}/git/files](#get-v1projectspidgitfiles)
  - [GET /v1/projects/{pid}/git/file](#get-v1projectspidgitfile)
  - [GET /v1/projects/{pid}/git/diff](#get-v1projectspidgitdiff)
- [Files](#files)
  - [POST /v1/files/upload-url](#post-v1filesupload-url)
- [Database](#database)
  - [GET /v1/projects/{pid}/database](#get-v1projectspiddatabase)
  - [POST /v1/projects/{pid}/database/enable](#post-v1projectspiddatabaseenable)
  - [POST /v1/projects/{pid}/database/query](#post-v1projectspiddatabasequery)
  - [GET /v1/projects/{pid}/database/connection-info](#get-v1projectspiddatabaseconnection-info)
- [Deployments](#deployments)
  - [POST /v1/projects/{pid}/deployments](#post-v1projectspiddeployments)
- [Analytics](#analytics)
  - [GET /v1/projects/{pid}/analytics](#get-v1projectspidanalytics)
  - [GET /v1/projects/{pid}/analytics/trend](#get-v1projectspidanalyticstrend)
- [Remix](#remix)
  - [POST /projects/{sourceProjectId}/remix/init](#post-projectssourceprojectidremixinit)
  - [GET /projects/{sourceProjectId}/remix/progress](#get-projectssourceprojectidremixprogress)
- [MCP & connectors](#mcp--connectors)
  - [GET /v1/workspaces/{wsId}/connectors](#get-v1workspaceswsidconnectors)
  - [POST /v1/workspaces/{wsId}/connectors](#post-v1workspaceswsidconnectors)
  - [DELETE /v1/workspaces/{wsId}/connectors/{connectorId}](#delete-v1workspaceswsidconnectorsconnectorid)
  - [GET /v1/workspaces/{wsId}/available-connectors](#get-v1workspaceswsidavailable-connectors)
  - [GET /v1/workspaces/{wsId}/connectors/standard](#get-v1workspaceswsidconnectorsstandard)
  - [GET /v1/workspaces/{wsId}/connectors/seamless](#get-v1workspaceswsidconnectorsseamless)
  - [GET /v1/workspaces/{wsId}/connectors/mcp](#get-v1workspaceswsidconnectorsmcp)
  - [GET /v1/workspaces/{wsId}/connections](#get-v1workspaceswsidconnections)
- [Developer / experimental](#developer--experimental)
  - [GET /v1/_dev/projects/{pid}/messages/{mid}/traces](#get-v1_devprojectspidmessagesmidtraces)
  - [POST /v1/_dev/projects/{pid}/reviews/replay](#post-v1_devprojectspidreviewsreplay)
- [Internal app surface (`lovable.dev/...`)](#internal-app-surface-lovabledev)

---

## User & workspaces

### `GET /v1/me`

> Identify the current user and the workspaces they have any kind of
> membership in. Cheap; safe for keep-alive checks.

| | |
|---|---|
| **Auth** | required |
| **SDK** | `client.me()` → `MeResponse` |
| **Status** | stable |

**Request**

```http
GET /v1/me HTTP/1.1
Host: api.lovable.dev
Authorization: Bearer eyJhbG…
Accept: application/json
```

**Response 200 — `MeResponse`**

```jsonc
{
  "$schema": "https://api.lovable.dev/GetMeOutputBody.json",
  "id":    "A74qCwaAzShoB9BlXP6yaLQHLsk2",
  "email": "tobias.kub@appfor.de",
  "name":  "alfridus",
  "workspaces": [
    { "id": "vRcruRG7IFrfqnhpLXR6", "name": "Tobi's Lovable", "role": "owner" },
    { "id": "workspace_01jvy7q77zeasr0p9568vfcwvq", "name": "COPPEN", "role": "owner" },
    { "id": "mjgIV612hKza0n2vqJEz", "name": "My Lovable", "role": "collaborator" },
    { "id": "jQ77Ai3JCpbQYcKkggHG", "name": "mick's Lovable", "role": "collaborator" }
  ]
}
```

The `role` field is the string form of the `MemberRole` enum:
`admin | collaborator | invited | member | none | owner | viewer`. Lovable
sometimes returns `member` even for paying owners on legacy plans; do not
make `=== "owner"` checks the only allow-list.

---

### `GET /v1/workspaces`

> Full workspace list with plan, credits, billing window, and feature flags.

| | |
|---|---|
| **Auth** | required |
| **SDK** | `client.listWorkspaces()` → `WorkspaceWithMembership[]` |
| **Status** | stable |

**Response 200 (one workspace shown, fields sorted by topic)**

```jsonc
{
  "$schema": "https://api.lovable.dev/GetWorkspacesOutputBody.json",
  "workspaces": [
    {
      "id": "workspace_01jvy7q77zeasr0p9568vfcwvq",
      "name": "COPPEN",
      "owner_id": "A74qCwaAzShoB9BlXP6yaLQHLsk2",
      "is_personal": false,
      "num_projects": 23,
      "num_seats": 5,
      "default_project_visibility": "private",
      "default_project_publish_visibility": "public",
      "mcp_enabled": true,

      // Plan + billing
      "plan": "pro_1",
      "plan_type": "monthly",
      "plan_scheduled_updated_at": "2026-03-02T19:20:16.442483Z",
      "subscription_status": "active",
      "subscription_currency": "usd",
      "payment_provider": "stripe",
      "billing_period_start_date": "2026-04-02T19:19:11Z",
      "billing_period_end_date":   "2026-05-02T19:19:11Z",

      // Credits — there are FIVE counters that all matter
      "credits_granted": 30,
      "credits_used": 0,
      "daily_credits_limit": 5,
      "daily_credits_used": 0,
      "rollover_credits_limit": 100,
      "rollover_credits_used": 67.6,
      "billing_period_credits_limit": 100,
      "billing_period_credits_used": 0,
      "topup_credits_limit": 0,
      "topup_credits_used": 0,
      "total_credits_used": 2627.6,

      // Misc
      "referral_count": 0,
      "followers_count": 0,
      "created_at": "2025-05-23T09:31:21.83851Z",
      "updated_at": "2026-04-20T02:02:32.147Z"
    }
  ]
}
```

**Credit counters cheat sheet**

| Field | Meaning |
|---|---|
| `daily_credits_*` | Free tier rate limit (e.g. 5/day on `pro_1`). |
| `billing_period_*` | Monthly plan allotment. |
| `rollover_credits_*` | Carry-over from previous periods. |
| `topup_credits_*` | One-time credits from manual purchase. |
| `total_credits_used` | Lifetime usage; never resets. |

The `membership` object on `WorkspaceWithMembership` (per the SDK's
`WorkspaceMembership` type) carries the caller's role and per-project access
overrides. Empty for personal workspaces.

---

### `GET /v1/workspaces/{wsId}`

> Single-workspace flavour of the list endpoint. Returns one
> `WorkspaceWithMembership`. Useful when you already have the id and don't
> want the entire list.

| | |
|---|---|
| **Auth** | required |
| **SDK** | `client.getWorkspace(wsId)` |
| **Status** | stable |

---

### `GET/PUT /v1/workspaces/{wsId}/knowledge`

> The "Workspace knowledge" markdown blob shown in Lovable's settings.
> `GET` returns the current content; `PUT` replaces it. There's no
> append/patch — read first, mutate locally, write back.

| | |
|---|---|
| **Auth** | required (admin or higher) |
| **SDK** | `client.getWorkspaceKnowledge(wsId)`, `client.setWorkspaceKnowledge(wsId, content)` |
| **Status** | stable |

**PUT body**

```json
{ "content": "# Workspace Knowledge\n\nWe always use Tailwind v4..." }
```

**Response 200 (`KnowledgeResponse`)**

```json
{ "content": "...", "updated_at": "2026-04-30T19:32:22.200Z" }
```

`PUT` is destructive. Use `lovagentic knowledge` (browser-backed) if you
want a guarded write that re-reads after save.

---

### `PUT /v1/workspaces/{wsId}/folders/{folderId}/visibility`

> Toggle visibility of a folder inside the workspace dashboard. Bodies that
> we've observed:

```json
{ "visibility": "private" }
```

Response is `{ "ok": true }` or similar. Folders themselves are **only
listable on the internal surface**: `GET /workspaces/{wsId}/folders` (no
`/v1`). The SDK exposes the visibility setter but not the listing — see
[Internal app surface](#internal-app-surface-lovabledev) below.

---

## Workspace memberships (no `/v1`)

These three endpoints are the one place where the "public" SDK does not use
the `/v1` prefix. Treat them as part of the public surface anyway; the SDK
calls them and they are documented in the README.

### `GET /workspaces/{wsId}/memberships`

| | |
|---|---|
| **Auth** | required |
| **SDK** | `client.listWorkspaceMembers(wsId)` |

**Response 200 — `WorkspaceMembershipResponse[]`**

```jsonc
[
  {
    "user_id": "A74qCwaAzShoB9BlXP6yaLQHLsk2",
    "username": "alfridus",
    "display_name": "Tobias Kub",
    "email": "tobias.kub@appfor.de",
    "role": "owner",
    "invited_at": null,
    "joined_at": "2025-05-23T09:31:21.838Z",
    "monthly_credit_limit": null,
    "total_credits_used": 2627.6,
    "total_credits_used_in_billing_period": 78.5,
    "project_access": { "<projectId>": { "access_level": "edit" } }
  }
]
```

### `POST /workspaces/{wsId}/memberships`

> Invite by email. Sends a Lovable invite mail and returns the pending
> membership record.

```json
{ "email": "new.colleague@example.com", "role": "member" }
```

`role` ∈ `admin | collaborator | member | viewer`. Returns the same
`WorkspaceMembershipResponse` shape with `joined_at: null` and
`invited_at: <now>`.

### `DELETE /workspaces/{wsId}/memberships/{userId}`

> Remove a member. Returns 204 No Content. Deleting yourself is forbidden
> (HTTP 400 `cannot_remove_self`).

---

## Projects

### `GET /v1/workspaces/{wsId}/projects`

| | |
|---|---|
| **Auth** | required |
| **SDK** | `client.listProjects(wsId, options?)` |

**Query parameters (all optional)**

| Param | Type | Default | Notes |
|---|---|---|---|
| `limit` | int | `20` | Max 100. |
| `offset` | int | `0` | For pagination. Server also returns `has_more`. |
| `sort_by` | enum | `last_edited_at` | Also: `created_at`, `last_viewed_at`. |
| `sort_order` | enum | `desc` | `asc` or `desc`. |
| `user_id` | string | – | Filter to a specific creator. |
| `viewed_by_me` | bool | – | Implicit `last_viewed_at` filter. |

**Response 200 (one project shown; `total` and `has_more` are top-level)**

```jsonc
{
  "$schema": "https://api.lovable.dev/SearchWorkspaceProjectsResponse.json",
  "total": 23,
  "has_more": true,
  "projects": [
    {
      "id": "86fb9a69-c02c-4d6a-9476-001ebd3983a8",
      "workspace_id": "workspace_01jvy7q77zeasr0p9568vfcwvq",
      "user_id": "dVoVQaaIbJcsqQK1yuJ0IxHOIo13",
      "name": "coppen-kiosk-launchpad",
      "description": "Create a responsive landing page…",
      "tech_stack": "vite_react_shadcn_ts_20250728_minor",
      "visibility": "private",
      "status": "completed",
      "is_published": true,
      "is_deleted": false,
      "url": "https://coppen-kiosk-launchpad.lovable.app",
      "latest_screenshot_url": "https://screenshot2.lovable.dev/…/id-preview-…lovable.app-…png",
      "user_display_name": "Kaan",
      "user_photo_url": "https://lh3.googleusercontent.com/…",
      "is_starred": false,
      "created_by": "dVoVQaaIbJcsqQK1yuJ0IxHOIo13",
      "remix_count": 0,
      "edit_count": 141,
      "trending_score": 0.9655,
      "app_visitors_24h": 2,
      "app_visitors_7d": 17,
      "app_visitors_30d": 245,
      "exclude_from_being_read": false,
      "shared_context_admin_isolated": false,
      "created_at": "2025-10-20T10:18:32.297Z",
      "updated_at": "2026-04-10T15:36:56.504328Z",
      "last_edited_at": "2026-04-10T12:18:07Z",
      "last_viewed_at": "2026-04-10T20:20:55Z"
    }
  ]
}
```

`status` is `in_progress | completed | failed`. `visibility` is
`draft | private | public`. The `url` field is **only set after a
deployment**; it follows `https://<slug>.lovable.app`.

---

### `POST /v1/workspaces/{wsId}/projects`

> **Create a project.** This is the programmatic equivalent of "New
> project" in the dashboard.

| | |
|---|---|
| **Auth** | required |
| **SDK** | `client.createProject(wsId, options)` |

**Request — `CreateProjectOptions`**

```jsonc
{
  "description":      "Landing page for the COPPEN sales tool",   // shown in dashboard
  "initial_message": "Build a landing page with hero + 2 cards…", // first chat turn
  "files": [                                                       // optional images
    { "name": "design.png", "data": "<base64 or upload-url>", "type": "image/png" }
  ],
  "tech_stack": "vite_react_shadcn_ts",  // optional preset id
  "template_id": "tpl_…",                 // optional template
  "library_id":  "lib_…",                 // optional library
  "visibility":  "private",               // draft | private | public
  "name":        "coppen-landing"         // optional slug
}
```

The SDK accepts `FileInput` (Node) or `File` (browser) for attachments and
takes care of the multi-step upload via `/v1/files/upload-url` + presigned
PUT before sending the create call. The actual JSON body Lovable receives
references the resulting URLs, not the bytes.

**Response 200 — `ProjectResponse`** (same shape as `GET /v1/projects/{pid}`).
The new project initially has `status: "in_progress"`. Wait for it via
`client.waitForProjectReady(projectId)` or poll the project endpoint.

---

### `GET /v1/projects/{pid}`

| | |
|---|---|
| **Auth** | required |
| **SDK** | `client.getProject(pid)` |

Returns a slim `ProjectResponse`. **Important**: the wire shape is
intentionally smaller than items returned from the project list — see
[Appendix D](#appendix-d-corrections-from-live-testing) for the actual fields.
If you need aggregate fields like `tech_stack`, `edit_count`, `created_at`,
`last_edited_at`, etc., use `GET /v1/workspaces/{wsId}/projects` and filter
by id. The single-get always carries `latest_commit_sha` and
`latest_screenshot_url`.

**Tip**: `lovagentic`'s `apiBackend.getProjectState(id)` already does this
workaround for you (since v0.3.2). It runs the slim get plus a cached
workspace list and returns a merged object, with non-destructive defaults so
`latest_commit_sha`/`latest_screenshot_url` from the slim call still win.
Pass `{ fast: true }` to opt out of the round-trip when you don't need the
aggregates.

---

### `PUT /v1/projects/{pid}/visibility`

```json
{ "visibility": "public" }
```

`visibility` ∈ `draft | private | public`. Returns
`{ "visibility": "public" }`.

---

### `GET/PUT /v1/projects/{pid}/knowledge`

Same shape as workspace knowledge. The full content is kept on the project,
so prepend the workspace knowledge in your prompts when both are relevant —
Lovable does this automatically server-side, but it's the project-knowledge
field you write to here.

---

## Library & templates

### `GET /v1/workspaces/{wsId}/available-library-projects`
### `GET /v1/workspaces/{wsId}/available-template-projects`

> "Library" projects are the workspace-private set of remixable bases.
> "Template" projects are the public Lovable-curated starters. Both return
> a list with the same fields:

```jsonc
{
  "projects": [
    {
      "id": "tpl_01jx…",
      "name": "todo-app-shadcn",
      "description": "Minimal todo app on Vite + React + shadcn",
      "preview_url": "https://…lovable.app",
      "thumbnail_url": "https://…",
      "is_published": true,
      "tech_stack": "vite_react_shadcn_ts"
    }
  ]
}
```

Use the returned `id` as `template_id` / `library_id` when calling
`POST /v1/workspaces/{wsId}/projects`.

---

## Messages & chat

### `POST /v1/projects/{pid}/messages`

> **Send a chat message / prompt.** Returns immediately with the message id
> while Lovable processes the turn asynchronously. Use
> `client.waitForResponse(pid)` or
> `GET /v1/projects/{pid}/messages/{mid}` to read the AI response.

| | |
|---|---|
| **Auth** | required |
| **SDK** | `client.chat(pid, options)` |

**Request — `ChatMessageOptions`**

```jsonc
{
  "message": "Add a dark-mode toggle to the navbar.",   // required
  "files": [                                              // optional, FileInput[]
    { "name": "screenshot.png", "data": "<bytes>", "type": "image/png" }
  ],
  "mode": "build",            // "build" | "plan"; default: project default
  "continuation": "force",    // ContinuationOverride; rare, for cache control
  "custom_model": {           // optional: route the main agent to your endpoint
    "endpoint":  "https://my-vllm.example.com/v1",
    "api_key":   "…",
    "model_name":"my-org/my-model-id"
  },
  "model": "anthropic/claude-opus-4-7", // optional model id (workspace must allow)
  "image_only_message": false,
  "metadata": {                       // free-form; surfaces in traces
    "source": "lovagentic"
  }
}
```

**Response 200 — real shape**

```jsonc
{
  "$schema":   "https://api.lovable.dev/V1SendMessageOutputBody.json",
  "message_id": "umsg_…",
  "status":     "accepted"
}
```

Only the user-message id is returned. The assistant message id is created
asynchronously — use `client.waitForResponse(pid)` (or poll the project's
latest message) to obtain it. The SDK exposes the same payload with keys
remapped to camelCase (`messageId`, `aiMessageId` is *not* populated until
the assistant message exists).

---

### `GET /v1/projects/{pid}/messages`

| | |
|---|---|
| **Auth** | required |
| **SDK** | `client.listMessages(pid, { limit?, before? })` |

Returns recent project messages newest-first. Use `before` with a message id
from the previous page to paginate backwards through chat history.

**Response 200 — `ListMessagesResponse`**

```jsonc
{
  "messages": [
    {
      "message_id": "msg_…",
      "role": "user" | "assistant" | "system",
      "content": "…",
      "status": "completed",
      "created_at": "…",
      "edit_id": "edit_…" // optional
    }
  ],
  "has_more": true
}
```

---

### `GET /v1/projects/{pid}/messages/{mid}`

| | |
|---|---|
| **Auth** | required |
| **SDK** | `client.getMessage(pid, mid)` |

**Response 200 — `GetMessageResponse`**

```jsonc
{
  "id": "msg_…",
  "project_id": "86fb9a69-…",
  "role": "user" | "assistant" | "system",
  "kind": "message" | "response",
  "status": "pending" | "running" | "completed" | "failed",
  "content": "…",          // markdown text from the assistant
  "files": [],              // attachments echoed back
  "preview_url": "https://…lovable.app",  // present on completed AI responses
  "created_at": "…",
  "completed_at": "…",
  "error": null
}
```

**Polling pattern.** SDK convenience:
`client.waitForMessageCompletion(pid, mid, { pollInterval, timeout, onProgress })`
or `client.waitForResponse(pid)` to wait for the *next* assistant message.

---

### `POST /v1/projects/{pid}/messages/stream` (SSE)

> Server-Sent Events stream that the dashboard uses for live chat updates.
> Same body shape as `POST /messages`. Reads `text/event-stream` with frames
> like:

```
event: message_chunk
data: {"id":"msg_…","delta":"…token text…"}

event: message_done
data: {"id":"msg_…","preview_url":"https://…"}
```

The SDK does **not** expose this directly today (`consumeSSEStream` is
private). Use `chat()` + `waitForResponse()` for the supported pattern.

---

## Edits & git

Lovable maintains a real Git repo per project (you can also connect it to
GitHub). These endpoints expose that history without requiring the GitHub
integration to be set up.

### `GET /v1/projects/{pid}/edits`

| | |
|---|---|
| **Auth** | required |
| **SDK** | `client.listEdits(pid, params?)` |

Optional query params: `limit`, `offset`, `since` (ISO timestamp).

```jsonc
{
  "edits": [
    {
      "id": "edit_…",
      "message_id": "msg_…",         // chat turn that produced this edit
      "ref": "abc123",                // git short sha
      "created_at": "2026-04-30T17:01:22Z",
      "files_changed": 4,
      "lines_added": 42,
      "lines_removed": 3,
      "summary": "Add dark mode toggle to navbar"
    }
  ],
  "has_more": false
}
```

### `GET /v1/projects/{pid}/git/files`

```http
GET /v1/projects/{pid}/git/files?ref=abc123&path=src/&limit=200
```

Returns `{ files: GitFileEntry[], ref }` with each entry being
`{ path, size, binary }` — no directory entries, no sha. The list is
flat across the entire tree at `ref`. Without `path`, lists from repo root.

### `GET /v1/projects/{pid}/git/file`

```http
GET /v1/projects/{pid}/git/file?ref=abc123&path=src/pages/Index.tsx
```

Returns the raw file contents as **text/plain** (not JSON). The SDK exposes
this as `client.readFile(pid, path, ref): Promise<string>`.

### `GET /v1/projects/{pid}/git/diff`

```http
GET /v1/projects/{pid}/git/diff?ref=abc123        # diff vs parent commit
GET /v1/projects/{pid}/git/diff?from=…&to=…        # arbitrary range
GET /v1/projects/{pid}/git/diff?message_id=msg_…   # diff produced by a chat turn
```

**Real wire shape** — top-level uses `diffs` (not `entries`), and entries have
a different field set than the SDK type suggests:

```jsonc
{
  "$schema": "https://api.lovable.dev/V1DiffResponse.json",
  "diffs": [
    {
      "action":    "edit",
      "file_path": "src/routes/index.tsx",
      "file_type": "tsx",
      "is_image":  false,
      "hunks": [
        {
          "oldStart": 13, "oldCount": 9,
          "newStart": 13, "newCount": 14,
          "lines": [
            { "type": "context", "content": "      }}" },
            { "type": "remove",  "content": "      <h1 …>" },
            { "type": "add",     "content": "      <div …>" }
          ]
        }
      ]
    }
  ]
}
```

Supported query parameters: `?sha=<commit_sha>`, `?message_id=<id>`,
`?latest=true`. **Not** supported: `?from=<sha>&to=<sha>`, `?ref=<sha>`.

---

## Files

### `POST /v1/files/upload-url`

> Mint a presigned URL for uploading an attachment that will be referenced
> from a follow-up `chat()` or `createProject()`.

```json
{ "filename": "design.png", "content_type": "image/png", "size": 482113 }
```

**Response — `FileUploadUrlResponse`**

```jsonc
{
  "upload_url": "https://lovable-uploads.s3.eu-north-1.amazonaws.com/…?X-Amz-Signature=…",
  "method": "PUT",
  "headers": { "content-type": "image/png" },
  "file_url": "https://lovable-uploads.s3.eu-north-1.amazonaws.com/<key>",
  "expires_in": 3600
}
```

Then `PUT` the bytes to `upload_url` with the listed headers, and pass
`file_url` back to Lovable. The SDK does this transparently when you give
it a `FileInput`.

---

## Database

Each Lovable project can have its own managed Postgres-compatible database
("Lovable Cloud"). These endpoints provision and query it. Available only
on plans that include backend hosting.

### `GET /v1/projects/{pid}/database`

**Real wire shape** depends on whether the project DB is enabled:

```jsonc
// When the project does NOT have a Lovable Cloud database
{
  "$schema": "https://api.lovable.dev/V1GetDatabaseStatusOutputBody.json",
  "enabled": false
}

// When the project DOES have one
{
  "$schema": "https://api.lovable.dev/V1GetDatabaseStatusOutputBody.json",
  "enabled": true,
  "stack":   "supabase"
}
```

`stack` is only set when `enabled: true` and identifies the DB engine
Lovable provisioned. The only value we have observed in production is
`"supabase"` (sampled across 55 projects, 4 workspaces, 2026-04-30).

When `enabled: true`, call `/database/connection-info` for credentials and
`/database/query` to introspect tables. The richer shape (`status`,
`region`, `size_bytes`, `tables`) shown in earlier drafts of these docs
reflects the SDK type, not the live wire response — those fields are not
returned by the public API today.

### `POST /v1/projects/{pid}/database/enable`

Empty body. Returns:

```jsonc
{ "status": "provisioning", "estimated_seconds": 60 }
```

Idempotent: a second call against an enabled DB returns
`{ "status": "active" }` without re-provisioning.

### `POST /v1/projects/{pid}/database/query`

```json
{ "sql": "select count(*) from users" }
```

**Response — `DatabaseQueryResult`**

```jsonc
{
  "columns": ["count"],
  "rows": [[42]],
  "row_count": 1,
  "duration_ms": 7
}
```

Read/write SQL is supported. There is no parameter-binding interface; quote
your inputs server-side or build the SQL safely client-side.

### `GET /v1/projects/{pid}/database/connection-info`

```jsonc
{
  "host": "ep-…-eu-central-1.aws.lovable-cloud.dev",
  "port": 5432,
  "database": "lovable",
  "username": "lovable_…",
  "password": "lovbe_…",
  "ssl_required": true,
  "connection_string": "postgres://lovable_…:lovbe_…@ep-…/lovable?sslmode=require"
}
```

Treat the response like a vault entry. Lovable rotates credentials when you
press "Reset" in the UI; there's no rotate endpoint on the API yet.

---

## Deployments

### `POST /v1/projects/{pid}/deployments`

> **Publish a project.** Equivalent of clicking "Publish" in the dashboard.
> Returns immediately with a deployment id while the deploy runs
> asynchronously.

| | |
|---|---|
| **Auth** | required |
| **SDK** | `client.publish(pid, { name? })` |

**Request body**

```jsonc
{ "name": "coppen-kiosk-launchpad" }   // optional custom slug
```

If `name` is omitted, Lovable picks a slug derived from the project name.
Slug must be DNS-safe (lowercase letters, digits, hyphens).

**Response 200 — `DeploymentResponse`**

```jsonc
{
  "deployment_id": "dep_…",
  "status": "queued" | "in_progress" | "succeeded" | "failed",
  "url": null,           // becomes "https://<slug>.lovable.app" once succeeded
  "started_at": "…"
}
```

Wait for completion with `client.waitForProjectPublished(pid)`; it polls
`GET /v1/projects/{pid}` and returns once `is_published: true` and `url` is
set.

---

## Analytics

> Plausible-style page-view analytics for **published** projects. Both
> endpoints 404 on draft / unpublished projects.

### `GET /v1/projects/{pid}/analytics`

```http
GET /v1/projects/{pid}/analytics?start_date=2026-04-01&end_date=2026-04-30&granularity=day
```

`granularity` ∈ `hour | day | week | month`.

**Response — `ProjectAnalyticsResponse`**

```jsonc
{
  "summary": {
    "visitors": 245,
    "pageviews": 612,
    "bounce_rate": 0.42,
    "avg_visit_duration_seconds": 84
  },
  "time_series": {
    "metric": "visitors",
    "granularity": "day",
    "points": [
      { "ts": "2026-04-01", "value": 12 },
      { "ts": "2026-04-02", "value": 8 }
    ]
  },
  "top_pages": {
    "metric": "pageviews",
    "items": [
      { "label": "/",       "value": 410 },
      { "label": "/pricing", "value": 142 }
    ]
  },
  "top_sources": {
    "metric": "visitors",
    "items": [
      { "label": "google.com", "value": 92 },
      { "label": "Direct",     "value": 51 }
    ]
  },
  "top_devices":   { /* same shape */ },
  "top_countries": { /* same shape */ }
}
```

### `GET /v1/projects/{pid}/analytics/trend`

> Realtime-ish 30-minute trend used by the dashboard sparkline.

```jsonc
{
  "current_visitors": 4,
  "trend_30min": [
    { "ts": "2026-04-30T19:00:00Z", "value": 0 },
    { "ts": "2026-04-30T19:01:00Z", "value": 1 }
  ]
}
```

---

## Remix

Remixing forks an existing project. The interesting bit is that the source
project endpoint owns the job lifecycle, even though the result is a brand
new project under the *target* workspace.

### `POST /projects/{sourceProjectId}/remix/init`

> Note the missing `/v1` prefix.

```jsonc
{
  "workspace_id": "workspace_…",        // target workspace
  "message_id": "msg_…",                 // optional snapshot point
  "remix_mode": "before",                // "before" | "including"
  "include_history": true,
  "include_custom_knowledge": true,
  "skip_initial_remix_message": false,
  "skip_integrations": false,
  "initial_message": "Add dark mode"     // optional first chat turn
}
```

**Response — `RemixInitResponse`**

```jsonc
{ "job_id": "job_…" }
```

### `GET /projects/{sourceProjectId}/remix/progress?job_id=…`

Poll until `status` is `completed` or `error`.

```jsonc
{
  "status": "preparing" | "running" | "completed" | "error" | "unknown",
  "step":  { "code": "creating_new_project", "message": "Creating project…" },
  "project_id": "abc-…"   // only present when status == "completed"
}
```

The SDK wraps this loop in `client.waitForRemix(sourceProjectId, jobId)`.

---

## MCP & connectors

Lovable exposes installed workspace connectors plus catalogs:

1. **Installed connectors** - workspace-level integrations, including
   bring-your-own MCP servers.
2. **Available connectors** - connector templates that Lovable can install.
3. **Standard connectors** - first-party OAuth-style integrations.
4. **Seamless connectors** - integrations Lovable can configure from intent.
5. **MCP connectors** - MCP-capable catalog entries and custom MCP state.

Plus **connections**: authenticated accounts attached to a connector, for
example one Slack workspace.

SDK 0.1.7 replaced the older `mcp-servers` and `mcp-catalog` methods with
general `connectors` and `available-connectors` methods. `lovagentic` keeps
legacy CLI aliases for compatibility, but the backend calls the new SDK names.

### `GET /v1/workspaces/{wsId}/connectors`

```jsonc
{
  "connectors": [
    {
      "id": "conn_…",
      "name": "Internal Notion",
      "url": "https://notion-mcp.example.com",
      "auth_type": "none" | "bearer_token",
      "connector_id": "custom-mcp",
      "is_connected": true
    }
  ]
}
```

### `POST /v1/workspaces/{wsId}/connectors`

```jsonc
{
  "name": "Internal Notion",
  "url": "https://notion-mcp.example.com",
  "auth_type": "none" | "bearer_token",
  "connector_id": "custom-mcp",  // optional catalog/template id
  "token": "..."                 // only with auth_type == "bearer_token"
}
```

Returns the created `ConnectorResponse`. The server URL is tested before the
connector is saved.

### `DELETE /v1/workspaces/{wsId}/connectors/{connectorId}`

Returns `{ "success": true }`.

### `GET /v1/workspaces/{wsId}/available-connectors`

```jsonc
{
  "catalog": [
    {
      "id": "linear",
      "display_name": "Linear",
      "summary": "Issue tracking",
      "category": "Productivity",
      "requires_custom_url": false,
      "documentation_url": "https://..."
    }
  ]
}
```

### `GET /v1/workspaces/{wsId}/connectors/standard`

```jsonc
{
  "connectors": [
    {
      "id": "stripe",
      "display_name": "Stripe",
      "short_description": "Payments",
      "categories": ["payments"],
      "auth_type": "oauth",
      "is_enabled_for_workspace": true,
      "documentation_url": "https://..."
    }
  ]
}
```

### `GET /v1/workspaces/{wsId}/connectors/seamless`

Same shape as standard, without the `auth_type` field.

### `GET /v1/workspaces/{wsId}/connectors/mcp`

```jsonc
{
  "connectors": [
    {
      "id": "linear",
      "display_name": "Linear",
      "summary": "Issue tracking",
      "status": "available",
      "is_enabled_for_workspace": true,
      "is_connected": true,
      "connector_id": "conn_..."
    }
  ],
  "custom_enabled": true
}
```

`custom_enabled: false` means the workspace plan does not allow custom MCP
servers — only catalog ones.

### `GET /v1/workspaces/{wsId}/connections`

```http
GET /v1/workspaces/{wsId}/connections?connector_id=stripe
```

```jsonc
{
  "connections": [
    {
      "id": "conn_…",
      "connector_id": "stripe",
      "account_label": "Acme Inc.",
      "user_id": "A74…",
      "created_at": "…",
      "scopes": ["read_charges", "write_invoices"]
    }
  ]
}
```

---

## Developer / experimental

Routes under `/v1/_dev/...` are intentionally unstable. Lovable uses them
for internal observability tooling. The SDK exposes them under
`client._dev.*`, with the explicit warning that they may break without
notice. Don't build production flows on these.

### `GET /v1/_dev/projects/{pid}/messages/{mid}/traces`

> Pulls the **Braintrust trace tree** for a chat message. Lovable's agent
> uses Braintrust as its eval/trace store; the API surfaces the same span
> data you'd see in their UI.

```http
GET /v1/_dev/projects/{pid}/messages/{mid}/traces?purposes=main_agent,knowledge_rag
```

`purposes` ∈ `main_agent | codebase_rag | knowledge_rag | review`. Multiple
values are comma-separated. When a purpose has multiple spans (e.g.
multi-turn `main_agent`), only the **last** span is returned.

**Response — `MessageTracesResponse`**

```jsonc
{
  "message_id": "msg_…",
  "braintrust_span_id": "spn_…",
  "root_span_id": "spn_root_…",
  "spans": [
    {
      "id": "spn_…",
      "purpose": "main_agent",
      "name": "claude-opus-4-7@build",
      "started_at": "…",
      "duration_ms": 18742,
      "input": { /* prompt context */ },
      "output": { /* assistant content */ },
      "metadata": { "model_id": "anthropic/claude-opus-4-7", "cache_hit": true },
      "children": [ { /* recursive */ } ]
    }
  ]
}
```

### `POST /v1/_dev/projects/{pid}/reviews/replay`

> Re-run the project's reviewer set (`project_success_v3`, `user_sentiment`,
> etc.) against past assistant messages. Requires API-key auth (Bearer
> tokens are rejected here).

```jsonc
{
  "items": [
    { "response_message_id": "msg_…", "reviewer_types": ["project_success_v3"] }
  ],
  "reviewer_types": ["project_success_v3", "user_sentiment"], // global default
  "concurrency": 4
}
```

Response is a `ReplayReviewsResponse` with per-item outcomes; failed items
sit alongside successful ones rather than aborting the batch.

---

## Internal app surface (`lovable.dev/...`)

These are the endpoints the dashboard JS itself consumes. They use the same
Firebase Bearer token, but the SDK does not wrap them and Lovable can
change shape without warning. Use only when the public `/v1` surface does
not cover the feature you need.

| Method | Path | Purpose |
|---:|---|---|
| POST | `/api/auth/session-v2` | Refresh the dashboard's own session cookie. |
| GET  | `/consent/policy` | Current consent banner text + version. |
| GET  | `/surveys/active` | NPS / feature surveys to show in-app. |
| GET  | `/profile/{slug}` | Public profile page data. |
| GET  | `/permissions?workspaceId=<wsId>` | Caller's effective permission map (per workspace). |
| GET  | `/v2/user/projects/starred` | Starred projects across workspaces. |
| GET  | `/v2/user/projects/shared` | Projects shared with the user (any workspace). |
| GET  | `/user/workspace-invitations` | Pending invitations for the user. |
| GET  | `/user/projects/shared` | Legacy shared-projects route. Same shape as v2 minus pagination. |
| GET  | `/workspaces/{wsId}/projects/search?...` | Richer project search than `/v1/.../projects` (server-side text search, faceted filters). |
| GET  | `/workspaces/{wsId}/memberships/search?status=active&limit=...` | Member search with status filters; used by the dashboard's people pane. |
| GET  | `/workspaces/{wsId}/folders` | List folders inside a workspace dashboard. |
| GET  | `/workspaces/{wsId}/registrar-domains/viewer-verification-banner` | Should the registrar-domain banner be shown? |
| GET  | `/workspaces/{wsId}/registrar-domains/campaign-eligibility` | Whether the workspace qualifies for the cheap-domain campaign. |
| GET  | `/workspaces/{wsId}/project-access-requests` | "Request access" inbox at the project level. |
| GET  | `/workspaces/{wsId}/workspace-access-requests` | Same, at the workspace level. |

If you find yourself reaching for these routinely, file a feature request
upstream — they exist on the SDK roadmap.

---

## Appendix A: full TypeScript-style type catalogue

The shapes used by the public API. Adapted from the SDK
`dist/index.d.ts`. Field optionality matches the SDK; the `?` markers are
not always honored on the wire (the API sometimes returns `null` instead of
omitting), so prefer `value ?? fallback` over `value !== undefined`.

```ts
type ProjectVisibility = "draft" | "private" | "public";
type MemberRole = "admin" | "collaborator" | "invited" | "member" | "none" | "owner" | "viewer";
type ProjectStatus = "completed" | "in_progress" | "failed";
type ContinuationOverride = "force" | "fresh_build" | "allow_expired_cache";
type RemixMode = "before" | "including";
type RemixJobStatus = "unknown" | "preparing" | "running" | "completed" | "error";
type RemixJobStep =
  | "starting"
  | "creating_new_project"
  | "restoring_supabase"
  | "copying_history"
  | "preparing_repository"
  | "remixing_integration"
  | "pushing_repository"
  | "finalizing"
  | "completed";
type TracePurpose = "main_agent" | "codebase_rag" | "knowledge_rag" | "review";

interface MeWorkspace { id: string; name: string; role: string; }
interface MeResponse  { id: string; email: string; name: string; workspaces: MeWorkspace[]; }

interface WorkspaceMembership {
  email: string;
  invited_at?: string;
  joined_at?: string;
  monthly_credit_limit: number | null;
  project_access?: Record<string, { access_level?: string }>;
  role: MemberRole;
  user_id: string;
  workspace_id: string;
}

interface WorkspaceWithMembership {
  id: string;
  name: string;
  description?: string;
  image_url?: string;
  owner_id?: string;
  is_personal?: boolean;
  plan?: string;
  plan_type?: string;
  num_projects: number;
  num_seats?: number;
  membership: WorkspaceMembership;
  created_at: string;
  updated_at: string;
  deleted_at?: string;
  credits_granted: number;
  credits_used: number;
  daily_credits_limit: number;
  daily_credits_used: number;
  billing_period_credits_limit: number;
  billing_period_credits_used: number;
  billing_period_start_date?: string;
  billing_period_end_date?: string;
  rollover_credits_limit: number;
  rollover_credits_used: number;
  topup_credits_limit: number;
  topup_credits_used: number;
  total_credits_used: number;
  subscription_status?: "active" | "canceled" | "incomplete_expired" | "incomplete" | "past_due" | "paused" | "trialing" | "unpaid";
  referral_code?: string;
  short_referral_code?: string;
  referral_count: number;
  followers_count: number;
  default_project_visibility?: ProjectVisibility;
  default_project_publish_visibility?: "private" | "public";
  mcp_enabled?: boolean;
}

interface ProjectResponse {
  id: string;
  workspace_id: string;
  user_id: string;
  name: string;
  description?: string;
  tech_stack?: string;
  visibility: ProjectVisibility;
  status: ProjectStatus;
  is_published: boolean;
  is_deleted: boolean;
  url?: string | null;
  latest_screenshot_url?: string | null;
  created_at: string;
  updated_at: string;
  last_edited_at?: string;
  last_viewed_at?: string;
  edit_count?: number;
  user_display_name?: string;
  user_photo_url?: string;
  is_starred?: boolean;
  remix_count?: number;
  trending_score?: number;
  app_visitors_24h?: number;
  app_visitors_7d?: number;
  app_visitors_30d?: number;
}

interface CreateProjectOptions {
  description?: string;
  initial_message?: string;
  files?: FileInput[] | File[];
  tech_stack?: string;
  template_id?: string;
  library_id?: string;
  visibility?: ProjectVisibility;
  name?: string;
}

interface FileInput { name: string; data: Blob | ArrayBuffer | Uint8Array; type: string; }

interface ChatMessageOptions {
  message: string;
  files?: FileInput[] | File[];
  mode?: "build" | "plan";
  continuation?: ContinuationOverride;
  custom_model?: CustomModelConfig;
  model?: string;
  image_only_message?: boolean;
  metadata?: Record<string, unknown>;
}

interface CustomModelConfig { endpoint: string; api_key: string; model_name: string; }

interface SendMessageResponse { message_id: string; ai_message_id: string; }

interface GetMessageResponse {
  id: string;
  project_id: string;
  role: "user" | "assistant" | "system";
  kind: "message" | "response";
  status: "pending" | "running" | "completed" | "failed";
  content: string;
  files: FileInput[];
  preview_url?: string | null;
  created_at: string;
  completed_at?: string | null;
  error?: string | null;
}

interface MessageSummary {
  message_id: string;
  role: string;
  content: string;
  status: string;
  created_at: string;
  edit_id?: string;
}

interface ListMessagesResponse {
  messages: MessageSummary[];
  has_more: boolean;
}

interface DeploymentResponse {
  deployment_id: string;
  status: "queued" | "in_progress" | "succeeded" | "failed";
  url?: string | null;
  started_at: string;
}

interface DiffLine { kind: "context" | "added" | "removed"; text: string; }
interface DiffHunk { header: string; old_start: number; old_lines: number; new_start: number; new_lines: number; lines: DiffLine[]; }
interface DiffEntry { path: string; old_path: string | null; kind: "modified" | "added" | "deleted" | "renamed"; lines_added: number; lines_removed: number; hunks: DiffHunk[]; }
interface GitDiffResponse { from_ref: string; to_ref: string; entries: DiffEntry[]; }

interface KnowledgeResponse  { content: string; updated_at: string; }
interface FileUploadUrlResponse {
  upload_url: string;
  method: "PUT";
  headers: Record<string, string>;
  file_url: string;
  expires_in: number;
}

// Real wire shape (verified 2026-04-30):
//   { enabled: false }
//   { enabled: true, stack: "supabase" }
// The SDK's typed `DatabaseStatus` adds is_enabled/status/region/size_bytes/tables,
// but those fields are not returned by api.lovable.dev today.
interface DatabaseStatus { enabled: boolean; stack?: "supabase" | string; }
interface DatabaseQueryResult { columns: string[]; rows: unknown[][]; row_count: number; duration_ms: number; }
interface DatabaseConnectionInfo {
  host: string;
  port: number;
  database: string;
  username: string;
  password: string;
  ssl_required: boolean;
  connection_string: string;
}

interface ProjectAnalyticsResponse { /* see Analytics section above */ }
interface ProjectAnalyticsTrendResponse { current_visitors: number; trend_30min: { ts: string; value: number }[]; }

interface ConnectorResponse {
  id: string;
  name: string;
  url?: string;
  auth_type: string;
  connector_id?: string;
  is_connected: boolean;
}

interface AvailableConnectorEntry {
  id: string;
  display_name: string;
  summary: string;
  category: string;
  requires_custom_url?: boolean;
  documentation_url?: string;
}

interface AddConnectorBody {
  name: string;
  url: string;
  auth_type: "none" | "bearer_token";
  connector_id?: string;
  token?: string;
}

interface RemixProjectOptions {
  workspaceId: string;
  messageId?: string;
  remixMode?: RemixMode;
  includeHistory?: boolean;
  includeCustomKnowledge?: boolean;
  initialMessage?: string;
  skipInitialRemixMessage?: boolean;
  skipIntegrations?: boolean;
}

interface TraceSpan {
  id: string;
  purpose: TracePurpose;
  name: string;
  started_at: string;
  duration_ms: number;
  input?: unknown;
  output?: unknown;
  metadata?: Record<string, unknown>;
  children?: TraceSpan[];
}

interface MessageTracesResponse { message_id: string; braintrust_span_id: string; root_span_id: string; spans: TraceSpan[]; }
```

---

## Appendix B: end-to-end recipes

### B.1 Send a prompt and wait for the AI response

```ts
import { LovableClient } from "@lovable.dev/sdk";

const client = new LovableClient({ bearerToken: process.env.LOVABLE_BEARER_TOKEN! });
const { ai_message_id } = await client.chat(projectId, { message: "Add a footer." });
const completion = await client.waitForMessageCompletion(projectId, ai_message_id, {
  pollInterval: 1500,
  timeout: 5 * 60 * 1000,
  onProgress: (status) => console.log("turn:", status),
});
console.log("Preview URL:", completion.preview_url);
```

### B.2 Pure curl: send a prompt, poll for completion

```bash
source ~/.lovagentic/lovable.env
PID=86fb9a69-c02c-4d6a-9476-001ebd3983a8
RESP=$(curl -sX POST \
  -H "Authorization: Bearer $LOVABLE_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"message":"Add a footer."}' \
  "https://api.lovable.dev/v1/projects/$PID/messages")
MID=$(echo "$RESP" | jq -r .ai_message_id)

while :; do
  STATUS=$(curl -s -H "Authorization: Bearer $LOVABLE_BEARER_TOKEN" \
    "https://api.lovable.dev/v1/projects/$PID/messages/$MID" | jq -r .status)
  echo "$(date +%T)  $STATUS"
  [[ "$STATUS" == "completed" || "$STATUS" == "failed" ]] && break
  sleep 2
done
```

### B.3 Snapshot a project (read-only)

```bash
lovagentic snapshot https://lovable.dev/projects/$PID --json > snapshot.json
```

…or directly via API:

```bash
curl -s -H "Authorization: Bearer $LOVABLE_BEARER_TOKEN" \
  "https://api.lovable.dev/v1/projects/$PID" > project.json
curl -s -H "Authorization: Bearer $LOVABLE_BEARER_TOKEN" \
  "https://api.lovable.dev/v1/projects/$PID/git/files?ref=HEAD" > files.json
curl -s -H "Authorization: Bearer $LOVABLE_BEARER_TOKEN" \
  "https://api.lovable.dev/v1/projects/$PID/edits?limit=10" > edits.json
```

### B.4 Publish + verify

```bash
DEP=$(curl -sX POST \
  -H "Authorization: Bearer $LOVABLE_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}' \
  "https://api.lovable.dev/v1/projects/$PID/deployments")
DEP_ID=$(echo "$DEP" | jq -r .deployment_id)

while :; do
  J=$(curl -s -H "Authorization: Bearer $LOVABLE_BEARER_TOKEN" \
       "https://api.lovable.dev/v1/projects/$PID")
  PUB=$(echo "$J" | jq -r .is_published)
  URL=$(echo "$J" | jq -r .url)
  [[ "$PUB" == "true" && "$URL" != "null" ]] && { echo "Live: $URL"; break; }
  sleep 3
done
```

### B.5 Run SQL against the project DB

```bash
curl -sX POST \
  -H "Authorization: Bearer $LOVABLE_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"sql":"select count(*) from public.users;"}' \
  "https://api.lovable.dev/v1/projects/$PID/database/query" | jq
```

### B.6 Remix at a checkpoint

```ts
const jobId = await client.remixProject(sourceProjectId, {
  workspaceId: targetWsId,
  messageId: lastGoodMessageId,
  remixMode: "before",
  includeHistory: true,
  includeCustomKnowledge: true,
});
const { projectId } = await client.waitForRemix(sourceProjectId, jobId, {
  pollInterval: 2000,
  onProgress: (status, step) => console.log(status, step),
});
console.log("New project:", projectId);
```

---

## Appendix C: undocumented quirks worth knowing

- **`workspaces[].role` shape mismatch.** `MeResponse.workspaces[].role` is
  typed as a free-form `string`, but in production it always matches
  `MemberRole`. Treat as the enum.
- **404 vs 403 on private projects.** Visibility-private projects return
  `404` (not `403`) to non-members. Don't try to distinguish "doesn't
  exist" vs "no access" from the response code alone.
- **Slug uniqueness across workspaces.** Two different workspaces cannot
  publish under the same `lovable.app` slug. If your `name` is taken,
  `POST /deployments` returns `409 conflict`.
- **Rate limits.** No documented limits, but observed soft limits at
  ~30 req/s per token. Bursts above that get `429 Retry-After: <seconds>`.
- **Streaming endpoint timeouts.** `/messages/stream` connections idle out
  at ~60s when the model is thinking; reconnect transparently.
- **Knowledge "diffs".** There is no diff endpoint for knowledge changes —
  Lovable just stores the latest revision. Snapshot before mutating if you
  need rollback.
- **Custom connector URLs are checked at install time only.** A subsequent
  network failure does not deactivate the connector; it just produces tool
  errors in the agent's traces.
- **SDK 0.1.8 removed `getDatabaseConnectionInfo()`.** The HTTP endpoint is
  still documented here; `lovagentic` calls it directly as a compatibility
  fallback when that SDK helper is absent.
- **`/v1/_dev/...` endpoints require an API key.** A Firebase Bearer token
  is rejected with `403 dev_api_key_required`.

---

_Last verified against SDK 0.1.8: 2026-05-20._

---

## Appendix D: corrections from live testing

The initial draft of this reference was assembled from `@lovable.dev/sdk@0.1.5`'s
`dist/index.d.ts`. A full live recon against `api.lovable.dev` revealed several
places where the wire shape diverges from the SDK types or from the README.
When they conflict, **trust the wire shape below**.

### `GET /v1/projects/{pid}` returns a slimmer `ProjectResponse`

The single-project read does not include the aggregate fields surfaced in the
list response. The real wire shape is:

```jsonc
{
  "$schema": "https://api.lovable.dev/V1ProjectResponse.json",
  "id":            "86fb9a69-…",
  "workspace_id":  "workspace_…",
  "display_name":  "Agent Smoke Check",
  "description":   "…",
  "status":        "completed",
  "visibility":    "private",
  "is_published":  false,
  "latest_commit_sha":      "54ea9557…",
  "latest_screenshot_url":  "https://screenshot2.lovable.dev/…"
}
```

Fields like `tech_stack`, `edit_count`, `created_at`, `updated_at`,
`last_edited_at`, `last_viewed_at`, `user_*`, `app_visitors_*`, and
`trending_score` exist **only on items in the project list response**, not on
the single-project read. If you need them, call
`GET /v1/workspaces/{wsId}/projects` and filter by `id` instead.

### `GET /v1/projects/{pid}/edits` items are minimal

Real item shape (no diff metadata):

```jsonc
{
  "id":             "edt-…",
  "type":           "ai_update",
  "commit_sha":     "e7b885e4…",
  "commit_message": "Showed \"lovagentic API works ✅",
  "status":         "completed",
  "created_at":     "2026-04-30T20:25:56Z"
}
```

There are **no** `summary`, `files_changed`, `lines_added`, or `lines_removed`
fields. Use `GET /v1/projects/{pid}/git/diff?sha=<commit_sha>` to inspect what
an edit actually changed.

### `GET /v1/projects/{pid}/git/files` is flat and file-only

Real item shape:

```jsonc
{ "path": ".gitignore", "size": 334, "binary": false }
```

There is no `type`/`kind` field and no directory entries — the response is a
flat list of files at the requested ref. Top-level keys are
`{ "$schema", "files", "ref" }`.

### `GET /v1/projects/{pid}/git/diff` real shape

Query parameters that work in production:

* `?sha=<commit_sha>` — diff between the commit and its parent.
* `?message_id=<message_id>` — diff produced by a specific chat turn.
* `?latest=true` — latest commit's diff.

`?from=<sha>&to=<sha>` and `?ref=<sha>` are **not** supported and currently
respond with an error envelope `{ type, message, details }`.

Response top-level uses `diffs`, not `entries`:

```jsonc
{
  "$schema": "https://api.lovable.dev/V1DiffResponse.json",
  "diffs": [
    {
      "action":    "edit" | "add" | "delete" | "rename",
      "file_path": "src/routes/index.tsx",
      "file_type": "tsx",
      "is_image":  false,
      "hunks": [
        {
          "oldStart": 13, "oldCount": 9,
          "newStart": 13, "newCount": 14,
          "lines": [
            { "type": "context", "content": "      }}" },
            { "type": "remove",  "content": "      <h1 …>" },
            { "type": "add",     "content": "      <div …>" }
          ]
        }
      ]
    }
  ]
}
```

Note: hunk fields are camelCase (`oldStart`, `newStart`), and lines use
`{ type, content }`, not `{ kind, text }`.

### `GET /v1/projects/{pid}/database` real shape

```jsonc
// disabled
{ "$schema": "…", "enabled": false }
// enabled
{ "$schema": "…", "enabled": true, "stack": "supabase" }
```

Not `is_enabled`/`status`/`region`/`size_bytes`. The `stack` field is only
present when `enabled: true`. We sampled 55 projects across 4 workspaces on
2026-04-30 and the only `stack` value observed was `"supabase"` — there is
likely a single supported stack today. Run
`GET /v1/projects/{pid}/database/connection-info` for credentials and the
`/database/query` endpoint to introspect tables.

### `GET /v1/workspaces/{wsId}` wraps the workspace

Unlike the `GET /v1/workspaces` list endpoint, the single-workspace read wraps
the object and adds the caller's membership row:

```jsonc
{
  "$schema": "https://api.lovable.dev/GetUserWorkspaceBody.json",
  "workspace": { /* WorkspaceWithMembership without the membership field */ },
  "current_member": {
    "user_id":      "A74…",
    "username":     "alfridus",
    "role":         "owner",
    "email":        "…",
    "display_name": "Tobi",
    "invited_at":   "…",
    "joined_at":    "…"
  }
}
```

The SDK's `client.getWorkspace()` returns the unwrapped `WorkspaceWithMembership`
for compatibility, so prefer the SDK if you do not need the wrapper.

### `POST /v1/projects/{pid}/messages` response

Real response is async-style:

```jsonc
{
  "$schema": "https://api.lovable.dev/V1SendMessageOutputBody.json",
  "message_id": "umsg_…",
  "status":     "accepted"
}
```

The SDK's `client.chat()` returns this shape with the keys remapped to
`messageId`. The previously documented `ai_message_id` field does not appear
in the `POST /messages` response — you receive only the user-message id.
Poll `GET /v1/projects/{pid}/messages/{mid}` (or `client.waitForResponse()`)
to observe the assistant message id once Lovable creates it.

### `GET /v1/projects/{pid}/messages` is **not** supported

There is no list endpoint for chat messages. The route returns HTTP 405. To
inspect an individual message, call
`GET /v1/projects/{pid}/messages/{message_id}`. The SDK exposes this as
`client.getMessage()`.

### `PUT /v1/projects/{pid}/visibility` is plan-gated

Flipping a personal project to `draft` fails with HTTP 402-style error:

```
{ "type": "forbidden",
  "message": "Personal projects require a Business or Enterprise plan." }
```

Personal/Pro plans can flip between `private` and `public`, but `draft` is
locked to higher tiers. There is also no `DELETE /v1/projects/{pid}` endpoint
at all — deleting a project is currently UI-only.

### Auth caveats

* `/v1/_dev/...` endpoints reject Bearer tokens with HTTP 403
  `dev_api_key_required`. They require a `Lovable-API-Key: lov_…` credential.
* `Lovable-API-Key:` is **not** accepted on the internal
  `https://lovable.dev/...` surface; use a Bearer there.

_If you find further wire-vs-doc drift, please file an issue against
[`Alfridus1/lovagentic`](https://github.com/Alfridus1/lovagentic/issues). The
docs in this repo are derived from live recon, not from a stable upstream
schema._
