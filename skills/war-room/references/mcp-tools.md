# Kakiyo MCP tool map

Server: `https://api.kakiyo.com/mcp` (OAuth). Every tool needs the `mcp:read` scope; tools that change data **and the Lead Finder search tools** (`find_leads`, `find_more_leads`) also need `mcp:write`. A missing scope comes back as an `insufficient_scope` result: tell the user to reconnect Kakiyo and grant write access. Do not retry.

The live tool list is the contract. If a name here is missing or different, use the live one.

## Which tools you see

The list is tailored to the workspace on every request. Call `get_workspace_context` first: it returns the workspace, the connection (`oauth` = a signed-in person with a `role`; `api_key` = team key, acts as admin, no person) and which features are on.

- A feature switched off for the workspace (for example `campaign_groups`, `lead_radar` monitors, `lead_magnets`, `campaign_actions`, `webhooks`, `integrations`, `sales_navigator_import`, `lead_finder`) hides its tools. Betas (`email_outreach`, `calendar_integrations`, `lead_showcase`) show only for workspaces Kakiyo switched them on for.
- Monitors and Lead Finder need a live trial or paid subscription. Client-workspace tools need an agency workspace; `create_workspace` needs the agency plan.
- `list_manual_linkedin_messages`, `set_linkedin_chat_ownership`, `send_linkedin_message` and `update_queued_linkedin_message` require user OAuth and `unibox` (off by default). War Room may only read the list. Never draft, send, edit, cancel, change ownership or switch modes for a reply. Direct users to Inbox.
- Tools that act as a person (`review_email_draft`, `approve_all_email_drafts`, `update_campaign_email_settings`, `recheck_mailbox_dns`, `update_mailbox_volume`, `update_mailbox_warmup_language`, `create_meeting_type`, `match_booking`) need an OAuth connection, never an API key.
- Many changes need a team owner or admin (team qualification, every monitor change). A `member` gets `forbidden`.
- A tool from an older list that is now hidden answers `feature_unavailable`, `user_required`, `not_an_agency` or `subscription_inactive`. Do not retry; tell the user. Assistants cache the list: in Claude, disconnect and reconnect the Kakiyo connector to see newly enabled tools (otherwise it refreshes by itself after an hour to a day); in Cursor, quit and reopen.
- There are **no delete tools** for the newer features (groups, rules, sources, lead magnets, actions, templates): pause or disable instead, or send the user to the dashboard.

Most tools proxy Kakiyo's REST API and return its JSON body as text. You never see HTTP status codes or headers, only the body (`{ "error": "...", "message": "..." }` on failure). Lead Finder tools return structured results with a `next` field: **follow `next`**.

## Call budget (read this before any batch)

Kakiyo rate-limits each workspace per minute, and the main assistant and every subagent share the same budget:

| Calls | Limit per minute |
|---|---|
| Most reads (`list_*`, `get_*`, `check_dnc`, stats) | 30 |
| Writes (`add_*`, `create_*`, `update_*`, `pause_*`, `resume_*`, `qualify_prospect`, DNC writes) and `search_prospects` | 15 |
| `verify_api_key`, `list_models` | 60 |
| Lead Finder tools | 120 (separate) |

So:

- Run writes **one at a time**, at most ~12 a minute. A batch of 40 pauses takes ~4 minutes; say so.
- Triage from list rows (`status`, `lastMessage`, `paused`) before calling `get_prospect` on each one.
- At most 2 subagents that call Kakiyo heavily should run at the same time.
- A rate-limit error is not a failure: wait (see the error table), then continue the batch where it stopped.

## Ids

