# 🤖 HCI Group Mattermost Lunch Bot (Uni Konstanz Mensa)

An automated, multi-workflow n8n system built for the **HCI Group Mattermost instance** (`https://hci2.uni-konstanz.de`). This bot parses the official Seezeit XML meal plan for the **Mensa Gießberg**, formats it into clean markdown tables, and handles customized, interactive user alerts (keyword tracking) via Mattermost interactive dialogs and slash commands.

---

## 🏗️ Architecture Overview

The system uses a decoupled **Parent-Child (Hub and Spoke)** architecture to maximize efficiency and reduce webhook parsing overhead.

* **The Router (`Mensa Food.json`)**: Acts as the central listener. It catches all incoming Slack-compatible webhook payloads from Mattermost (slash commands, button clicks, and dialog submissions) and uses conditional switch blocks to route traffic to specific sub-workflows.
* **The Workers**: Independent modular sub-workflows that execute targeted tasks (e.g., pulling data, editing database rows, formatting message responses) before pushing notifications back to Mattermost.

---

## 🗂️ File Manifest

* **`Mensa Food.json`**: The master entry-point webhook handler and command switch router.
* **`Mensa Food Show Menu.json`**: Pulls the raw Seezeit XML feed, maps diet categories, parses icons, matches user keywords, and builds the primary Slack-compatible channel markdown layout.
* **`Mensa Food List.json`**: Fetches and renders active keyword alerts for a requesting individual with custom action layout strings.
* **`Mensa Food Help.json`**: Formats the markdown syntax formatting assistance layout block.
* **`Mensa Food Notify.json`**: Validates parameters and performs upsert operations for meal subscriptions.
* **`Mensa Food UnNotify.json`**: Manages explicit string row deletions from tracking indexes.
* **`Get Private Channel ID.json`**: Evaluates active bot tracking variables to open a direct DM conversation hook.
* **`Open Add Alert Dialog.json`**: Generates the structural payload for the interactive popup UI context form in Mattermost.
* **`clean.py`**: A helper script to automatically strip testing artifacts (`pinData`) and normalize JSON indentation across workflows.

---

## ⚠️ Vital Maintainer Notice: Stripping `pinData`

> [!IMPORTANT]
> Before pushing changes or modifications to a public git tracking tree, **ensure all test payloads are removed**.

n8n natively bundles testing contexts inside a parameter block called `pinData`. If uncleaned, these files contain live session webhooks, execution IDs, and individual tracking metrics (user_ids, explicit channel tokens, etc.).

To avoid accidentally committing private credentials or execution tracking states, utilize the bundled `clean.py` script.

### Using the Sanitization Script (`clean.py`)

Run the script from the root of the repository to clear `pinData` configurations and format all workflow JSON files with a standard 2-space indentation style:

```bash
python3 clean.py
```

### Automating with a Git Pre-Commit Hook

To guarantee no maintainer ever accidentally leaks session keys or user tokens, set up a local git pre-commit hook. Create or edit `.git/hooks/pre-commit` and populate it with:

```bash
#!/bin/sh
python3 clean.py
git add *.json

```

Make it executable by running:

```bash
chmod +x .git/hooks/pre-commit

```

---

## 🚀 Setup & Deployment Guide

### 1. Database Creation

The system manages states natively using n8n Data Tables. While the master runtime configuration file `Mensa Food.json` contains a validation constructor that automatically initiates structural table logic, maintainers should verify that an internal table titled `Mensa_Food_Notifications` exists with the following columns:

* `user_id` (String)
* `query` (String)
* `diet` (String)

### 2. Mattermost Integration Configuration

On your target Mattermost platform, register a new **Slash Command**:

* **Command Name**: `/lunch`
* **Request URL**: Point this to the production webhook generation target specified inside your live `Mensa Food.json` node context block.
* **Request Method**: `POST`

### 3. Workflow Import Progression Sequence

Because dependency logic builds outward, files should be imported into your target n8n engine in this specific sequence to ensure no validation references are dropped:

1. Import all seven child context scripts (`Mensa Food Show Menu.json`, `Mensa Food List.json`, `Mensa Food Help.json`, `Mensa Food Notify.json`, `Mensa Food UnNotify.json`, `Get Private Channel ID.json`, and `Open Add Alert Dialog.json`).
2. Import the main orchestration script: `Mensa Food.json`.
3. Open the newly imported parent workflow `Mensa Food.json`. Open each individual `Execute Workflow` node block, click the dropdown picker interface, and manually re-select the respective child sub-workflows to bind them to your local installation IDs.

### 4. Required n8n Environment Variables

Mattermost interactive buttons embed an **absolute callback URL**, which the Mattermost server freezes into the message at post time and never lets you change afterwards. The five `Execute Workflow` nodes that pass `webhook_url` therefore build that URL from the instance's own webhook origin:

```js
={{ ($env.WEBHOOK_URL || $env.N8N_WEBHOOK_URL || '').trim().replace(/^[\s'\x22]+|[\s'\x22]+$/g, '').replace(/\/+$/, '') }}/webhook/a2c42a32-9f4b-4aad-b57c-cf388c1f82d9
```

