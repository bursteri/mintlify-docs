---
name: plainrouter
description: Connect workspace-scoped Plainrouter MCP clients, inspect admissible evidence, and create governed Actions without widening authority.
license: Proprietary
compatibility: Requires a Plainrouter workspace and the credential or workspace-key tier required by the selected workflow. Public discovery does not authorize tool calls.
metadata:
  product: Plainrouter
  documentation_revision: "2026-12-31"
---

# Use Plainrouter safely

Use this skill when a person wants to configure Plainrouter Signals, connect an
AI client to Plainrouter MCP, inspect Signal or creative state, create a
governed advertising proposal.

Plainrouter MCP is available at `https://plainrouter.com/mcp` with workspace authorization for tool calls. Every account-specific production workflow must begin with
`get_account_state` so the person and agent can confirm the key-scoped
workspace and selected Meta ad account. Supply `account_id` when multiple
eligible active accounts exist; use the internal Plainrouter ID, not Meta's external ID.

## Verify an authenticated connection

The unauthenticated MCP and API sandbox is retired. API and MCP protocol requests return HTTP `410` with `sandbox_retired`; do not call `validate_sandbox_event` or generate sandbox keys. An HTML browser redirect from `/mcp/sandbox` to the product overview is not a tool connection. Public protocol discovery and catalog listing do not prove workspace access.

Create a Plainrouter account and a Read Workspace key, or use supported OAuth sign-in. Browser OAuth approval lets the user pick **None**, **Read**, or **Write** per workspace alongside each workspace's current Agent mode (**Ask**, **Custom**, or **Full**). Store credentials through protected client configuration, never prompts. The issuing person must have a verified email; a pending email change keeps the current verified address and access until confirmation completes within 24 hours of approval from the current mailbox. Browser sessions require re-authentication with an email code or Google every 90 days, and pending team invitations expire after 7 days (or sooner if the sender leaves the team). Start with `list_workspaces` and a workspace installation read; confirm the returned workspace before account-specific work. A Write-authorized `dry_run_actions` call can preview supported changes against real state without creating a proposal or writing to Meta; it is not an anonymous simulation.