| Id | Get it from | Pass it to |
|---|---|---|
| `agentId` (LinkedIn profile) | `list_agents` → `id` | `get_agent`, `update_agent`, `pause_agent`, `resume_agent`, `create_campaign` |
| `campaignId` | `list_campaigns` → `id` | campaign tools, `find_leads`, `get_lead_search`, `add_*`, `list_campaign_prospects` |
| `productId` (an **offering**) | `list_products` or `create_product` → `id` | `update_product`, `create_campaign` |
| `promptId` | `list_prompts` → `id` | `get_prompt`, `update_prompt`, `create_campaign` |
| **conversation id** | the row's top-level `id` in `list_campaign_prospects` / `search_prospects` | `get_prospect`, `pause_prospect`, `resume_prospect`, `qualify_prospect`, `update_prospect_custom_data` (their input is named `prospectId` or `chatId`, but both mean this conversation id) |
| person id | the row's nested `prospect.id` | Matching only: it equals Lead Finder's `prospectId`. Never pass it to the conversation tools |
| `searchId` | `find_leads` | `get_lead_search`, `find_more_leads`, `add_leads_to_campaign` |
| `dncId` | `check_dnc(url)` → `data.entry` (`$id` or `id`) | `remove_dnc` |
| `groupId` | `list_campaign_groups` / `create_campaign_group` → `id` | group tools, `add_prospect`, `add_prospects_batch`, `add_leads_to_campaign`, `create_monitor_rule`, `add_monitor_leads` |
| `leadId` (a person in a group) | `get_group_lead(chatId)` → `lead.leadId` | `set_group_lead_owner`, `stop_group_lead` |
| `ruleId`, `sourceId`, `leadMagnetId`, feed `eventId` | `list_monitor_rules`, `list_monitor_sources`, `list_lead_magnets`, `list_monitor_feed` | monitor tools |
| `actionId` | `list_campaign_actions` / `create_campaign_action` | `update_campaign_action` |
| `templateId` | `list_sequence_templates` (`std_*` = standard) | `save_campaign_sequence`, `update_sequence_template` (team ones only) |
| `messageId` (email draft), `emailChatId` | `list_email_drafts`, `get_conversation_email` | `edit_email_draft`, `review_email_draft`, `update_email_thread` |
| `mailboxId` | `list_mailboxes` → `mailboxes[].id` | `get_mailbox_health`, `recheck_mailbox_dns`, `update_mailbox_volume`, `update_mailbox_warmup_language` |
| `calendarId`, `bookingId` | `list_calendars`, `list_calendar_bookings` | `list_meeting_types`, `create_meeting_type`, `match_booking` |
| `integrationId` + `provider` | `list_crm_integrations` | CRM tools |
| `listId` (import) | `add_prospects_batch`, `add_prospects_round_robin` | `get_import_status` |
| Sales Navigator `sourceId` | `list_sales_navigator_imports` | `continue_sales_navigator_import` |

**Lead Finder lead → its conversation:** after an import, page `list_campaign_prospects({ campaignId })` and match `row.prospect.id === lead.prospectId` (fallback: the same LinkedIn slug, i.e. the part after `/in/`, URL-decoded and lower-cased; stored URLs look like `linkedin.com/in/<slug>`, so never compare whole URLs). Then use `row.id`.

## What each read tool returns

