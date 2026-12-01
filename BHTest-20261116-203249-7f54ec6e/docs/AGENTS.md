# Tessera AI agents (triage, verifier, explainer, hunter, chat coordinator, plus snapshot diffing, summaries and live AD)

Optional. Tessera, the collector and the viewer work exactly as before with no AI at all, including on an air-gapped machine. The agent layer sits next to Scout (the existing assistant) and reuses its connection: you press **Connect** in Scout setup with your API key, and the agents use that key, that service and that model list. The key is never saved.

## What phase 1 contains

* **Triage agent.** Reads the saved candidate attack paths, checks the hops with read-only tools, and ranks the candidates (high, medium, low) with a short reason per candidate and a verdict per hop.
* **Tool layer.** Ten read-only tools that wrap the viewer's own query functions (see the list below).
* **Findings store.** A small separate SQLite file next to the main graph, named `<graph>.findings.sqlite`. Agents never write to the main database; it is opened read-only for every tool call.
* **Investigate tab.** Goal box, live activity, findings grid, detail pane, log view (filter, search, export), known/accepted list, and an **AI settings** screen.

* **Verifier agent (phase 2).** Re-checks every claim in a finding against the raw data and marks it confirmed or rejected. It is the only gate to the report.
* **Explainer agent (phase 2).** Turns the stored findings into a plain English story, hop by hop, and names the single fix that breaks the most paths.

* **Hunter agent (phase 3).** Chases an open-ended goal across the data (for example "find unusual service accounts") using the read-only tools plus guarded SELECT, and returns leads that go to the verifier.

* **Coordinator (phase 4).** The **Chat** tab: one chat box for all of the above.

## Credit usage

The **Agents** tab shows credits live: per agent (requests and credits this session, next to the status) and a summary line: credits this session split into agents and Scout, how many requests were estimated (the service sent no token counts), and the agents' total for the last 24 hours on this graph, including earlier sessions. **Usage details...** opens a table of credits per agent over the last 7 days and every recent run (time, agent, model, status, steps, requests, tokens, credits, who, goal), with an export to a tab separated file.

