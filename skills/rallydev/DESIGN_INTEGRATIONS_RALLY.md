
# Design — Rally (Broadcom Rally / RallyDev) connector for the Integrations module

> *"An Orcanos defect is in Rally as a Defect or a User Story a few minutes later, its Rally ID comes back
> into Orcanos, and a change made in Rally comes back too."*

**Status:** DESIGN ONLY. Not built, no code. For the team leader to review, then to drive implementation.
**Date:** 2026-12-15
**Builds on:** [`DESIGN_INTEGRATIONS.md`](DESIGN_INTEGRATIONS.md) (Jira, D1–D15), §14 (GitHub, G1–G7), §15
(images and files, I1–I7) and §16 (Azure DevOps, A1–A10); as built: [`docs/INTEGRATIONS.md`](docs/INTEGRATIONS.md)
§10–§12; traps: Notes #100–#111 and #126.
**Input reviewed:** the Rally connector that already ships in Orcanos core (OrcanosWebService, REST action
`Orcanos_Rally_Connector`, `QPackServ45REST/App_Code/cDL.cs`, `Controllers/JsonController.cs`), its setup in the test
database `orcanos526_Rally` (connectors 10/11) and its requirement docs (Acutecare bridge, TASK 101150, TASK 88031).

Every Jira decision (D1–D15), image/file decision (I1–I7) and the ADO pattern (one engine, one more client) applies
here unless a line below says otherwise. The R-decisions in §4 are **proposals**: the team leader confirms or changes
them before the build starts.

---

## 0. Summary for the reviewer

1. **The core Rally connector works, but it is one-way, rigid and has security problems** (§2). It should not be
   copied. The new connector takes only its **business rules** (§3) and follows the Integrations module's patterns.
2. **Shape:** a fourth client `rally_client.RallyClient` answers the same methods as `AdoClient`. Connector key
   `'rally'`, own licence `allow_rally`. No second engine (G1, A-pattern).
3. **Both directions**, like the other connectors. Orcanos → Rally uses the existing poller. Rally → Orcanos uses
   **Rally webhooks**, plus a safety-net WSAPI query on `LastUpdateDate`.