| Tool | Returns | Notes |
|---|---|---|
| `verify_api_key` | `{ status: "success", teamId }` | Read scope only |
| `list_agents` / `get_agent` | `id`, `name`, `status`, `linkedinUrl`, `usage { invitations, invitationsDaily, messages, messagesDaily, nextInvitation, nextMessage, workingHours { days, start, stop, timezone } }`, `alerts [{ type, subType, message, severity }]` | `invitationsDaily` = today's target (picked at random between the configured min and max at the profile's local midnight), `invitations` = sent today. `timezone` is a number of hours from UTC (0 = UTC or unset). `workingHours.days` is 7 digits **starting with Sunday** (`"0:1:1:1:1:1:0"` = Monday-Friday). The configured min/max and the `skipInNetwork` / `invitationsOnly` settings are **not** returned |
| `list_campaigns` | `id`, `name`, `status`, `agent` (profile id), `product` (offering id), `createdAt`, `stats` | `stats` holds all-time counters: `prospects`, `invitationsSent`, `invitationsAccepted`, `alreadyConnected`, `waitingForConnection`, `invalidURL`, `needEmail`, `unreachable`, `noLongerInNetwork`, `blocked`, `initialMessages`, `followUpsSent`, `messagesSent`, `messagesReceived`, `prospectsAnswers`, `qualified`, `closed`, `pendingInvitations`. No prompt id or variables here: use `get_campaign` |
| `get_campaign(campaignId)` | The campaign as the dashboard shows it: agent, offering, Instructions, variables (incl. `goalLink`), `conversationMode`, qualification settings, `interactionContext`, group | |
| `get_campaign_stats(campaignId)` | `stats { prospects, pendingInvitations, prospectsAnswers, messages, qualified, closed, conversionRate, responseRate }` | All-time counters. `pendingInvitations` = people **queued, not yet invited**. Rates are strings (`"12.50%"`) |
| `get_analytics_overview` | Workspace totals | |
| `list_campaign_prospects({ campaignId, status?, isPaused?, hasResponded?, limit?, offset?, cursor? })` | A plain array of rows: `id` (conversation id), `status`, `paused`, `lastMessage` (a **timestamp** of the last message, either side; no text, no author), `prospect { id, name, url, headline, currentCompanyName, currentJobTitle, … }` | **The reliable way to list conversations.** Filters run in the database; rows are ordered by when the conversation was created, newest first. `limit` 1-100 (default 25). **Paging:** no "next" marker reaches you. Pass the **last row's `id` as `cursor`** for the next page, and stop when a page has fewer rows than `limit` (rarely a short page comes early; when an exact count matters, request one more page with the last `id`). (`offset` also works but can skip a row when one is dropped because its profile can't be loaded.) No total count |
| `search_prospects({ query, campaignId? })` | `{ results: [rows with id, prospectId, status, campaign {id, name}, prospect…], total }` | **Use only to look someone up by name (`query`).** Its other filters (`status`, `qualification`, `hasResponded`, `isPaused`, `city`, `country`) are applied after it takes one page of the newest conversations, so they silently miss older ones, and `total` is only that page. A name miss is not proof the person isn't there: pass `campaignId`, or page `list_campaign_prospects` |
| `get_prospect(conversation id)` | `id`, `status`, `paused`, `campaign`, `prospect { …, about }`, `messages` | In `messages`, `role: "user"` = the prospect, `role: "assistant"` = your side (Kakiyo or a human). An assistant message containing `[0null0]` means the AI chose not to reply; it was never sent: ignore it |
| `list_products` | Offerings | |
| `list_prompts` | `id`, `name`, `type` (`Messages` / `Comment`), `model` | No section text |
| `get_prompt(promptId)` | `id`, `name`, `type`, `model`, `followUpEnabled`, `variables` (custom names already on the prompt), `context`, `firstMessage`, `followUps` (or `comment`), `guidelines` (`guidelines.variables` has `mandatory`, `present`, `missingMandatory`, `customAllowed`) | Always read before `update_prompt`, and follow `guidelines` |
| `list_models` | AI models for prompts | |
| `list_dnc` | First 50 DNC entries only (no paging over MCP) | Use `check_dnc(url)` for a specific person |
| `check_dnc(url)` | `{ data: { onList, entry } }` | |
| `get_credits` | `walletVisible`, `initializing`, `balance`, `available`, `reserved`, `included`, `purchased`, `allowance`, `resetsAt`, `creditsNeeded` | See `safety.md` |
| `get_credit_usage({ from?, to?, groupBy? })` | Totals, daily series, groups | ≤ 90 days. `groupBy`: `campaign`, `agent`, `prompt`, `configuration`, `action`, `model` |
| `list_credit_requests` / `get_credit_request` | Detailed AI usage | |
| `list_webhooks` / `list_webhook_events` | Webhooks | Real events: `linkedin.message.sent`, `linkedin.message.received`, `linkedin.invitation.sent`, `linkedin.invitation.accepted`. Ignore other names in tool descriptions |
| `list_workspaces` | Agency client workspaces | Agency workspaces only |
| `get_workspace_context` | Workspace, connection type and role, features on/off | Call first |
| `list_prospects({ campaignId?, status?, limit?, offset? })` | With `campaignId`: the same rows as `list_campaign_prospects`; without: the rows of `search_prospects` | `status` (pending, contacted, replied, qualified, closed) needs `campaignId` and is filtered across the whole campaign |
| `get_campaign_analytics(campaignId)` | One campaign's counters, status and qualification split, daily activity for the last 30 days | |
| `get_campaign_group(groupId)` / `get_group_lead(chatId)` | One group / one person's group record (`{ lead: null }` outside a group) | |
| `preview_campaign_group({ campaignIds, groupId? })` | Whether campaigns can join and how many people they share | Changes nothing |
| `get_campaign_sequence(campaignId)` / `list_sequence_templates` | Draft (`draft.revision`) and published sequence, `executionMode` / templates with their graphs | |
| `list_campaign_actions({ campaignId | groupId })` / `list_conversation_actions(chatId)` | Actions with `webhookPath`; never the signing secret | |
| `get_monitors_overview`, `list_monitor_sources`, `list_monitor_rules({ includeTemplates? })`, `list_monitor_feed({ status?, sourceId?, ruleId?, q?, cursor?, limit? })`, `list_monitor_posts({ sourceId?, from?, to?, isLeadMagnet?, cursor?, limit? })`, `preview_monitor_rule`, `list_lead_magnets`, `list_own_posts` | Monitors | `list_monitor_sources` returns `{ sources, limits }`. `list_monitor_feed` lists people; `list_monitor_posts` lists the watched posts once each, with full `text`, `isLeadMagnet` and `likesCount` / `commentsCount` (stored counts, not live). Defaults: last 30 days, 20 per page (max 50); pass `nextCursor` as `cursor` |
| `list_conversation_tags` | Tags used in the inbox | |
| `list_manual_linkedin_messages({ chatId })` | `conversationMode`, `eligible`, `reason`, `requiresTakeover`, `handedOff`, `canTakeOver`, `canReturnToAutopilot`, `ownershipReason`, `revision`, `historyRevision`, `messageCount`, `items` (last 20 manual sends plus older pending items, including `estimatedFor` and `canManage`) | Use the row's top-level `id` for `chatId`. For full history use `get_prospect`. `canManage` applies only to the user. Never retry `unknown` |
| `list_sales_navigator_imports(campaignId)`, `get_import_status(listId)` | Import progress | |
| `list_mailboxes` (with email credits), `get_campaign_email_settings`, `list_email_drafts`, `get_conversation_email` | Email outreach (beta) | Email Instructions are not exposed |
| `get_mailbox_health` | Email outreach (beta) | Read `warmup.ready`, `reason`, `checkedAt`, `dns`, seven-day `metrics`, `currentLimit` and `maxLimit` under `warmup`. Report `dailyCap` (campaign target), `capToday` (zero until ready), `sentToday` and `rampDay` separately |
| `list_calendars`, `list_meeting_types(calendarId)`, `list_calendar_bookings({ chatId? })` | Calendars (beta). Without `chatId`: unmatched bookings | Share a meeting type by setting it as `variables.goalLink` with `update_campaign` |
| `list_crm_integrations`, `get_crm_integration_status` | HubSpot / Pipedrive | |
| `get_lead_showcase(campaignId)` | Showcase progress (beta) | |
| `get_lead_search({ searchId, campaignId?, waitSeconds?, seenProspectIds?, limit? })` | Outside-search leads (`phase: "searching"`) or import progress (`"importing"`, `"imported"`, `"failed"`) | Waits up to 25 s on the server. Do not add delays |