Your n8n instance therefore needs **both** of these set:

| Variable | Value | Why |
| --- | --- | --- |
| `WEBHOOK_URL` | the public origin serving webhooks, e.g. `https://n8n.yourdomain.tld` | Not set by default — without it n8n derives the webhook base internally from `N8N_HOST`/`N8N_PROTOCOL`/`N8N_PORT` and the variable is simply absent from the process environment. A trailing slash is fine, the expression strips it. `N8N_WEBHOOK_URL` is accepted as an alternative name. |
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | `false` | When this is enabled, expressions cannot read `$env` at all and the node fails with **`access to env vars denied`**. |

> [!WARNING]
> **Set the value without surrounding quotes.** Docker's `env_file` (and `--env-file`) does *not* strip quotation marks — `WEBHOOK_URL="https://n8n.example.org/"` makes the literal value `"https://n8n.example.org/"`, quotes included. That yields the malformed URL `"https://n8n.example.org/"/webhook/…`, which Mattermost silently stores as an empty button URL: the buttons render but clicking them never reaches n8n, and no execution appears at all. n8n also uses this variable for its *own* webhook URLs, so a quoted value corrupts more than just these buttons. The expression above defensively strips surrounding quotes and whitespace, but fix the variable anyway. Quotes *are* stripped inside a `docker-compose.yml` `environment:` block, which is why the same value can behave differently depending on where it's declared.

If the resolved URL still isn't a usable absolute `https://…/webhook/…`, the menu post appends a visible hint telling users to fall back to the slash commands, instead of silently showing dead buttons.

To verify, open the `Webhook` node's expression editor and **run the node** — do not trust the inline preview, which cannot resolve `$env` and always reports `[ERROR: not accessible via UI, please run node]` even on a correctly configured instance. Docker Compose example:

```yaml
services:
  n8n:
    environment:
      - WEBHOOK_URL=https://n8n.yourdomain.tld/
      - N8N_BLOCK_ENV_ACCESS_IN_NODE=false
```

If neither variable name resolves, the expression throws and the execution fails visibly — deliberately, so a misconfigured instance surfaces as a failed execution instead of silently posting buttons nobody can click. n8n Cloud blocks `$env` unconditionally and cannot use this approach; there, substitute the URL at deploy time instead.

Two consequences worth knowing:

* **Never let a run started from the editor's "Listen for test event" post a message.** That was the original cause of buttons that worked exactly once: `$json.webhookUrl` resolved to the `/webhook-test/…` URL, which n8n deregisters after a single request. The `$env`-derived URL above is immune, which is the whole reason it isn't taken from the incoming request.
* **Messages already in Mattermost keep whatever URL they were posted with.** Fixing the workflow cannot repair them — delete the old posts, or their buttons stay broken forever.

The URL is deliberately not hardcoded in this repo: button clicks and dialog submissions carry **no verification token** (only slash commands do), so the webhook URL is effectively the bot's only credential — anyone holding it can make the bot post to arbitrary channels and read or delete any user's alerts.

---

## 🔄 Deploying Updates to a Live Instance

Once your workflows are imported (see above) and their IDs are baked into the JSON files, subsequent edits can be pushed straight to your running n8n instance via its REST API instead of re-importing by hand.

### 1. Create a Scoped API Key

In your n8n instance, go to **Settings → API Keys → Create an API Key** and grant:

* `workflow:read` — lets the deploy script fetch the live version of a workflow before updating, to detect whether anything actually changed
* `workflow:update` — lets it push the new `nodes`/`connections`/`settings`
* `workflow:list` — lets it fetch every live workflow's name once per run, to match local files against them by name (see below)
* `workflow:create` — only needed if you plan to use `allow_create` (see below) to let the script create workflows that don't exist live yet

