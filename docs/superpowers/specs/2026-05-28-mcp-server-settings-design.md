# MCP Server Settings UI — Design Spec

**Date**: 2026-05-28
**Branch**: `main`
**Status**: Design approved, implementation pending

---

## 1. Goal

Add a first-class MCP server management flow to the DeerFlow settings UI so users can create, edit, enable, disable, and delete MCP servers without manually editing `extensions_config.json`.

This work targets the existing "工具" settings page, which currently only renders already-known MCP servers and lets the user toggle `enabled`.

## 2. Current state

### 2.1 Frontend

- [`frontend/src/components/workspace/settings/tool-settings-page.tsx`](/Users/yanming/Documents/my/digiwin/deerflow-digiwin/frontend/src/components/workspace/settings/tool-settings-page.tsx) renders a simple list of `config.mcp_servers`
- The page has no empty state, no add button, no edit action, and no delete flow
- [`frontend/src/core/mcp/hooks.ts`](/Users/yanming/Documents/my/digiwin/deerflow-digiwin/frontend/src/core/mcp/hooks.ts) supports:
  - loading MCP config
  - toggling a known server's `enabled` value
- [`frontend/src/core/mcp/types.ts`](/Users/yanming/Documents/my/digiwin/deerflow-digiwin/frontend/src/core/mcp/types.ts) only models `enabled` and `description`, which is too narrow for editing full MCP server config

### 2.2 Backend

- [`backend/app/gateway/routers/mcp.py`](/Users/yanming/Documents/my/digiwin/deerflow-digiwin/backend/app/gateway/routers/mcp.py) already exposes:
  - `GET /api/mcp/config`
  - `PUT /api/mcp/config`
- The `PUT` path already supports full-config writes and preserves masked secrets when round-tripping existing servers
- The backend schema already supports richer fields than the frontend currently exposes:
  - `type`
  - `command`, `args`, `env`
  - `url`, `headers`
  - `oauth`
  - `description`

## 3. User-approved scope

The first version will support:

- add MCP server from the settings page
- edit existing MCP server from the same page
- use one shared dialog for both add and edit
- support `stdio` and `http` in the visual editor
- support full form-based editing for:
  - base fields
  - `args`
  - `env`
  - `headers`
  - OAuth settings
  - extra token params
- support delete
- support sensitive-field handling with:
  - `已设置`
  - `替换`
  - `清空`

The first version will not support:

- visual creation or editing for `sse`
- connectivity test buttons
- MCP marketplace / preset discovery
- tool-level display inside a server card
- JSON textarea editing for complex fields

## 4. UX design

### 4.1 Settings page layout

Upgrade the current tool settings page to a "list + actions" layout aligned with the style of the existing skills settings page.

New page behavior:

- show a top-right primary action button: `添加 MCP 服务器`
- show an empty state when `mcp_servers` is empty
- keep the existing enable/disable switch on each server card
- add per-card actions:
  - `编辑`
  - `删除`
- show transport type as a small badge or inline label on each card

### 4.2 Add/edit dialog

Use a single `MCPServerDialog` for both creation and editing.

Dialog titles:

- add mode: `添加 MCP 服务器`
- edit mode: `编辑 MCP 服务器`

The dialog is split into four sections.

#### A. 基础信息

- server name
- description
- enabled
- transport type (`stdio` or `http`)

#### B. 连接配置

If transport is `stdio`:

- `command`
- `args` as repeatable rows
- `env` as key/value rows

If transport is `http`:

- `url`
- `headers` as key/value rows

#### C. 认证 / 高级设置

Only for `http`.

- OAuth enabled
- grant type
- token URL
- client ID
- client secret
- refresh token
- scope
- audience
- token field
- token type field
- expires-in field
- default token type
- refresh skew seconds
- extra token params as key/value rows

#### D. 危险操作

Only in edit mode.

- destructive delete action

### 4.3 Sensitive field behavior

For fields that the backend masks on read, the dialog must not pretend to know the real value.

For each existing sensitive value:

- show status: `已设置`
- provide explicit actions:
  - `替换`
  - `清空`
- default behavior when untouched: keep current stored value

This applies to:

- `env` values that are secrets
- auth headers such as `Authorization`
- OAuth `client_secret`
- OAuth `refresh_token`

## 5. Data model changes

### 5.1 Frontend MCP types

Expand `frontend/src/core/mcp/types.ts` to model the full editable server payload instead of the current partial shape.

Expected frontend types:

- `MCPConfig`
- `MCPServerConfig`
- `MCPOAuthConfig`
- form-only helper types for:
  - key/value row items
  - sensitive-field mode
  - dialog mode (`create` / `edit`)

### 5.2 Form model

The dialog should not bind directly to the raw API shape for every input.

Use a normalized form state that makes repeatable rows and sensitive states explicit, then convert it to API payload on save.