## Write tools

| Tool | Inputs | Effect |
|---|---|---|
| `find_leads` | `description` (always required, even when paging), `campaignId?`, `searchId?`, `cursor?` (the previous `nextCursor`), `limit?` 1-50, `searchOutside?` | Starts or refines a Lead Finder search. See `lead-finding.md` |
| `find_more_leads` | `searchId` | One more outside round (uses an outside-search slot) |
| `add_leads_to_campaign` | `searchId`, `campaignId` (or `groupId` from `list_campaign_groups` when the workspace has campaign groups; never both), and exactly one of `prospectIds` (preferred) or `count` | Imports Lead Finder leads; with `groupId` each lead goes to one campaign of the group by weight. Skips people the campaign already works and DNC entries. A search can be imported once. **Real outreach** (see `launch.md`) |
| `list_campaign_groups` | — | Campaign groups: `id`, `name`, `paused`, `members: [{ campaignId, name, weight, agentId, status }]`, `stats` (`people`, `contacted`, `connected`, `replied`, `qualified`, `retargeted`, `rescued`, `review`). A group is several campaigns (each on its own LinkedIn profile) sharing one lead pool; inside a group a person has one active conversation |
| `add_prospect` | `campaignId` **or** `groupId`, `linkedinUrl`, `name?`, `customData?` (≤ 3000), `email?`, `company?`, `jobTitle?` | One URL. A DNC match fails at once with `prospect_on_dnc_list`. Otherwise it starts a background import (returns a `listId`, can fail with `campaign_busy`). **Real outreach** |
| `add_prospects_batch` | `campaignId` **or** `groupId`, `prospects: [{ linkedinUrl, name?, customData?, email?, company?, jobTitle? }]` | Starts a background import and returns at once with a `listId`. "N prospects added" means accepted, not imported. One malformed URL rejects the whole call with `validation_error`. A person who already has a conversation on the same profile gets no new one, but its customData is **replaced** by the one you send, or by the one built from `email` / `company` / `jobTitle` (both URL tools; see `launch.md`). With `groupId` the list is split across the group's campaigns by their weights (the response lists each campaign's `listId`), and a person already in the group is skipped. **Real outreach** |
| `update_prospect_custom_data` | `chatId` (conversation id), `customData` (≤ 3000, `""` clears) | Replaces that conversation's customData. You cannot read the current value first |
| `create_product` | `name` (3-100), `description` (10-20000) | Creates a new offering (product) in the workspace. Counts against plan `maxProducts` |
| `update_product` | `productId`, `name?` (3-100), `description?` (10-20000) | Partial update on an existing offering (at least one field required). Affects campaigns using it |
| `create_campaign` | `name`, `productId`, `promptId`, `agentId`, `variables?`, `preventAutoStart?` | Created `paused` with `preventAutoStart: true`, otherwise `active`. Always pass `true` |
| `update_campaign` | `campaignId`, `name?`, `variables?` | `variables` **replaces the whole set**; you cannot read the current set |
| `pause_campaign` / `resume_campaign` | `campaignId` | Resume sets `active` from **any** status and clears `preventAutoStart`; fails only with `prompt_required` or `agent_restricted`. Only resume a `paused` campaign, or a `prospects_needed` one you just added people to |
| `update_agent` | `agentId`, `workingHours?`, `limits?`, `settings?` | See `safety.md`. `workingHours.days` starts with **Sunday**, despite the tool description saying Mon-Sun. New limits apply from the profile's next local midnight |
| `pause_agent` / `resume_agent` | `agentId` | Neither checks the current status. Pause overwrites any status except `restricted`: only pause a `running` profile. Resume fails with `agent_has_alerts` while there are alerts: only resume a `paused` profile |
| `pause_prospect` / `resume_prospect` | `chatId` | Temporary pause or resume. Resume cannot undo a handoff |
| `set_linkedin_chat_ownership` (MCP reference only; never call from War Room) | `chatId`, `action` (`takeover` or `release`), current `revision`, `confirmed: true` | Explicit approval for one Autopilot chat. Takeover stops automated LinkedIn and email sends. Release preserves pauses. LinkedIn replies resume after a read-only sync. Email replies require receipt after release |
| `send_linkedin_message` (MCP reference only; never call from War Room) | `chatId`, `content` (plain text up to 2,000 characters; web links and emoji allowed, no HTML, fenced code or SQL statements), current `revision`, unique `idempotencyKey` (8–100 ASCII letters, digits, `_`, `-`, `.`), `confirmed: true` | Both modes support direct sends without changing ownership. Confirm sender, recipient and exact text. See `safety.md` |
| `update_queued_linkedin_message` (MCP reference only; never call from War Room) | `chatId`, `messageId` (item `id`), `action` (`edit` or `cancel`), `expectedContent` (exact current `item.content`), `revision`, `confirmed: true`. Replacement `content` required for edits, omitted for cancellations | Only the original sender in the same workspace with `canManage: true` on a queued item. Requires explicit human approval of sender, recipient, action, current text and any replacement. See `statuses.md` |
| `qualify_prospect` | `chatId` | Sets status 5 |
| `update_prompt` | `promptId` + only the sections you change | Affects every campaign using the prompt. See `playbook.md` |
| `add_dnc` | `url` (`reason` is accepted but not stored) | Blocks that person in every campaign |
| `remove_dnc` | `dncId` | Unblocks |
| Webhooks | `create_webhook`, `update_webhook`, `delete_webhook` | |
| Workspaces | `create_workspace`, `delete_workspace` (permanent), `invite_client`, `remove_client`, `assign_agent_to_workspace`, `unassign_agent_from_workspace` | Agency workspaces; `create_workspace` needs the agency plan |
| `relaunch_agent` | `agentId` of an **ended** profile | Needs a free LinkedIn slot; the profile is usually signed in again from the dashboard |
| `update_campaign_settings` | `campaignId` + any of `productId`, `promptId`, `conversationMode` (`autopilot` / `sequence` = Sequence only), `autoQualificationEnabled`, `qualificationCriteria` (≤ 1500, `null` removes), `interactionContext` | Same rules as the dashboard (Instructions must be LinkedIn `Messages`) |
| `update_team_qualification` | `autoQualificationEnabled?`, `qualificationCriteria?` | Owner/admin only |
| `create_prompt` | `name`, `model`, `type` (`Messages` / `Comment`) | New Instructions from the Kakiyo default; then `update_prompt` |
| `add_prospects_round_robin` | `campaignIds` (2-25), `prospects` | Even split, one campaign per person. **Real outreach** |
| `import_sales_navigator` / `continue_sales_navigator_import` | `campaignId`, `searchUrl`, `requestedCount?` (100/250/500) / `sourceId`, `action` (`continue` / `retry`) | Searches filtered on connection degree are refused. **Real outreach** |
| `update_conversation_status` | `chatId`, `status` (`unqualified` / `reopened`) | `qualify_prospect` marks qualified |
| `set_conversation_tags` | `chatId`, `tags: [{ title, colour? }]` | Replaces the full list; `[]` clears |
| `add_dnc_batch` | `entries: [{ url, type?, name? }]` (≤ 500) | A company page URL blocks the whole company |
| `test_webhook` | `event`, `data?` | Sends a test event to subscribed webhooks |
| `create_campaign_group` | `name`, `members: [{ campaignId, weight }]`, `settings?` | Existing campaigns with a % split (weights are relative 0-100). Run `preview_campaign_group` first |
| `update_campaign_group` | `groupId` + `name?`, `paused?`, `settings?`, `weights?` | `weights` must list **every** current member, else `members_changed` |
| `add_campaigns_to_group` | `groupId`, `campaigns: [{ campaignId, weight }]` | Keeps current members; a member already in the group gives `already_in_group`. Removing a member is dashboard only |
| `set_group_lead_owner` / `stop_group_lead` | `leadId` (+ `chatId`) | Switch the active conversation / stop the person across the group |
| `save_campaign_sequence` | `campaignId`, `templateId` **or** `definition`, `expectedRevision?`, `keepInstructionFollowUps?` | Draft only. A 409 means the draft changed: read it again |
| `publish_campaign_sequence` | `campaignId`, `expectedRevision?` | Goes live and writes its LinkedIn follow-ups into the Instructions (other campaigns on them change too). Unsupported shapes are refused. Confirm first |
| `create_sequence_template` / `update_sequence_template` | `name`, `description?`, `definition` / `templateId`, `name?`, `description?` | Standard templates cannot change |
| `create_campaign_action` / `update_campaign_action` | `campaignId` or `groupId`, `name` (≤ 60), `instructions?` (≤ 500) / `actionId` | The signing secret is only in the dashboard |
| Monitor writes | `update_monitor_settings`, `add_monitor_sources` (≤ 20), `update_monitor_source` (pause/resume/rename), `create_monitor_rule`, `update_monitor_rule` (`enabled: false` to switch off), `reorder_monitor_rules`, `replay_monitor_rules` (last 14 days, ≤ 500 people), `add_monitor_leads` (feed `eventIds` → campaign or group) | Owner/admin only. Rules and replay add people to campaigns: **real outreach**. Rules default to `when_full: "wait"`. Set `"next_rule"` only with approval to try later matching rules when full. If none accepts, the lead waits on the original rule. |
| Lead magnets | `create_lead_magnet`, `update_lead_magnet` (`enabled: false` to switch off) | Owner/admin only |
| Email (beta) | `update_campaign_email_settings` (mailbox, `review` / `autopilot`), `edit_email_draft`, `review_email_draft` (`approve` sends a real email, `skip` ends that email side, `resend`), `approve_all_email_drafts` (needs `campaignId` or `chatIds`), `update_email_thread` (label / archive / read) | OAuth only for sending and mailbox choice. Show drafts and get the user's OK |
| Mailbox Health (email beta) | `recheck_mailbox_dns` queues a setup check (respect `warmup.nextRecheckAt`). `update_mailbox_volume` changes the shared target for all campaigns on the mailbox | OAuth, connector or workspace owner/admin. Read health, explain the exact target, warm-up ceiling and spam or account restriction risks. Above 30/day, warn about domain reputation damage and advise against it unless fully warmed with a strong reputation. Get explicit approval and pass `confirmed: true` and `expectedCap: capToday` (0–50). `rampEnabled: false` requires `dailyCap` (1–50); `true` restores 20/day, omit `dailyCap`. Both ramp automatically. Never auto-retry a stale limit |
| Warm-up language (email beta) | `update_mailbox_warmup_language` changes warm-up emails only. `warmup.languageOverride` is the saved choice, `language` the last accepted or observed value. Check `languageStatus` and `personalizationStatus` separately | OAuth, connector or workspace owner/admin. Read `get_mailbox_health` first. Get explicit approval for the mailbox and language. Pass `mailboxId`, `language` (a supported name or `null` for Auto), `expectedVersion` copied from `warmup.languageVersion` and `confirmed: true`. On conflict, refresh health and ask again |
| Calendars (beta) | `create_meeting_type`, `match_booking` | OAuth only |
| CRM | `update_crm_integration_settings` (`settings` keys from its `config`), `sync_crm_integration` | |
| `retry_lead_showcase` | `campaignId` | Beta |