4. **The one Rally-specific feature:** one integration can target **Defect or User Story**, chosen per item by a
   condition (the core connector's Classification rule). The switch closes the old Rally item (§6). It is the riskiest
   part, so it is built in **phase 3**, not phase 1.
5. **Coexistence with the core connector** is a real risk: both could create a Rally item for the same Orcanos defect.
   This needs a rule (§9, R11) before any customer turns this on.
6. **Unknowns to close against a live Rally workspace** before coding the webhook part are in §12. The user adds Rally
   test data; the build must not create data in a customer Rally.

---

## 1. Why

- Customers already sync Orcanos defects to Rally with the core connector (Acutecare, GE). It is one-way. Rally edits
  never come back, and setup is direct-DB plus an admin screen with free-text ids.
- The Integrations module now has a tested pattern (Jira, GitHub, Azure DevOps): a builder UI, field and value maps,
  read-back echo guard, run log, dry run and retry. Rally fits the same pattern.

---

## 2. Review of the existing core connector (Orcanos → Rally)

### 2.1 What it does (keep the behaviour)
| Area | Behaviour |
|---|---|
| Trigger | Admin > Automation Events: an item Add/Update event (with Advance Filter) calls `GET /v2/Json/Orcanos_Rally_Connector?Id=<connector>&ItemID=DEFECT-<id>&EventId=<event>`. |
| Target | Rally `defect` or `hierarchicalrequirement` (User Story), from the connector's External Work Item Type. Create = `…/<type>/create`; update = `…/<type>/<ObjectID>`. |
| Body | `{"Defect": { mapped fields…, Workspace, Project, other connector params }}`. |
| Mapping | `Orcanos_Connector_Mapping` (Column_Usage 0 = sent, 1 = ObjectID written back, 2 = FormattedID written back) + `Orcanos_Connector_Mapping_Values` (Orcanos code → Rally value or Rally ObjectID). |
| Project routing | A mapped field (e.g. "Assigned impact Team(s)") → Rally project ObjectID. It overrides the Project param and can be multi-project: one Rally item per project, stored as `<projectId>-<ObjectID>` lists. |
| Defect ↔ Story | The Advance Filter on 4 events (Add/Update × Defect/Story) picks the type by `Classification`. When Classification changes IO ↔ NC/UR/MA, the connector creates the item in the other type and **closes** the old one (`ClosingParameter`). |
| Reopen | Closed then reopened in Orcanos → a new Rally item is created. |
| Gate | `CheckIfRallyIDExists` param: sync only if the ObjectID field is filled (update) or empty (add-if-not-exists). |
| Milestones | Value map → milestone ObjectIDs, sent as a `_ref` list. |
| Attachments | `attachmentcontent/create` (base64) then `attachment/create`; ids kept in `ATTACHMENTS.Rally_Attachment_Id` / `Rally_AttachmentContent_Id`. |
| Write-back | ObjectID and FormattedID into Orcanos custom fields. A link to the Orcanos item is appended to the Rally Description. |
| Log | `Orcanos_Integration_Log`; optional file log (`RallyLog = true`). |

### 2.2 Problems found (do NOT carry these into the new connector)
| # | Severity | Problem | Where | What the new connector does instead |
|---|---|---|---|---|
| P1 | **High (security)** | `Orcanos_Integration_Log.Request` stores the whole HTTP request, including the `Authorization: Basic` header and the Rally key. | cDL / JsonController log | Never log headers. The run log stores the payload summary only (as Jira/ADO). |
| P2 | **High (correctness / injection)** | The Rally JSON is built by string concatenation (`AppendFormat("\"{0}\":\"{1}\"")`). Connector params and ClosingParameter values are not JSON-escaped, and other fields are hand-escaped (`"`, `\`, new line → `<br>`). A value containing a quote or a control character breaks the request or injects a field. | cDL.cs ~2445 and the field loop | Build bodies as objects and serialise them. Never concatenate JSON. |
| P3 | High | **Attachments always go to production** `https://rally1.rallydev.com/...` (hard-coded), even when the connector points to the sandbox. | cDL.cs 1460, 1485 | Every call uses the integration's host. |
| P4 | High | **Unmapped picklist value is sent as `""`** and blanks the Rally field. | `SetConnectorParameters` | D11: default value or a warning; never blank a field silently. |
| P5 | Medium | **Errors arrive as HTTP 200** (`CreateResult.Errors` / `OperationResult.Errors`). The core code checks them in some paths only. | cDL.cs 1381, 2498, query paths | The client treats any non-empty `Errors` as a failure in every call (§7 trap T1). |
| P6 | Medium | MultiSelect values are looked up as one string (`\|A\|\|B\|`) and never match → `""`. | value-map lookup | Split multi-select values and map each value. |
| P7 | Medium | Defect ↔ Story switch is **hard-coded**: a custom field named `Classification` and four exact descriptions with an en dash (`IO – Improvement Opportunity` …). Status detection uses `REF_DEFECT_STATUS` **descriptions** (`closed`, `reopened` …). Renaming a value breaks it silently. | `IsBugToUserStoryOrUserStorytoBugConversion` | A configurable **type rule** in the builder that matches on codes, not labels (§6). |
| P8 | Medium | `descriptionMA.Length > 0` is tested instead of the row count. If the MA value is missing, `[0]` throws. | cDL.cs 2582 | n/a (no hard-coded values). Worth a defect on core. |
| P9 | Medium | A filter with `<>` is false on an empty field, so a defect with no Classification fires **neither** event pair. On any error the filter returns **true**. | `CheckEmailAdvanceFilter` (cAPI3.vb) | The type rule has an explicit **"otherwise"** target and an error never fires a sync. |
| P10 | Low | `CheckIfRallyIDExists` is also sent to Rally as a field (only ClosingParameter is skipped). | param loop | Builder settings are never sent as fields. |
| P11 | Low | `IsSandbox` / `UserName` / `User_pwd` columns exist, but the 6.0.2 code ignores them and only sends `<Post_Key>: <Secret>`. The admin UI offers API Key only. | connector table vs code | API key only (R3). |
| P12 | Low | Only Rally users are fetched for value maps; projects, FlowState, milestones and the rest are typed in as ObjectIDs. A wrong id is noticed only when Rally rejects the call. | mapping-values screen | Pickers read Rally's allowed values (typedefinition + reference queries). |
| P13 | Info | One-way only; no Rally → Orcanos. | design | Rally webhook + safety-net poll (phase 2). |

> P1–P4 and P8 are defects in the **shipping core product**. Raising them as Orcanos DEFECTs is suggested, separately
> from this design.

---

## 3. Business rules carried over from the core connector

| # | Rule | Kept as |
|---|---|---|
| B1 | The Rally ObjectID and FormattedID are written back into Orcanos fields. | Write-back rows in the field map (like Jira key/URL). ObjectID = stored partner id; FormattedID (`DE123`, `US45`) = display key. |
| B2 | Orcanos item link visible in Rally. | Write-back to a mapped Rally field (string or Web Link custom field) **and/or** a link line appended to Description (R7). |
| B3 | Workspace + default Project are required on every create; a mapped field can route an item to another project. | Step 3 picks Workspace + Project; an optional **project-routing field** with its own value map (R8). |
| B4 | An Orcanos defect can be a Rally **Defect** or **User Story**, chosen by a field value; changing it moves the item to the other type and closes the old one. | Type rule (§6), phase 3. |
| B5 | On close of a Story the defaults are `ScheduleState = Accepted`, `Iteration = ""`; on a Defect `State = Closed`. These can be overridden. | "Closing values" per Rally type in the type rule. |
| B6 | Reopened after Fixed/Verified/Closed → a new Rally item. | Phase 3 option, **off by default** (R10). |
| B7 | Milestones are a `_ref` collection. | Field type `collection` in `field_value` (§7). |
| B8 | Value maps use the Orcanos **code** on the Orcanos side and the Rally value or ObjectID on the Rally side, taken from **the connector's own workspace/project**. | Same; the picker lists allowed values of the chosen workspace/project, so a wrong-workspace id cannot be chosen. |
| B9 | Attachments go to Rally (content then attachment). | I1–I7, phase 4. |

Not carried over: multi-project fan-out (one Orcanos item → several Rally items, `<proj>-<ObjectID>` lists). This
breaks the module's 1:1 link table (§4.3 of the base design). Proposed: one Rally item per Orcanos item (R9).

---

## 4. Decisions (proposed: to confirm)

| # | Question | Proposal |
|---|---|---|
| R1 | Licence | Own switch `allow_rally` (opt-in), like `allow_github` / `allow_azure_devops`. Nav *Plugins → Rally* (`/integrations?type=rally`). Account-management pill + local `/admin` tick. |
| R2 | Hosts | **Rally SaaS only:** `https://rally1.rallydev.com` (and `https://sandbox.rallydev.com` if it is still live, see U1). Nothing else is accepted (same reason as G3/A2: the key must not go to a host an admin typed). |
| R3 | Sign-in | **API key only** (`ZSESSIONID` header). No Basic user/password (that needs the `security/authorize` token dance and is the source of P11). No OAuth in v1. |
| R4 | Partner side | Workspace → Project (+ *include child projects* switch) → Rally type(s) → basic conditions (field / operator / value, ANDed). |
| R5 | Rally types offered | `Defect`, `HierarchicalRequirement` (User Story), `Task`, `TestCase`. Portfolio items are out of v1. Phase 1 = one type per integration. Defect-or-Story by rule = phase 3. |
| R6 | Status | Defect `State` is a plain value. Story `ScheduleState` is a plain value; `FlowState` is a reference (ObjectID). Both can be mapped; the value maps offer the real allowed values of the chosen project. A refused move = warning, never a failed pair (as A, Note #126). |
| R7 | Orcanos link in Rally | A mapped custom field (string or Web Link) if the workspace has one, **plus** an optional "append link to Description" switch (default **off**, because an appended footer changes the Description and must not trigger an echo — see T5). |
| R8 | Project routing | Optional: one Orcanos field → Rally project, with a value map; empty/unmapped → the default project (Rally refuses an empty Project). |
| R9 | Multi-project fan-out | **Out.** One Orcanos item ↔ one Rally item. |
| R10 | Reopen → new Rally item | Phase 3 switch, default **off** (default = reopen the same Rally item through the status map). |
| R11 | Coexistence with the core connector | See §9. Proposed: the builder **refuses switch-on** when the chosen Orcanos field for ObjectID is already filled on items of the filter (core connector in use), unless the admin picks *Adopt existing links*. |
| R12 | Comments (ConversationPost) | Out, as Jira (A9). |
| R13 | Test Case steps | Out (as A10). |
| R14 | Rally → Orcanos trigger | Rally webhook (phase 2) + safety-net query each poll. If webhooks cannot be created with the key (U3), **poll only** at the chosen interval. That is acceptable for v1. |

---

## 5. Shape: how Rally fits the engine

`rally_client.RallyClient` answers the same methods as `AdoClient` (see `azure_devops_client.py`). The engine,
API and frontend get a `rally` branch where they already branch on `ado`.

### 5.1 Client contract (method → Rally WSAPI v2.0)

| Engine method | Rally behaviour |
|---|---|
| `PARTNER`, `TITLE_FIELD`, `STATUS_FIELD`, `DYNAMIC_WEBHOOKS` | `"Rally"`, `Name`, `State` (Defect) or `ScheduleState` (Story) by the chosen type, `False` |
| `_call` | Base `https://<host>/slm/webservice/v2.0`. Header `ZSESSIONID: <key>`. 3 tries on network error / 429 / 503. **Fail on any non-empty `Errors` array even on HTTP 200** (T1). Collect `Warnings` into the run log. |
| `myself` | `GET /user` (current user): id, display name, email. Proves the key works. |
| `projects` | Workspaces of the subscription (`/subscription` → Workspaces), then projects of the chosen workspace (open only). Return `{id: ObjectID, key: ObjectID, name}`. |
| `issue_types` | Fixed list from R5 that exist in the workspace (`/typedefinition` query). `id` = TypePath (`Defect`, `HierarchicalRequirement` …). |
| `fields_meta(project, type)` | `/typedefinition?query=(TypePath = "<type>")&fetch=Attributes`, then each attribute: `ElementName` (custom fields start with `c_`), `Name`, `AttributeType`, `Required`, `ReadOnly`, `Custom`, `AllowedValues` (read the collection, workspace-scoped). Drop read-only and system attributes except FormattedID (read-only, offered only as a write-back source). Order: Name, Description, State/ScheduleState, rest A→Z. Type mapping: `TEXT` → rich html; `STRING`/`QUANTITY`/`INTEGER`/`DECIMAL`/`BOOLEAN`/`DATE` → same; `OBJECT` → reference (with the target type: User, Project, Iteration, Release, FlowState …); `COLLECTION` → collection (Milestones, Tags); `WEB_LINK` → web link. |
| `get_issue(id)` | `GET /<type>/<ObjectID>?fetch=<mapped fields>,FormattedID,LastUpdateDate,Project,Workspace`. Shape to `{"id": ObjectID, "key": FormattedID, "html_url", "fields": {..., "updated": LastUpdateDate}, "project"}`. An item that moved out of the chosen project (and not under it when child projects are on) is treated as gone (404) for this integration, as ADO `_ours`. |
| `changed_since(integ, minutes)` | `GET /<type>?query=(LastUpdateDate >= "<UTC ISO>")&workspace=/workspace/<id>&project=/project/<id>&projectScopeDown=<bool>&projectScopeUp=false&fetch=…&order=LastUpdateDate&pagesize=200&start=1…`. Page with `start` (1-based) until `TotalResultCount`. Cap 500 like ADO. Query syntax: every AND/OR pair needs its own parentheses (T3). |
| `create_issue(fields)` | `POST /<type>/create` with `{"<Type>": {fields…, "Workspace": "/workspace/<id>", "Project": "/project/<id>"}}`. Returns `{id: Object.ObjectID, key: Object.FormattedID}`. |
| `update_issue(id, fields)` | `POST /<type>/<ObjectID>` with `{"<Type>": {fields…}}` (`OperationResult`). |
| `transition_to(id, status)` | Set `State` (Defect) / `ScheduleState` (Story) directly. A Rally rule error → `False` + warning. |
| `add_remote_link(id, gid, url, title)` | No remote-link object in Rally. Writes the Orcanos URL into the mapped Web Link / string field (R7). Idempotent: skip if the value is already there. If neither field nor Description switch is set → no-op. |
| `find_user(email)` | `GET /user?query=(EmailAddress = "<email>")` → `/user/<ObjectID>`; cache per run. Unknown → `None` + warning (A7). |
| `is_rich`, `field_text`, `field_value` | HTML both ways via the shared `safe_html`. A reference (`{_ref, _refObjectName}`) → its name for display, its ObjectID for value maps. A collection → list of names. `field_value` turns a mapped value into a `/type/<ObjectID>` ref for references, a ref list for collections, typed values for numbers, booleans and dates (Rally dates are ISO UTC). |
| `register_webhook`, `delete_webhook`, `hook_state` | Rally Webhooks API (separate service from WSAPI; host and auth to confirm, U3). Create one webhook per integration: object type = the Rally type, filter = project (+ conditions that Rally can express), target = our URL with `?token=` (Rally does not sign deliveries, so the secret is only in the URL — confirm, U4). `hook_state` reads the webhook back (missing / disabled) every run, like ADO. |

### 5.2 Column reuse in `integrations` (as ADO did)
| Column | Rally meaning |
|---|---|
| `connector` | `'rally'` |
| `jira_site` | host `https://rally1.rallydev.com` (normalised, R2) |
| `jira_secret_enc` | API key (session_crypto, Note #33) |
| `jira_project_key` / `_name` | Project ObjectID / name |
| `jira_issue_type_id` / `_name` | TypePath / display name |
| `jira_webhook_id` | Rally webhook id(s), comma-joined |
| `partner_hook_state` | last read webhook state |
| `integration_links.jira_issue_id` / `jira_key` / `jira_url` | ObjectID / FormattedID / browse URL |

New columns (idempotent `ALTER` in `integrations_db.ensure_tables`): `rally_workspace_id`, `rally_workspace_name`,
`rally_scope_down` (1 = include child projects), `rally_route_field_json` (R8: Orcanos field + value map),
`rally_type_rule_json` (§6, phase 3), `rally_link_in_description` (R7). `integration_links` needs `rally_type`
(which Rally type the linked item is; needed by the type switch) — or reuse `jira_values_json` metadata. The team
leader picks one; a column is clearer.

Update `SCHEMA.md` (§v-next) and `access_control.CONNECTORS` / `CONNECTOR_LICENCE`, `integrations_db.CONNECTORS`.

---

## 6. Defect or User Story (phase 3)

Replaces the core connector's 4 events + Classification code (P7, P9).

- The builder's step 3 has **Rally type: one type** (phase 1) or **by rule** (phase 3).
- **By rule:** an Orcanos field (picklist) + a list of `Orcanos code → Rally type` rows + an **otherwise** type
  (required, so an empty value still goes somewhere: fixes P9).
- Each Rally type has its **own field map and value maps** (fields differ: `State` vs `ScheduleState`/`FlowState`).
  The builder shows one map tab per target type.
- **Switch:** when a linked item's rule result changes type:
  1. Create the new Rally item in the new type (same project), write back ObjectID/FormattedID.
  2. Close the old one with that type's **closing values** (defaults B5, editable, references by ObjectID).
  3. Re-point the link row to the new item; keep the old ObjectID in the event detail for audit.
  4. One run-log event `switched` with both FormattedIDs.
- The rule is evaluated on **codes**, never descriptions (P7).
- Rally → Orcanos never switches type: a Rally user changing a Defect into a Story is not possible in Rally anyway.
- Echo: after a switch, both the closing update and the new create come back through the webhook. The read-back values
  (Note #100) stop both. Test this explicitly.

---

## 7. Traps to expect (candidate Critical Note)

| # | Trap |
|---|---|
| T1 | **Rally errors are HTTP 200.** `CreateResult.Errors`, `OperationResult.Errors` and `QueryResult.Errors` must be checked on every call. Missing it = silent "success" with nothing written. |
| T2 | **References are refs, not names.** Project, Owner, Iteration, Release, FlowState, Milestones take `/type/<ObjectID>` (a bare ObjectID also works for some, per the core connector; use the ref form). Reading back gives `{_ref, _refObjectName}`. Value maps must store the ObjectID and show the name. |
| T3 | **WSAPI query syntax:** each binary expression in its own parentheses: `((A = 1) AND (B = 2))`. A flat `A AND B` is a 200 with an error in `QueryResult.Errors` (T1). Quote dates in ISO UTC with milliseconds. |
| T4 | **Project scope:** queries default to the key user's default project unless `workspace` + `project` + `projectScopeDown/Up` are sent every time. Without them the safety net silently reads the wrong project. |
| T5 | **Description footer echo:** if the Orcanos link is appended to Description (R7), the Rally Description never equals the Orcanos one. Compare without the footer, or keep it off (default). |
| T6 | **FlowState vs ScheduleState:** in workspaces with flow states, setting ScheduleState can move FlowState and the reverse. Map one of them, not both, unless the admin knows the workspace rules. The builder warns when both are mapped. |
| T7 | **FormattedID can change** when an item changes type (Defect `DE…` → Story `US…` is a new item anyway) but ObjectID never does. Store and match by ObjectID only. |
| T8 | **Custom fields are `c_<Name>`** in WSAPI and their AllowedValues are per workspace. |
| T9 | **Rich text** is HTML; Rally strips some tags. Store the **read-back** value (Note #100), never the sent one. |
| T10 | **Deleted = Recycle Bin.** A query no longer returns the item; a webhook may send a delete action (U5). Treat as `source_deleted` (D9). |
| T11 | **Concurrency / rate limits:** Rally limits concurrent requests per user; keep one request at a time per integration and back off on 429/503. |
| T12 | **Key in logs:** never put the `ZSESSIONID` value, a webhook `?token=` or the full request in the run log or in exceptions (P1). |

---

## 8. Images and attachments (phase 4)

- Orcanos → Rally: `POST /attachmentcontent/create` (base64 `Content`), then `POST /attachment/create` (`Artifact` =
  item ref, `Content` = content ref, `Name`, `ContentType`, `Size`). Same host as the integration (P3).
- Rally → Orcanos: read `Attachments` of the item, download content, `Add_Attachment` in Orcanos.
- Inline images in Rally Description point to Rally attachment URLs that need the key. The download path must send it,
  and only to the integration's own host (I5).
- Size limit: the module's 25 MB (I6); check Rally's own limit (U6).
- `media_json` per link as Jira (Note #111): a file crosses once.

---

## 9. Coexistence with the core Rally connector (R11)

Risk: a customer with the core connector active (Automation Events, External System = Rally Dev) turns on a Rally
integration on the same project and type. Both create Rally items → duplicates. Both update the same item → fights.

Proposal:
1. Builder step 6 (switch-on) runs a check: does any item in the filter already have a value in the Orcanos field
   mapped as the Rally ObjectID write-back? If yes, switch-on is refused with the reason.
2. Option **Adopt existing links** (admin choice): reads the core format `<RallyProjectId>-<ObjectID>` (comma list
   for several projects), creates `integration_links` rows for single-project values, logs multi-project ones as
   warnings (R9), and does **not** create anything. The admin must deactivate the core Automation Events first; the
   builder says so in a sentence (we cannot read Orcanos' event table through the API; to confirm).
3. Document this in the user guide.

---

## 10. Screens (deltas only; same builder and home as ADO)

| Step | Rally changes |
|---|---|
| 1 Sign-in | Host (fixed list, R2) + API key + "Test". Help text: where to create a key, which rights the user needs (Project editor on the target projects). |
| 2 Orcanos side | unchanged |
| 3 Partner side | Workspace → Project → *include child projects* → Rally type (phase 3: *by rule*) → conditions. Optional project-routing field (R8). |
| 4 Field map | Rally fields from `fields_meta`; reference/collection fields show a picker of the allowed values (names shown, ObjectIDs stored). Write-backs: ObjectID, FormattedID, URL → Orcanos; Orcanos ID/URL → Rally field (R7). Warning when both ScheduleState and FlowState are mapped (T6). |
| 5 Options | Conflict rule, poll interval, events (Add/Update × direction), images/files (phase 4), *append Orcanos link to Description* (R7). |
| 6 Switch-on | Coexistence check (§9), webhook register (or *manual / poll only* message), dry run. |
| Home card | Rally colour token `--intg-rally`, warnings: webhook missing/disabled. |

A mockup like the ADO one (artifact) is suggested before the build.

---

## 11. Phases

| Phase | Scope |
|---|---|
| 1 | Licence + nav, API-key sign-in, client (workspaces, projects, types, fields, get, create, update, safety-net query, user by email, link field), field + value maps with reference pickers, **Orcanos → Rally** poller with write-back both ways, dry run, run log, coexistence check (§9 step 1). One Rally type per integration. |
| 2 | **Rally → Orcanos:** webhook (or poll-only), conditions, conflict rule, echo guard, webhook-state check, delete → `source_deleted`. |
| 3 | Defect-or-Story **type rule** + switch/close (§6), reopen option (R10), *Adopt existing links* (§9 step 2). |
| 4 | Images + attachments both ways (§8). |
| Later | Portfolio items, Test Case steps, comments, OAuth if Broadcom offers it to us, multi-project fan-out if a customer needs it. |

Size estimate: like the ADO connector for phases 1–2 (client about 600 lines, builder/front deltas, ~20 tests on a
fake Rally). Phase 3 is about half that again.

---

## 12. Unknowns to close on a live Rally workspace FIRST

The user creates the Rally test data; the build never creates data in a customer Rally.

| # | Unknown |
|---|---|
| U1 | Is `sandbox.rallydev.com` still available to us, or is a test workspace on `rally1` used? (The core sandbox setup `orcanos526_Rally` used the sandbox, but attachments went to rally1, P3.) |
| U2 | Rights of the API-key user: can it read typedefinitions and AllowedValues, and create in the target projects? |
| U3 | Rally Webhooks API: endpoint, whether an API key (not a full user session) can create one, filter options (project, type, field expressions), and the payload shape for create / update / delete. |
| U4 | Does a webhook delivery carry any signature? If not, the URL `?token=` is the only lock (as Note #103 for Jira token mode). Confirm the token survives in the delivered URL. |
| U5 | How a deleted (recycled) item is reported to a webhook, and whether a restore is reported. |
| U6 | Attachment size limit and the content-download URL with the key. |
| U7 | Concurrent-request / rate limits for the subscription and the response code when hit. |
| U8 | Web Link custom field write format (`LinkID` + `DisplayString`). |
| U9 | Does a Rally webhook get disabled after delivery failures (like ADO)? If yes, `hook_state` must read it every run. |

---

## 13. Tests (on a fake Rally, as `tests/test_integrations_ado.py`)

Positive:
- Sign-in OK; workspaces → projects → types → fields with allowed values.
- Orcanos → Rally create (Defect, Story), write-back ObjectID + FormattedID into Orcanos, Orcanos URL into the Rally field.
- Update with value maps (plain value, reference ObjectID, collection, user by email).
- Safety-net query with correct parentheses, workspace/project scope, paging past 200.
- Rally → Orcanos update through webhook and through safety net; delete → `source_deleted`.
- Echo: our own write comes back and produces no change (both directions).
- Phase 3: rule switch Defect → Story creates the Story, closes the Defect with closing values, re-points the link;
  "otherwise" target used for an empty field.

Negative:
- HTTP 200 with `Errors` → failed event with the Rally message (T1).
- Bad key → 401 message; wrong host → refused (R2).
- Unmapped value with no default → warning, field not blanked (P4).
- Value containing quotes, backslash, new lines, `<script>` → sent safely, stored safely (P2).
- Refused State move → warning, pair not failed.
- Coexistence: core ObjectID field filled → switch-on refused (§9).

Security:
- Webhook without / with wrong token → 401, nothing run; other connectors' uids refused.
- Run log, exceptions and `last_error` never contain the API key or the webhook token (P1, T12).
- Attachment/image download only from the integration's host.

---

## 14. Files (planned)

| File | Change |
|---|---|
| `src/backend/rally_client.py` | new: `RallyClient` (§5.1) |
| `src/backend/integrations_engine.py` | `PARTNER_NAMES`, `connector()`, `client_for`, `handle_rally_webhook`, `maintain_webhook` branch, type rule (phase 3) |
| `src/backend/integrations_api.py` | licence message, `_view`, `_missing`, `_key`, `_issue_ref`, `_register_webhook` branches; `POST /api/integrations/rally/webhook/{uid}`; `GET /{id}/rally/workspaces`, `/rally/projects?workspace=`, `/rally/allowed?field=` |
| `src/backend/integrations_db.py` | `CONNECTORS`, new columns (§5.2) |
| `src/backend/integrations_media.py` | Rally carrier (phase 4); until then short-circuit like ADO |
| `src/backend/access_control.py` | `allow_rally`, `CONNECTORS`, `CONNECTOR_LICENCE` |
| `src/frontend/src/pages/integrations/*` | `isRally` branches in builder and home, pickers for references |
| `src/frontend/src/modules.js`, nav | *Plugins → Rally* |
| `tests/test_integrations_rally.py` | new, fake Rally |
| `SCHEMA.md`, `design/docs/INTEGRATIONS.md` §13, notes file (new Critical Note), `user-manual/INTEGRATIONS.md` | docs, per the project's CLAUDE.md rules (GitBook push after manual edit) |
| Release | version bump + `release_notes.json`; URS/SRS/VER/RSK items as for ADO 4.36.0 |

---

## 15. Questions for the team leader

1. Confirm R1–R14, especially **R3 (API key only)**, **R9 (no multi-project fan-out)** and **R11 (coexistence)**.
2. Is the Defect-or-Story rule (phase 3) needed for the first customer, or is one type per integration enough to start?
3. Should the core connector problems P1–P4 and P8 be raised as Orcanos DEFECTs now?
4. Who provides the live Rally workspace and key for §12, and which host (U1)?