Examples:

- `args: string[]` in API becomes editable row items in the form
- `env: Record<string, string>` becomes key/value row items plus secret state metadata
- sensitive fields track one of:
  - keep
  - replace
  - clear

## 6. API strategy

### 6.1 Recommended approach

Reuse the existing MCP config API:

- `GET /api/mcp/config`
- `PUT /api/mcp/config`

Do not add create/update/delete-per-server endpoints in the first version.

### 6.2 Save behavior

On save:

1. load current `mcp_servers`
2. merge locally in the frontend
3. submit full `mcp_servers` via `PUT`
4. invalidate the React Query cache
5. close dialog on success

Operations map to the same write path:

- create: add one server to the map
- edit: replace one server entry in the map
- delete: remove one server entry from the map

### 6.3 Why this approach

This is the lowest-risk path because the backend already:

- validates the full MCP payload shape
- preserves masked secrets when round-tripping existing servers
- writes back to `extensions_config.json`

## 7. Validation rules

Frontend validation should be strict enough to block obviously broken submissions, while still letting the backend remain the source of truth.

### 7.1 Common

- `name` is required
- `name` must be unique among all existing servers
- `description` is optional

### 7.2 `stdio`

- `command` is required
- `args` may be empty
- empty `args` rows are discarded before submit
- `env` keys cannot be empty
- duplicate `env` keys are rejected

### 7.3 `http`

- `url` is required
- `url` must be valid `http://` or `https://`
- `headers` keys cannot be empty
- duplicate `headers` keys are rejected

### 7.4 OAuth

If OAuth is enabled:

- `token_url` is required
- `grant_type` is required
- required credential fields depend on the selected grant type

### 7.5 Sensitive fields

The form must never send display placeholders such as `***` as actual new values.

Submit mapping:

- keep -> preserve current stored value
- replace -> send the newly entered value
- clear -> send explicit empty value so the backend clears it

## 8. Component design

Recommended component split:

- `ToolSettingsPage`
  - page layout
  - load state / error state / empty state
  - open/close dialog state
- `MCPServerList`
  - render cards
  - enable/disable
  - edit action
  - delete action
- `MCPServerDialog`
  - add/edit form
  - validation
  - payload assembly
- `DeleteMCPServerDialog`
  - delete confirmation only

Recommended supporting primitives:

- repeatable key/value row editor
- repeatable string row editor
- sensitive input row with `已设置 / 替换 / 清空`

## 9. State management

Keep state local and lightweight.

- React Query remains responsible for remote config loading and cache invalidation
- local component state handles:
  - dialog open/close
  - current mode
  - selected server name
  - delete target
- form state stays inside `MCPServerDialog`

No new global store is needed.

## 10. Error handling

### 10.1 Frontend

- inline field errors for validation failures
- submission-level error area for backend failures
- keep dialog open on failure

### 10.2 Backend-returned failures

Examples:

- duplicate or invalid payload rejected by backend
- masked-value preservation edge cases
- write failure to `extensions_config.json`

These should be surfaced inside the dialog, not only in toast form.

### 10.3 Unsupported transport

If an existing server has `type: sse`:

- show it in the list
- allow enabled toggle to keep working
- editing should show a clear notice that this transport is not supported in the visual editor yet

## 11. Testing scope

### 11.1 Frontend unit tests

- create `stdio` server validation
- create `http` server validation
- duplicate server name rejection
- `args` add/remove/cleanup behavior
- `env` key/value editing
- `headers` key/value editing
- sensitive-field keep/replace/clear mapping
- delete payload removes the server from the outgoing config

### 11.2 Integration-level frontend tests

- list renders newly added server after save
- edit updates existing server fields
- delete removes server and returns to empty state if list becomes empty

### 11.3 Backend

Prefer no protocol changes in this iteration.

If backend adjustments become necessary for better secret UX, add focused tests rather than expanding the API surface.

## 12. Risks

1. The frontend currently models a very small MCP config shape, so the refactor touches both rendering and data typing.
2. Sensitive-field UX can become confusing if keep/replace/clear states are not explicit enough.
3. Full-config overwrite via `PUT` is simple, but the frontend must preserve unrelated servers accurately.
4. Supporting `sse` later will require another editor branch or a broader transport abstraction.

## 13. Out of scope

- `sse` create/edit
- connectivity testing
- automatic MCP package suggestions
- tool schema preview per server
- JSON raw editor
- import/export helpers

## 14. Implementation handoff

When implementation begins, the plan should focus on:

1. expanding frontend MCP types and hooks
2. upgrading the tool settings page to list + actions + empty state
3. building the shared add/edit dialog
4. adding delete flow and sensitive-field UX
5. verifying end-to-end save/edit/delete behavior against the existing `PUT /api/mcp/config` endpoint