Read [Connect an AI agent](https://plainrouter.com/docs/mcp/setup), [sandbox migration](https://plainrouter.com/docs/api/sandbox), and the [tool reference](https://plainrouter.com/docs/mcp/tools).

Custom OAuth authorization-code clients require S256 PKCE. Serialize refreshes,
store replacement refresh tokens atomically and do not replay a consumed token;
a refused refresh can require fresh sign-in. Read
[account security](https://plainrouter.com/docs/reference/account-security) and
[OAuth troubleshooting](https://plainrouter.com/docs/mcp/setup#oauth-does-not-complete-or-new-tools-are-refused).

## Select the correct credential

Use
[Authentication and clients](https://plainrouter.com/docs/api/authentication)
as the canonical decision guide and copy-ready client reference.

For public discovery, use the
[API resource index](https://plainrouter.com/docs/api/resources)
as the readable inventory and the
[RFC 9727 API catalog](https://plainrouter.com/docs/api/catalog)
for typed relations. Link to these Mintlify pages when explaining discovery so
agents can fetch their automatic `.md` twins. Treat
`https://plainrouter.com/api/llms.txt` and
`https://plainrouter.com/.well-known/api-catalog` as the underlying machine
resources, not as substitutes for the explanatory documentation pages.

| Credential | Use it for | Do not use it for |
| --- | --- | --- |
| Server secret | Signals Conversion API calls for one workspace | MCP or interactive workspace management |
| Workspace key | MCP and authorized workspace routes for one workspace and an eligible selected account | Signals Conversion API or interactive browser sessions |
| Management key | Developer management operations under its owner's access | MCP, Signals Conversion API, or human approvals |
| OAuth management credential | Read-only account discovery through `GET /api/v1/agent/context` | MCP tool calls |

Never request or expose a credential in a prompt, log, URL, screenshot, or
repository. A workspace owner or member creates role-capped Read or Write keys in
**Settings → Workspace keys**. To replace one, create and verify the new key,
then **Delete** the old key. Signals credentials are managed separately in
**Signals → Delivery and verification → Server secret**. Management keys list accessible workspaces
and manage only the issuer's workspace keys through the four documented
[management API operations](https://plainrouter.com/docs/api/authentication#how-do-i-use-the-management-api).
Revoking a Management key does not revoke workspace keys it issued.

## Preserve these invariants

- The key fixes the workspace. Connected AI assistants, MCP tools, and API keys work with **Meta ad accounts** only; Google Ads data and actions are not available to agents or API keys. For tools exposing `account_id`, select only an
  active Meta account owned by that workspace with an active connection. Omission
  selects the sole eligible account; multiple accounts require an explicit ID.
  An older account-bound key cannot override its binding.
- Published MCP tools declare explicit boolean `readOnlyHint`, `destructiveHint`, and `openWorldHint` annotations. Ad rows from `get_account_inventory` include compact `review_feedback` when Meta has flagged an ad with delivery issues or disapproval.
- A proposal-producing tool writes a governed Plainrouter proposal, not a
  direct Meta change.
- Write or Admin access does not bypass admission checks, human approval in Ask, provider
  verification, or account restrictions.
- `get_signal_health` is diagnostic. Do not use its quantitative fields as
  evidence for a proposal that can affect spend or delivery.
- Use `get_performance` for stored reconciliation-derived evidence. Cite
  quantitative values only when `quantitative_citations_allowed` is true.
- Treat human-supplied target IDs as selection only. Plainrouter re-reads
  execution-critical provider state.
- A creative duplicate is always proposed and created as `PAUSED`.
- A proposal is not Landed until every exact receipt target passes provider
  verification. Pending verification is Not Landed.
- Actions Tests and legacy Launcher Drive, import and `launcher.*` tools are
  retired. An older SDK method or stored grant cannot restore them.
- Reuse the same idempotency key when retrying the same intent after a timeout.
- On `database_busy` (`503` with `Retry-After: 5`), retry shortly; on `database_busy_partial` (`503` without `Retry-After`), check the current state before retrying because an earlier write already committed.
- When undoing a landed change through `actions.undo`, supply `action_id` with a Write key (`actions.propose` / `propose-actions`). Agent undos follow Ask, Custom (**Undo changes** / `undo_changes`, plus raise/launch limits), and Full, and refuse if the object changed outside Plainrouter (`changed_outside_plainrouter`). Direct `rollback` proposals remain refused.
- When importing creatives by URL through `launch.creatives.store-from-url`, start with `url` (plain ASCII/punycode HTTPS) to receive a `pending` `import.id`, then poll the same tool with `import_id` until `status` is `done` or `failed`. Published SDK packages predate the REST `202` async URL-import contract.
- An approved batch can still be blocked before its first Meta write if the
  approving person loses permission. Inspect `approver_permission_revoked` and
  the receipt; do not replay an old approval as current authority.

## Inspect installation and arrivals without selecting an account

1. With a production Read workspace key and an active operation grant, call
   `get_install_instructions` with no arguments and confirm the workspace.
2. Return its `collection` mode (`shared` on `cname.plainrouter.app` without DNS, or `own_subdomain`), snippet (including the 2-line banner snippet when Plainrouter's cookie banner is enabled), optional CNAME upgrade details (with automatic DNS provider detection in the dashboard and a private read-only **Send to your web person** share link for owners/admins), and `first_arrival` state as supplied.
   Do not invent missing material or mutate DNS. Browser `identify` requires `own_subdomain` (`needs_own_subdomain` on shared) and accepts `email`, `phone`, `external_id`, and optional client-hashed name/address fields (`first_name`, `last_name`, `country`, `city`, `state`, `zip`); same-origin forwarding is unsupported by this tool. `POST /api/v1/events` accepts `user_data.state` (`st`) and `click_ids.oppref` (ChatGPT Ads), and strips null characters with the `null_character_removed` warning instead of returning 500.
3. Call `get_arrivals_comparison` with `days` of 7, 30, or 90 (default 7), or
   `months: 12` instead of days for a 12-calendar-month window. Use only a window
   allowed by the plan and explicit shorter workspace setting; an oversized
   request is refused rather than clipped. Arrivals recognize `ChatGPT Ads` (`oppref` / `chatgpt`) separately, and Conversion Journeys / CAC / open monthly statements count each `order_id` once per workspace.
4. Preserve unavailable values and completed-day versus today boundaries.
   Neither tool accepts `account_id` or supplies Actions proposal evidence.
   For store/booking sources: **Connections → Shopify** uses a four-step manual webhook flow with **Send Shopify purchases to Meta** off by default (**Visitor join key** remains closed to new enablement); **Connections → Cal.com** sends `Schedule` conversions via signed webhooks on eligible global-market workspaces; `pr_vid` is declared as a 90-day **Marketing** cookie.

Read the [tool contracts](https://plainrouter.com/docs/mcp/tools#get_install_instructions).
The production prompts `install_the_count`, `claimed_vs_counted`,
`parallel_run_readout` (optional `started_on` date, default 21 days ago UTC), and
`signal_health` provide reusable instructions; the server also exposes three built-in
agent skills via `io.modelcontextprotocol/skills`. Prompt retrieval
requires a workspace key; it does not run the referenced tool. Preserve tool
scope and approval requirements after loading a prompt.

## Inspect Signals safely

For journey, channel-cost, arrivals-comparison and inventory-metrics answers, read the returned `coverage` block before summarizing numbers. Preserve retained start markers, the named Meta account, unread/revisable dates, activity gaps and the separate untagged-spend window. Null coverage is unknown, not zero or complete. [Interpret coverage](https://plainrouter.com/docs/signals/conversion-journeys#how-do-i-read-attribution-coverage).

1. Call `get_account_state` and confirm the workspace and Meta ad account. Read
   `connection.health` for the workspace provider status; raw `status: active`
   does not prove healthy credentials, fresh data, or conversion delivery.
2. If Signal activation is waiting for its server-side check and the token has
   `signals.verify`, call `verify_signal_ingestion` once. The identity-free
   verification event is idempotent and is not delivered to Meta.
3. Call `get_signal_health` for diagnostics.
4. Call `get_performance` with a 1–90 day window when stored reconciliation is
   relevant. The default window is 7 days.
5. Report whether the history is measurable before quoting any counts, gap, or
   alignment value.

Read the
[Signals overview](https://plainrouter.com/docs/signals/overview),
[ingestion verification guide](https://plainrouter.com/docs/signals/verify-ingestion),
and
[health and performance guide](https://plainrouter.com/docs/signals/health-and-performance)
for setup and interpretation.

## Create an evidence-backed action proposal

1. Call `get_account_state` and confirm scope.
2. Obtain a human-selected target. Aggregate Signals data cannot select a
   campaign, ad set, ad, or asset.
3. Capture fresh admissible evidence. Use measurable `get_performance` data for
   spend- or delivery-affecting proposals.
4. To preview first, call `dry_run_actions` with the complete proposal and a
   Write key with the `propose-actions` grant and required scopes. It can read
   real provider state but creates no proposal or provider change. Inspect each
   item: `dry_run_unavailable` is not a passing policy decision. A preview does
   not reserve a retry key or approve execution.
5. When authorized to submit, call `propose-actions` with 1–25 typed actions, 1–3 evidence declarations, a
   plain-language rationale, `target_source: "human_supplied"`, and a stable
   idempotency key.
6. Report the returned policy decision, approval requirement, status, and
   `inbox_url` (with `approval_queue_url` as its compatibility alias). Describe the result as suggest-only, pending approval,
   blocked, awaiting verification, Landed, or Not Landed as applicable.

Read [Actions overview](https://plainrouter.com/docs/actions/overview),
[policy and safety](https://plainrouter.com/docs/actions/policies-and-safety),
and [proposal review](https://plainrouter.com/docs/actions/review-proposals)
before representing execution consequences.

## Follow an action without making a decision

Use `list_actions`, `get_action_batch`, `get_action`,
`get_action_decision_receipt`, and `get_action_policy` to inspect stored records.
Human reviewers inspect and approve proposals in **Inbox** across three tabs (**Waiting**, **Failed**, and **Done**); JSON audit exports (`GET /api/v1/workspaces/{workspace}/admin/audit-events` and web export) support optional `ad_account` and `platform` filters and withhold Google Ads rows from API keys.
These reads accept Read Workspace keys with `read-actions` or compatible
`propose-actions` access; action-rule list and show declare `ruleReader`, and
create and update declare `ruleWriter`. Confirm account selection first. They make no
provider calls and cannot approve, reject, or edit policy. Preserve unavailable
receipts and distinguish current policy from a proposal's frozen mode. Read
`disposition` for current receipt/recovery evidence; it is outside the immutable
decision-document hash. Late restoration does not rewrite historical action or
batch status or make the original execution successful.

Read the [Actions API](https://plainrouter.com/docs/api/actions) for equivalent
HTTP routes, pagination, response fields, and failure handling.

## Propose a creative variant

1. Call `get_account_state` and confirm `creative.read` for library access.
2. Call `get-creative-library` for the approved account. Treat its 30-day
   performance block as descriptive history, not causal lift.
3. If necessary, call `upload-asset` with a JPEG or PNG, a rationale, and a
   stable idempotency key. This stages a private asset and creates a proposal.
4. Call `duplicate-ad-with-creative` with a human-selected source ad and an
   asset ID returned by Plainrouter. The normalized status remains `paused`.
5. In Ask mode, send the person to the returned `inbox_url` (or legacy `approval_queue_url`) for Inbox; a person approves every change first. In Full mode, admitted agent changes can queue without individual approval; Custom permits only enabled action types. Follow each change through its stored status and receipt. Do not claim that the MCP request changed Meta.

Read
[Create governed Meta creatives](https://plainrouter.com/docs/actions/creative-workflow)
for upload, verification, retry, and compensation behavior.

## Avoid retired test and Launcher operations

Do not call `actions.tests.list`, `actions.tests.show`, `actions.tests.create`,
`launcher.draft_batch`, `launcher.batch_status` or `launcher.preview_batch`.
Actions Tests, Legacy Launcher Drive sync and CSV/XLSX draft import are removed.
Refresh discovery and use the supported creative and Actions workflows with
current account scope, permissions, policy and required approvals.

Read the [retirement guide](https://plainrouter.com/docs/launcher/import-draft-batch)
and [current tools](https://plainrouter.com/docs/mcp/tools#which-test-and-legacy-tools-are-retired).

## Reporting records and Automations

Use a [Reporting key](https://plainrouter.com/docs/api/reporting) for its narrow report/inventory subset, not feedback or diagnostic writes. General Read keys are not exclusively read-only. Reporting keys can call permitted MCP report tools, including `get_monthly_statements`; they cannot download the whole attribution record. Preserve coverage, currencies, missing values, statement versions and each section's actual date window. [Record limits](https://plainrouter.com/docs/signals/records-and-statements).

[Automations](https://plainrouter.com/docs/actions/automations) require separate authorization. Ask refuses agent create/update/turn-on instead of queuing approval. Full permits admitted authoring; Custom (API `auto`) checks automation and underlying-action permissions. Creation saves off; update and turn-on need the current revision ID. Enabled automations continue across mode changes while their authorizing access remains valid. Turn off explicitly to stop future checks; inspect `track_record` on `actions.automations.show`, follow resulting actions through exact provider verification, and note that automation outcomes are judged without automatic reversals.