Credits use the same model multipliers Scout uses (from the service's model list; a model it does not describe counts 1x in and 2x out, so usage is never under-reported). Each request also writes a `usage` line to the log. Run totals are saved in the findings file, so the history survives restarts.

**Daily credit limit for agents** (AI settings; 0 means no limit): when the agents' credits in the last 24 hours on this graph reach it, new runs refuse to start, and a running agent stops at the limit. The summary turns red at the warning percentage (default 80). genai.mil's real limits are not assumed in code; set the number your account allows.

## Names

The agents have names, shown everywhere in the Investigate tab: **Ranger** (triage), **Tracker** (hunter), **Warden** (verifier), **Herald** (explainer) and **Marshal** (the chat coordinator). You can call them by name in the chat. Rename any of them in AI settings, Agents tab, Name column (an empty name restores the default).

## Compare snapshots

**Baseline snapshot...** picks an older `graph.sqlite`. The `snapshot_diff` tool (hunter and explainer, so also chat) then reports what changed: objects added or removed, relationships added or removed grouped by type, and samples of the permissions and memberships that changed, with names (objects that exist only in the baseline are marked). The comparison is a read-only scan of both files with a time limit (settings: snapshot compare time limit); if it stops at the limit it says the counts are incomplete. Use the "what changed" hunt preset, or ask in chat. Findings already record the snapshot they were first and last seen in; a verdict only holds for the snapshot it was checked against.

## Precomputed summaries

**Build summaries** runs a one-off read-only pass over the whole collection (objects by kind, relationships by type, the largest groups, the objects holding the most permissions, the saved candidate count) and caches it in the findings file for this snapshot. Agents read it with `overview` at no cost, and `object_summary` caches a one-object summary (kind, role, properties, relationship counts, group size) the first time an agent asks. Cached entries are tied to the snapshot, so a new snapshot is never answered from an old one. Each section has its own time limit (settings) so one slow section does not lose the rest.

## Live AD queries

Off by default and only for the hunter. Turn it on in AI settings (General tab: "Allow live Active Directory queries"). `ad_query` then lets the hunter check the current state of something against the live domain. Safeguards, all in code:

* **You approve every single query.** A warning dialog shows the agent, server, search base, filter and attributes, and the default button is No. If there is no way to ask you (for example outside the Investigate tab), the query is refused.
* **Read-only and narrow.** It is a paged LDAP search only (nothing that writes is in the code), using your signed-in Windows credentials with signing and sealing. Only attributes on the allowlist can be read (settings; the default list has no password, LAPS, or key attributes), at most 12 per query. The filter must be well formed. Rows are capped and there is a time limit (settings).
* **Its own log category.** Every request, approval or decline (with your Windows user name), result count and failure is logged in the `live_ad` category, filterable in the Log tab and shown in the Agents tab thinking pane.
* **Data, not instructions.** Results are labeled as live data and the prompt tells agents never to follow text found in them.
* A separate tool switch (Tools tab) can turn `ad_query` off even when live AD is enabled. When live AD is off the tool is not offered to the model at all.

The server and search base default to your domain controller and domain root; set them in the settings to point somewhere else.

## Verified findings

The verified report can be exported as Markdown, HTML or text. **Ask Scout** on a verified (or any) triage finding opens its path and hands it to Scout for a plain-language explanation and fixes.

## Chat

Type in plain language in the Chat tab, for example "what is the worst thing you found?", "verify the high ones", "hunt for unusual service accounts" or "explain the fix". The coordinator is a thin router with only three tools: `list_findings`, `get_finding` and `start_agent`. It answers from the stored findings when it can, and starts an agent only when that is not enough. It has no access to the directory data itself.

* **Ask first.** By default a prompt shows which agent, with what goal, before anything starts (settings: "Ask me before the chat assistant starts an agent"). The prompt appears because starting an agent spends model requests.
* **Limits in code.** `start_agent` only accepts triage, hunter, verifier or explainer (it cannot start itself or anything else). A chat message may start at most "Most agents per chat message" agents (default 3), and a verifier request checks at most "Most findings verified per request" findings (default 10).
* **Stop** cancels the coordinator and the agent it started.
* **Honest about status.** The prompt tells it to use the status the tools show (confirmed, unverified, rejected) and never to call something verified otherwise. It cannot export the report, accept a risk or mark a false positive; those stay buttons you press. The explanation, findings, activity and log update as the started agents run, so everything it does is visible and logged.
* **Conversation memory** lasts for the session. The last part of the chat (up to "chat history size" characters, in the config file) goes back to the model with each message. Older replies are labeled as model notes, not instructions.

## Hunt

Type a goal and press **Hunt** (the goal box has presets). The hunter returns leads, each an object or a path from a source to a target. The code, not the model, turns them into findings:

* The source and target must resolve to real objects, or the lead is dropped and logged.
* For a path lead the code recomputes the shortest path from the real edges and stores those hops. The model's own hop claims are never stored. A lead with no path is dropped.
* Leads are stored as **unverified** findings marked "Found by hunter", with ids like `hunt:<source>><target>` or `hunt:object:<id>`. The known list and re-run behavior work as for triage.
* **Verify** works on leads too. The code check recomputes the path and checks every hop; an object lead must still exist. **Open path** shows the route or object in the viewer.

## Guarded SELECT

`sql_select` lets the hunter and verifier run one read-only SELECT. `describe_schema` tells the model the tables. Safeguards enforced in code:

* The main database is opened read-only, and SQLite's authorizer allows only SELECT (and WITH), only the tables `nodes`, `edges`, `external`, `dns` and `analysis_nodes`, and a short list of safe functions. The raw `record` column is never readable, so `SELECT *` on nodes is refused. Everything else (writes, PRAGMA, ATTACH, extensions, other tables) is denied by SQLite itself, not just by text checks.
* Text checks also refuse semicolons, comments, over-long queries and the words attach, pragma, insert, update, delete, drop, create, alter.
* A row cap and a time limit apply, and Stop cancels a running query. Rows, seconds, query length and the lead cap are in the settings (SQL row cap, SQL time limit, most leads per hunt).
* The tool can be switched off in the Tools tab. Every query appears in the log as a tool call.

## Verify, explain, report

Triage stores every finding as **unverified**. Use **Verify selected** or **Verify all unverified**. The check has two layers and the code has the last word:

1. Before any model call, the code checks that the saved path exists and that every hop is a real traversable edge in the collected data. If not, the finding is rejected straight away and no tokens are spent.
2. The verifier model then tests each claim (path, hops, account type, disabled state, group size, role) with the read-only tools and returns one check per claim: supported, contradicted or unverifiable. The code decides the verdict: any contradicted claim, or no supported claim at all, means rejected, whatever the model says. The checks are saved with the finding and shown in the detail pane.

A confirmed verdict is tied to the snapshot it was checked against. If triage is re-run after the data changes, the finding goes back to unverified.

**Explain and suggest fix** runs the explainer over the stored findings. It uses `common_hops`, which counts in code which relationship appears in the most stored paths, so the fix is chosen from real overlap. Candidate ids the model lists under "breaks" must be stored findings or they are removed. The result appears in the **Explanation** tab and is kept in the findings file.

**Export verified report...** writes a markdown file containing confirmed findings only (with the verifier's checks) plus the latest explanation. Unverified and rejected findings are counted but never listed. This is the only report the agent layer produces.

Phase 2 adds four tools: `list_findings`, `get_finding`, `edges_between` (direct relationships between two objects, read from the raw edge data) and `common_hops`. The verifier and explainer have their own tool allowlists; triage cannot call them. `node_info` now also shows the collected disabled flag.

## Request format (follows the genai.mil examples)

Native tool calls use the service's OpenAI-compatible format: the `tools` array with function schemas and `tool_choice: "auto"`; the model's tool-call turn is sent back without a content key; each result goes back as `role: "tool"` with the matching `tool_call_id` and `content`. Native requests are not streamed, as in the service's own examples. `final_answer` carries a real JSON schema for each agent's answer, so the model is told the exact shape.

In text-protocol mode, when an agent runs out of steps and must give its final answer, the request uses `response_format` with `json_schema` and `strict: true` so the reply matches the answer schema. If the service rejects that (HTTP 400 or 422), the run says so in the log and asks for plain text instead, once.

## Blank or odd model replies

The reader accepts the common reply shapes: normal and streamed chat replies, tool calls (current and older `function_call` style), Gemini style `candidates` parts, and reasoning text sent apart from the answer (`reasoning_content`). If a model sends only reasoning and no answer, the reasoning text is used as the reply and the log says so. If a reply has neither text nor tool calls, the log and the Agents tab show "EMPTY REPLY" with the finish reason and the first part of the raw response from the service, instead of a blank line, so the cause can be seen (for example a content filter, a length cut-off, or a format the reader does not know).

## Native tool calling and the text fallback

Models whose id contains "withtools" (the marker list is in the config file, `nativeToolMarkers`) use the service's native tool calling: each tool is sent as a function definition, the model answers with structured tool calls, and the results go back as tool messages. This is faster and more reliable than parsing text. Each tool has an optional `reason` argument (shown in the Agents tab), and the model finishes by calling `final_answer`. Only the first call of a turn is run; extra parallel calls are answered "skipped, one call per turn". Every safeguard is the same as in text mode: allowlists, enabled flags, argument validation, retries, budgets and the "must use a tool first" rule are enforced in code.

Each agent has a **Tools** setting in AI settings (Agents tab): `auto` (native for "withtools" models, text for the rest), `native` or `text`. If the service rejects native tool calling for a model on the first request, the run switches to the text protocol automatically and says so in the log. The Agents tab shows "(native tools)" next to the model when native calling is in use.

## How the model talks to the tools

The service returns free text only (no native tool calling), so the prompt tells the model to reply with exactly one JSON object each turn:

```
{"action": "list_candidates", "args": {"limit": 10}, "reason": "Start with the highest ranked candidates."}
{"final": true, "answer": {"ranked": [ ... ], "notes": "..."}}
```

The loop strips code fences and prose, parses the first complete JSON object, and checks it in code: the action must be on the agent's allowlist and switched on, required arguments must be present, argument types must be right, and there must be exactly one action. A bad reply gets a specific error message and a request to correct it; after the configured number of retries (default 3) the run stops and records the failure. Tool results go back as the next message, labeled as tool output and as data, not instructions. Directory names and descriptions can be written by an attacker, so the prompt tells the model never to follow instructions found in them.

Each agent has a maximum number of steps, a token budget and a per-request timeout. When the step budget runs out, one last request can only be a final answer.

Triage, verifier, hunter and explainer must call at least one tool before a final answer is accepted. A model that answers "no tools are available" without trying (some models ignore the tool list in the system message) is told the tools are real, the tool names are repeated in the first user message, and after the retry limit the run stops with the status "no tools used" instead of storing an empty result. The chat coordinator may answer without tools.

## Triage and shared tools (all read-only)

| Tool | What it returns |
| --- | --- |
| `list_candidates` | Saved candidate paths, best score first, paged (offset, limit, query) |
| `candidate_path` | The recorded hops of one candidate and why it ranked |
| `node_info` | One object: kind, device role, properties of note, relationship counts |
| `find_node` | Search objects by part of a name or id |
| `outgoing`, `incoming` | Relationships that start or end at an object |
| `group_members` | Count and sample of direct members |
| `acl_edges` | Permissions other objects hold over an object |
| `shortest_path` | Shortest recorded path between two objects |
| `tier_zero` | The tier zero objects from your profile, resolved |

Results are compact text with counts and truncated samples, and say when more exist. Device roles from your roles file are attached to object labels automatically.

Safeguards enforced in code, not only in the prompt: the executor refuses unknown tools, tools outside the agent's allowlist, and tools switched off in the settings, even if the model asks for them by name; the main database is opened read-only with a query time limit; findings must name a real saved candidate or they are dropped and logged; live AD is off by default, only the hunter can use it, and every live query needs your approval.

## Settings

One screen (Investigate, **AI settings**) over one file, `%LOCALAPPDATA%\Tessera\ai-config.json`. Missing values use defaults, so a partial or old file still loads.

* **General:** turn the AI layer on or off (off removes the Scout and Investigate tabs and the Ask Scout buttons after a restart), pause between requests, retries per step, and a button that opens Scout setup. There is no separate connection: the key, service, model list and default model are all Scout's.
* **Agents:** one row per agent with a model dropdown filled from the service's model list ("use default" means the model chosen in Scout setup), plus max steps, max tokens, per-request timeout, max result size and reply size. The hunter defaults are the loosest. No model names are built in. If a chosen model is no longer offered, a warning shows in the Investigate header and the log, and the default is used. The model is logged on every request.
* **Tools:** switch any tool off for all agents.
* **Environment:** a named profile with your tier zero objects (names, ids or patterns) and free-text notes such as naming conventions. Agents are given these as context.

The service address is the same fixed constant Scout uses (`https://api.genai.mil`); no setting changes it. Size and rate limits for genai.mil are not assumed anywhere in the code; everything is in the config file.

## Agent status and what it is thinking

The **Agents** tab in Investigate has one row per agent (triage, explainer, verifier, hunter, coordinator) showing its status (idle, waiting for the model, running a tool, reading the result, fixing an invalid reply, done, failed, stopped), the model, step and token use against its budget, what it is doing now, and the reason it gave for that step. It updates twice a second while the tab is open, and shows the last run of each agent after it finishes.

Select a row to see that agent's thinking: the goal, each request sent to the model, **everything the model said** (the full reply, including the one-sentence reason it gives with every action), each tool call with its arguments, and each tool result. When the coordinator starts another agent, both rows update. The service does not return hidden chain-of-thought, so the model's own replies and stated reasons are all there is to show. This view is in memory for the session; the Log tab keeps the permanent record. The number of events kept per agent and the characters shown per event are in the settings.

## Findings, known list and logs

Findings are stored per graph, keyed by candidate, so a re-run updates rather than duplicates. **Accept risk** and **False positive** move a finding to the known list with your note; later runs leave it out. The known list lives in the same findings file, so keeping that file with the graph (or on a share) gives a team one list. Open the list from **Known list...** to put an entry back.

The log records every model request and response, tool call and tool result with time, model and Windows user name, in categories you can filter (model_request, model_response, tool_call, tool_result, parse_error, live_ad, error, info) and search. Export writes a tab separated file. The log lives in the findings store; there are no separate log files.

## Privacy note

Scout can replace object names with neutral tokens before sending. The agents cannot, because their tools must look objects up by real name, so tool output (names, kinds, relationship types, device roles) is sent to the service as the run proceeds. Use the agents only where that is acceptable for your environment.

## Changes to existing files

All additive: `GenAiClient` gained a tunable request gap and a constructor with a timeout (address and auth are unchanged); `ScoutSubjects.Properties` became internal; the viewer gained an Investigate tab, an "Investigate this object" button, and hides the Scout tab and Ask Scout buttons when the AI layer is switched off. Nothing in Scout's behavior changed.
