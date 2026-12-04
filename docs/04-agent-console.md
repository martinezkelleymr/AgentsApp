# 4. Agent Console: chat with the project's agents and approve their code changes

Goal: a page inside the deployed app (`/console`) that
1. lists every agent in `.claude/agents/` with its **name, model and personality**,
2. lets the owner **chat** with any agent; the Claude API is called **only from a Netlify Function**, with the key in an environment variable,
3. lets an agent **propose code changes**, which are committed to GitHub **only after the owner clicks Approve**; the push to `main` triggers a Netlify redeploy.

Sources: [Claude models overview](https://platform.claude.com/docs/en/about-claude/models/overview), Claude API docs (Messages, streaming, tool use, rate limits), [GitHub – repository contents](https://docs.github.com/rest/repos/contents), [GitHub – Git trees](https://docs.github.com/rest/git/trees), [GitHub – fine-grained token permissions](https://docs.github.com/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens), [Netlify – rate limiting](https://docs.netlify.com/manage/security/secure-access-to-sites/rate-limiting/), [Netlify – background functions](https://docs.netlify.com/build/functions/background-functions/), [Netlify Blobs](https://docs.netlify.com/build/data-and-storage/netlify-blobs/).

## 4.1 Reading the agents

Agent files are Markdown with YAML front matter, as Claude Code uses them:

```markdown
---
name: booking-engineer
description: Builds and fixes the booking flow, Supabase schema and RLS policies.
model: sonnet
tools: Read, Edit, Grep
personality: Careful, test-first, explains trade-offs in plain English.
---
You are the booking engineer for CleanConnect...
```

- Claude Code reads `name`, `description`, `tools` and `model`. It has no `personality` field; we add one for the console (or fall back to the first sentence of the body). The body is the agent's system prompt.
- **Map model aliases to API model IDs.** Claude Code accepts aliases such as `sonnet`, `opus`, `haiku` or `inherit`; the Claude API needs an exact ID. Current IDs ([models overview](https://platform.claude.com/docs/en/about-claude/models/overview)):

| Alias in file | API model ID | Price (input / output per million tokens) |
|---|---|---|
| `opus`, `inherit`, missing | `claude-opus-5-5` | $4 / $20 |
| `sonnet` | `claude-sonnet-5-5` | $2 / $10 |
| `haiku` | `claude-haiku-5-5` | from $0.10 / $0.50 |
| `fable` | `claude-fable-5-2` | $8 / $40 |

  Unknown values: refuse and show an error in the list. Keep the map in one file so it is easy to update when models change (the Models API, `GET /v1/models`, lists what is available).
- **Build-time index.** A build script parses `.claude/agents/*.md` into `agents.json` (name, description, model, personality, file path; **not** the full prompt) for the list page. The chat Function reads the full prompt server-side (`included_files` in `netlify.toml`). The browser never chooses the system prompt; it sends only the agent name.

## 4.2 Endpoints

| Method + path | Function type | Purpose |
|---|---|---|
| `POST /api/console/login` | sync | Check password, set session cookie |
| `POST /api/console/logout` | sync | Clear cookie |
| `GET /api/agents` | sync | List agents (from `agents.json`) |
| `POST /api/agents/chat` | **streaming** (≤ 60 s) | One chat turn with an agent; streams text |
| `POST /api/agents/jobs` | sync | Start a code-change job: save request in Blobs, call the background function with the job ID, return `jobId` |
| `POST /api/agents/run-job` | **background** (≤ 15 min) | Load job, run the agent's tool loop, save a **proposal** to Blobs |
| `GET /api/agents/jobs/:id` | sync | Status and, when ready, the proposal (file list + diffs) |
| `POST /api/agents/proposals/:id/approve` | sync | Re-check everything, commit to GitHub, mark proposal `committed` |
| `POST /api/agents/proposals/:id/reject` | sync | Mark rejected |

Every endpoint except login checks the session cookie first.

## 4.3 Calling Claude from a Function

Use the official TypeScript SDK `@anthropic-ai/sdk`. `new Anthropic()` reads `ANTHROPIC_API_KEY` from the environment.

```ts
// netlify/functions/agent-chat.mts  (sketch)
import Anthropic from "@anthropic-ai/sdk";
import type { Config } from "@netlify/functions";
const client = new Anthropic({ timeout: 55_000, maxRetries: 1 });

export default async (req: Request) => {
  await requireConsoleSession(req);                 // 401 if not logged in
  const { agent, messages } = await parseAndValidate(req); // size limits, roles, agent exists
  const def = await loadAgent(agent);               // system prompt + model ID, server-side
  const stream = client.messages.stream({
    model: def.modelId,
    max_tokens: 8000,
    system: [{ type: "text", text: def.systemPrompt, cache_control: { type: "ephemeral" } }],
    messages,
    output_config: { effort: "low" },               // keep chat turns short enough for 60 s
  });
  const body = new ReadableStream({
    async start(controller) {
      const enc = new TextEncoder();
      for await (const event of stream) {
        if (event.type === "content_block_delta" && event.delta.type === "text_delta")
          controller.enqueue(enc.encode(`data: ${JSON.stringify(event.delta.text)}\n\n`));
      }
      controller.close();
    },
  });
  return new Response(body, { headers: { "content-type": "text/event-stream" } });
};
export const config: Config = {
  path: "/api/agents/chat", method: "POST",
  rateLimit: { windowLimit: 20, windowSize: 60, aggregateBy: ["ip", "domain"] },
};
```

Notes from the Claude API docs:
- **Stream** any request that can be long. Use `stream.finalMessage()` when you only need the final result (e.g. in the background job).
- Current models use **adaptive thinking**; on Claude Opus 5.5 thinking cannot be turned off and `output_config.effort` (`low` … `max`, default `medium`) controls depth and cost. Use `low` for chat, `high` for code jobs.
- `temperature`/`top_p` and the old `budget_tokens` setting are rejected on current models; don't send them. Assistant-message prefill is also rejected.
- **Prompt caching**: mark the agent's system prompt (and any stable project context) with `cache_control` so repeated turns are cheaper. Any change to the prefix invalidates the cache, so keep timestamps out of it.
- **Refusals**: always check `stop_reason` (`"refusal"`, `"max_tokens"`, `"tool_use"`, `"end_turn"`) before using the content.
- **Errors**: the SDK retries 429/5xx itself (`maxRetries`). Catch `Anthropic.RateLimitError` and other typed errors, return a friendly message, and log `request_id`. The API sends `anthropic-ratelimit-*` headers.
- Set a **monthly spend limit** in the Claude Console as the last line of defence.

## 4.4 How an agent proposes code

The agent never writes to GitHub. It returns a **proposal**; the owner approves it.

Give the agent tools that run inside the background Function:

| Tool | What the Function does |
|---|---|
| `list_files(prefix)` | Lists repo paths from GitHub (`GET /repos/{owner}/{repo}/git/trees/{sha}?recursive=1`), filtered by the read allow-list |
| `read_file(path)` | Reads a file from GitHub (`GET /repos/{owner}/{repo}/contents/{path}`), allow-listed, size-capped |
| `propose_changes({ summary, files: [{ path, action: "create" \| "update" \| "delete", content }] })` | Validates and stores the proposal in Blobs. Does **not** commit |

- Define tools with `strict: true` and `additionalProperties: false` so inputs match the schema. On Claude Opus 5.5 and Sonnet 5.5, forcing a specific tool (`tool_choice: any/tool`) returns an error; use `tool_choice: auto` and tell the agent in the prompt to finish by calling `propose_changes`.
- Run the loop yourself (manual loop) rather than an automatic tool runner: you need the checks below on every call. Cap it (e.g. 25 tool calls, a token budget, and a wall-clock deadline under 15 minutes).
- Record the **base commit SHA** of `main` when the job starts; the proposal is tied to it.
- The UI shows the summary and a per-file diff, with Approve and Reject buttons.

## 4.5 Committing after Approve

Use the Git Data API so that several files become **one atomic commit**:

1. `GET /repos/{owner}/{repo}/git/ref/heads/main` → current SHA. If it differs from the proposal's base SHA, check whether the proposed files changed since; if they did, refuse with "main has moved, re-run the job".
2. `POST /git/blobs` for each file (or put `content` directly in the tree).
3. `POST /git/trees` with `base_tree` = base commit's tree. Deleting a file = tree entry with `sha: null`.
4. `POST /git/commits` with the new tree and parent = current SHA. Message: `Agent <name>: <summary>` plus `Approved-by: console` and the proposal ID.
5. `PATCH /git/refs/heads/main` with `force: false` (fast-forward only; fails safely if someone pushed meanwhile).

Netlify's Git integration sees the new commit on `main` and **builds and deploys automatically**. Show the commit link and "deploying…" in the console; a Netlify deploy notification or a poll of the site's `/version.json` can confirm when it is live.

For a single file, `PUT /repos/{owner}/{repo}/contents/{path}` (with the file's current `sha`) is simpler but makes one commit per file.

A safer variation for later: commit to a branch `agent/<proposal-id>` and open a pull request, so Netlify builds a **Deploy Preview** before anything reaches production. The approve flow can then merge after the preview looks right.

## 4.6 Security

The console can change the production app, so treat it like an admin panel.

### Password gate
- One owner password. Store only a **hash** (`CONSOLE_PASSWORD_HASH`, scrypt from `node:crypto`) and compare with `crypto.timingSafeEqual`.
- On success, set a session cookie: `HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=28800`, value signed with HMAC using `CONSOLE_SESSION_SECRET` (contains expiry and a random ID). No tokens in `localStorage`.
- **Lockout**: count failed logins per IP in Blobs (strong consistency); after 5 failures, wait 15 minutes.
- Check the `Origin` header on every `POST` (must be the site's own origin) to block cross-site requests.
- Allow password managers and paste (WCAG 3.3.8, accessible authentication).
- Stronger option later: Supabase Auth with an `admin` role plus a passkey, instead of a shared password.

### GitHub token: fine-grained, one repository
- Create a **fine-grained personal access token** with **Repository access: only `martinezkelleymr/agentsapp`**.
- Permissions: **Contents: Read and write** (Metadata: read is added automatically). Nothing else.
- **Do not** grant **Workflows**. GitHub requires Workflows write to change files under `.github/workflows/`, so without it a compromised console still cannot change CI.
- Set an expiry (e.g. 90 days) and a calendar reminder to rotate. Store it only as `GITHUB_TOKEN` in Netlify env vars (Functions scope).
- Optional: protect `main` with rules that still allow this token to push, or use the branch + pull request flow in 4.5.

### Allow-list of paths agents may change
Enforced in `propose_changes` **and again** in `approve` (never trust the stored proposal alone):

```ts
const WRITE_ALLOW = [/^src\//, /^public\/(?!sw\.js$)/, /^docs\//, /^tests\//, /^supabase\/migrations\/\d+_[\w-]+\.sql$/];
const WRITE_DENY  = [/^netlify\//, /^netlify\.toml$/, /^\.github\//, /^\.claude\//, /^package(-lock)?\.json$/,
                     /^\.env/, /(^|\/)\.\.(\/|$)/, /^\//];
```

- Normalize the path first; reject `..`, absolute paths, backslashes, control characters, and anything not matching the allow-list.
- **Agents may not change Netlify Functions, `netlify.toml`, `package.json`, `.github/` or `.claude/`.** Otherwise an agent (or a prompt injection) could add code that prints environment variables, add a malicious dependency, or loosen its own rules. Those files are changed by a human in a normal pull request.
- Limits: at most ~20 files, ~200 KB per file, text only (UTF-8, no binary).
- Optional scan: reject content that looks like a secret (`sk-ant-`, `sb_secret_`, `sk_live_`, `ghp_`, `github_pat_`) or references `process.env` in front-end code.

### No secrets in the browser
- The browser holds only the session cookie (unreadable from JS) and public keys.
- Functions never return env vars, raw upstream errors with headers, or full agent system prompts.
- The service worker never caches `/console` or `/api/agents/*` responses; send `Cache-Control: no-store`.
- Netlify's secret scanning can fail a build when it finds secret values in the build output, which helps catch `VITE_` mistakes; do not turn it off.

### Rate limits and cost limits
- **Netlify code-based rate limits** in each function's `config.rateLimit` (per IP and domain; window up to 180 s). Free and Personal plans allow **2 code-based rules per project**, Pro 5, so spend them on `/api/agents/chat` and `/api/console/login`. Enforcement can lag by up to 10 seconds.
- Own counters in Blobs for the rest: e.g. 50 chat turns per hour, 10 code jobs per day, one running job at a time.
- Cap `max_tokens`, message count and message length per request.
- Monthly spend limit on the Claude API account.

### Prompt injection
Files and user text read by the agent may contain instructions. Defences: the allow-list and the human Approve step, no tool that can reach the network or secrets, diffs shown in full before approval, and a clear warning on the approve screen when the proposal touches `supabase/migrations/` (RLS changes can expose data).

### Audit log
Store every proposal, approval, rejection and commit SHA (Blobs or a Supabase table only Functions can write).

## 4.7 Long agent jobs within Netlify's limits

| Work | Fits in | Pattern |
|---|---|---|
| One chat turn | Streaming function, 60 s | Stream text; `effort: "low"`, modest `max_tokens`; if it hits 55 s, stop and show "continue?" |
| Code-change job (several tool calls) | Background function, 15 min | Start job → `202` → poll status |
| Larger work | — | Split into steps (plan → per-file proposals) chained as separate background runs, or run it outside Netlify (Claude Code, Managed Agents) |

Job flow:
1. `POST /api/agents/jobs` validates input, writes `jobs/<id>` = `{ status: "queued", agent, request, baseSha }` to Blobs with strong consistency, then calls the background function **with only the job ID** (background payloads are limited to 256 KB).
2. The background function sets `status: "running"` with `onlyIfMatch` (so a retry does not start a second run), runs the tool loop with streaming + `finalMessage()`, writes progress notes (`step 3/8: reading src/booking.ts`) and finally `status: "proposal_ready"` with the proposal, or `status: "failed"` with a safe error.
3. Netlify retries a failed background function one minute after the error and again two minutes after that; the job record tells a retry whether to resume, start over, or exit.
4. The browser polls `GET /api/agents/jobs/:id` every 2–3 seconds (or uses Supabase Realtime later) and shows progress.
5. Set an internal deadline (e.g. 13 minutes) to save partial work before the 15-minute cutoff.