No `workflow:delete`, `credential:*`, or `user:*` scopes are needed. (Older n8n versions without granular API key scopes only offer a single full-access key — the same capabilities are all that's used.)

### 2. Add Repository Secrets

Under **Settings → Secrets and variables → Actions**, add:

* `N8N_BASE_URL` — e.g. `https://n8n.yourdomain.tld`
* `N8N_API_KEY` — the key created above

### 3. Run the Deploy Workflow

The **🚀 Deploy Workflows to n8n** GitHub Action (`.github/workflows/deploy.yml`) is manual-only (`workflow_dispatch`) — nothing is ever pushed automatically on merge. From the **Actions** tab:

1. Run it once with **dry_run: true** (the default) to preview which workflows differ from what's currently live, without changing anything.
2. Review the output, then run it again with **dry_run: false** to actually apply the changes.
3. Optionally set **only_file** to a single filename (e.g. `Mensa Food.json`) to deploy just one workflow instead of all of them.
4. Optionally set **allow_create: true** to let it create workflows that exist locally but not live yet (see below). Off by default — an ordinary update run never creates anything.

### 4. Adding a New Workflow (`allow_create`)

Workflows are matched to their live counterpart **by name**, not by the `id` baked into the file. This is what makes both of the following possible:

* **Creating a new workflow.** Add a new file under `workflows/` with no `id` field (or any `id` — it's ignored for matching). If `allow_create` is off (the default), the script reports it as skipped and fails the run, so a typo'd or renamed workflow can't silently vanish from deploys. With `allow_create: true`, it's created via the API and assigned a real id.
* **Automatic `Execute Workflow` reference wiring.** Every `Execute Workflow` node's `workflowId` field carries the target's name alongside its cached id (`cachedResultName`). Each run resolves every such reference against the current live name → id map and rewrites it if it's stale — so a new sub-workflow's freshly assigned id automatically propagates into whatever parent workflow calls it, with no manual dropdown re-picking in the n8n editor.
* **Dangling reference detection.** If a reference's `cachedResultName` doesn't match *any* local or live workflow, the run reports it explicitly and fails, rather than silently pushing a broken reference.

A create/rewire run **never commits anything itself** — it rewrites the affected `workflows/*.json` files in place (new `id`, corrected `workflowId.value`/`cachedResultUrl`) and prints exactly which files it touched, so the repo doesn't silently drift from what's live. Review the diff and commit it yourself. When run via the GitHub Action, since the runner's checkout is discarded afterward, any changed files are also uploaded as a downloadable **`updated-workflow-jsons`** build artifact on the run's summary page.

Note that in dry-run mode a reference to a workflow that would need creating can't be fully previewed (there's no id to preview yet) — it's reported as "pending creation" instead. Run for real to see the actual resolved wiring.

Locally, the same script can be run directly. Copy `.env.example` to `.env` (already gitignored), fill it in, and run it — `deploy.py` reads that file on its own if it's present, so the key stays out of your shell history:

```bash
cp .env.example .env   # then edit it
python3 deploy.py
```

It prints which variable *names* it picked up (never their values). Real environment variables always take precedence over the file, so a one-off override still works without editing it:

```bash
DRY_RUN=false ONLY_FILE="Mensa Food.json" python3 deploy.py
```

An empty value counts as unset, so a placeholder line like `N8N_API_KEY=""` won't mask a missing key — you get a named error instead of a traceback. Without a `.env` at all, plain exports work as before ([direnv](https://direnv.net/), a shell function, your password manager's CLI, …). Note the API key itself is only displayed once when you create it in n8n — it can't be read back later, from n8n or from GitHub Secrets, so a genuinely lost key means revoking it and creating a new one.

### 5. Workflow `settings` and the API Schema

The n8n editor stores some workflow settings that its own public API refuses to accept: the API declares `settings` with `additionalProperties: false`, so a single unrecognised key fails the *entire* request with

```
HTTP 400: {"message":"request/body/settings must NOT have additional properties"}
```

`binaryMode` is one such key — the editor writes it, the API rejects it. Since `workflows/*.json` are exports from that editor, `deploy.py` filters `settings` down to the keys the API documents (`API_SETTINGS_KEYS`, taken from the `workflowSettings` schema in `<your-instance>/api/v1/openapi.yml`) before sending, and diffs on the filtered form too — otherwise a live-only key would look like a pending change on every single run. Dropped keys are reported as an `ℹ️` line rather than failing the deploy.

Omitting a key is safe: n8n *merges* the submitted `settings` into the stored ones, so a value only the editor can set (verified with `binaryMode`) survives a deploy untouched. If your instance rejects a key not yet in that list, add it there after confirming it against your own `openapi.yml`.

n8n keeps its own version history per workflow (visible in the editor), so a bad deploy can be rolled back from there if needed.

---

## 🛠️ Modifying & Extending the Code

* **Seezeit XML Parsing**: The **Mensa Food Show Menu.json** workflow queries an XML endpoint managed by `max-manager.de`. It uses an evaluation mapping block to parse custom dietary codes (`24` = vegan, `51` = vegetarian, etc.). If Seezeit updates their nutritional tag identifiers, you must modify the structural logic inside the `Map Icons` JavaScript node.
* **Closed days**: Seezeit keeps listing days on which the Mensa is closed, with a placeholder dish instead of a menu (`Closed until and including 06/01/2027`, German feed `geschlossen bis …`; a single closed counter shows up as e.g. `Pasta | closed`). The `Detect Closure` node in **Mensa Food Show Menu.json** drops every item whose title starts with `closed`/`geschlossen`; if nothing else is left, the day counts as closed. The scheduled noon post is then skipped silently, while `/lunch` and the menu button answer with a one-line "closed until …" notice. The router tells the two apart through the `source` input (`schedule` / `command`) it passes to Show Menu. If Seezeit changes the wording, adjust the `CLOSED` pattern in that node.
* **Mattermost Endpoints**: Sub-workflows assume they are talking directly to the active open HCI development space cluster (`https://hci2.uni-konstanz.de/api/v4/...`). If the group switches hosting infrastructure or migrations alter base domains, update the request endpoint fields across your integration node profiles.