## Not possible over MCP (send the user to the dashboard)

Connect or re-login a LinkedIn profile · connect, reconnect or disconnect a mailbox (automatic warm-up) · connect a calendar or CRM (OAuth / API keys) · Sandbox tests and the Kakiyo AI Instructions editor · email Instructions · campaign action signing secrets · CSV imports · delete prospects or campaigns · delete or remove groups, group members, monitor sources, rules, lead magnets, actions or templates · see a profile's configured daily min/max · billing and team members.

## Errors

| `error` | Meaning | Do |
|---|---|---|
| `insufficient_scope` | Connection lacks a scope | Ask the user to reconnect and grant it |
| `validation_error` | Bad input. `details[]` holds only the **first** problem; for lists, its index is in `message` (e.g. `"prospects[3].url" …`) | Fix or drop that item and resend; repeat until accepted. Check all LinkedIn URLs before sending (`https://www.linkedin.com/in/<slug>`, no commas, brackets or braces) |
| `invalid_request` | Missing or conflicting arguments | Read `message`, fix, resend once |
| `subscription_inactive`, `subscription_required`, `invalid_plan` | No active or trial plan | Stop. Point to Dashboard → Billing |
| `feature_unavailable` | Feature switched off for this workspace | Tell the user; contact Kakiyo |
| `user_required` | Tool acts as a person; connected with an API key | Reconnect with OAuth (signed-in Kakiyo account) |
| `not_an_agency` | Agency-only tool | Stop |
| `invalid_characters` | Input contains a null character | Clean the text and resend |
| `already_in_group`, `members_changed` | Group membership differs from what you sent | `get_campaign_group`, then resend with the current members |
| `template_not_found`, `sequence_shape_unsupported`, `sequence_already_published` | Sequence problem | Use an id from `list_sequence_templates`; read the message; nothing to publish |
| `invalid_url`, `not_your_profile`, `monitor_limit_reached` | Monitor source refused | Fix the URL (LinkedIn profile or company page) / use `expert` / free a slot |
| `forbidden`, `not_found`, `campaign_not_found`, `search_not_found` | Wrong or other team's id | Re-list; never guess ids |
| `product_not_found`, `prompt_not_found`, `agent_not_found` | Wrong id for `create_campaign` | Re-list offerings / prompts / profiles |
| `limit_reached` | Plan's campaign limit | Reuse a campaign or upgrade |
| `team_limit_reached` | Lead Finder workspace limit | Report the message; continue in the dashboard |
| `agent_restricted` | LinkedIn restricted the profile | Never use it. See `safety.md` |
| `agent_has_alerts` | Profile has alerts | Show `get_agent` alerts; fix in the dashboard |
| `prompt_required` | Campaign has no prompt | Fix in the dashboard |
| `campaign_missing_agent` / `invalid_campaign` | No profile on the campaign | Assign one in the dashboard |
| `campaign_busy` | An import into this campaign is still running | Wait, re-check `get_campaign_stats`, retry once |
| `prospect_on_dnc_list` | That person is on DNC | Skip them |
| `dnc_entry_exists` | Already on DNC | Treat as success |
| `missing_mandatory_prompt_variables` | Prompt lacks required variables (`missingMandatory` lists them) | Add them back |
| `prompt_too_long`, `model_not_found` | Prompt over 80,000 characters / unknown model | Shorten / pick from `list_models` |
| `invalid_follow_ups`, `too_many_follow_ups`, `invalid_follow_up_delay` | Follow-up rules broken | Max 3, delay 1-30 |
| `daily_limit_reached` | Lead Finder MCP cap | Report `resetsAt`. Do not loop |
| `search_launched`, `invalid_status` | Search already imported, now locked | Follow it with `get_lead_search`, or start a new `find_leads` without `searchId` |
| `invalid_selection` | A `prospectId` not from this search | Pick from that search's results |
| `invalid_description` | Lead Finder couldn't use the sentence | Rewrite it as one specific sentence |
| `not_started`, `outside_search_failed` (from `find_more_leads`) | No usable outside search for the current sentence | `find_leads({ description, searchId, searchOutside: true })` once, then `get_lead_search` |
| `search_changed` | Another round started meanwhile | `get_lead_search` first, then decide |
| `busy`, `conflict` | Something else is running on this search | Wait a few seconds, retry once |
| `launch_failed`, `outside_search_unavailable`, `preview_timeout`, `internal_error` | Lead Finder failed or timed out | Retry once if the message suggests it; otherwise report it and continue in Dashboard → Searches |
| `invalid_cursor`, `semantic_cursor_expired`, `semantic_cursor_mismatch`, `semantic_cursor_invalid`, `semantic_snapshot_conflict` | The page cursor no longer works | Call `find_leads` again with the same `searchId` and sentence, without `cursor` |
| `rate_limit_exceeded` / `rate_limited` | Over the call budget | Wait `retryAfter` / `retryAfterSeconds` seconds, or until `resetTime` (epoch ms); if none is given, wait 60 s. Then continue the batch from where it stopped |

## Call policy

1. Read before writing. Batch reads; don't call `get_prospect` 50 times when a list answers the question.
2. After every write, read back and report the ids and counts you actually saw.
3. On `insufficient_scope` or a subscription error, stop all writes for the session.
4. Never print tokens or API keys.
