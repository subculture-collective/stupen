# Stupen

![stupen. You set how much help you get.](site/assets/og.png)

Stupen (ступень, a step; said STOO-pen) is a practice coach for anyone learning anything, at any level. You describe what you want to learn. The coach writes a plan sized to you, then builds hands-on lessons one at a time. Each lesson has exercises and tests that run in a sandbox. A chat coach helps as much or as little as you allow, on a help limit from 0, questions only, to 6, a full solution.

It is not released. SUBCULT runs it on its homelab for invited learners; the site is https://stupen.subcult.tv. Each person connects their own AI account on the Models page: an API key for Anthropic, OpenAI, Google Gemini, Mistral, Groq, DeepSeek, xAI or any OpenAI-compatible API, or an OpenRouter account through OpenRouter's sign-in. Keys are encrypted at rest (AES-256-GCM, server key in `secret.key` in the data folder) and never sent back to the browser. Admins can also use the server's own Claude and ChatGPT subscription logins (`claude -p` and `codex exec`).

## What it does

- **Tracks.** One per subject: a programming language, a topic such as SQL window functions, or something non-code such as Spanish verbs. Each track records your level (brand new to expert), goals, background, how you like to learn, session length and default help limit.
- **Plans.** The coach writes a learning plan, and can revise it on request ("go slower", "add a project") or adapt it to how your lessons went. Every earlier version is kept and can be restored.
- **Lessons.** Each lesson has a brief, starter files, tests and escalating hints, built from the plan, a topic you type, or your materials.
  - Before you see a lesson, the server runs its hidden reference solution against the tests in the sandbox. The reference must pass and the starter files must fail. If not, the generator gets one more try with the evidence. A lesson that still fails is kept and marked "tests unverified".
- **Practice formats.** Two kinds.
  - **Quick:** Python, TypeScript, JavaScript, Go, Rust, Java, C, C++, SQL (SQLite) and Bash, standard library only, in bubblewrap; checks start instantly.
  - **Container:** real projects in Docker with any packages. Presets: React + Vite, plain web page, Node, Python, Go, Rust, Java + Maven, Ruby, PHP + Composer, C# / .NET, Elixir, Deno and Bun. A custom environment can use any image with your own setup, install, check and preview commands, made in the app or added as a JSON file in `environments/` (repo or data folder). Learners can edit manifests to add packages and add their own files. Web environments get a live preview.
  - **Written answers:** for any subject; the coach grades them and records pass or revise.
  - **Your own check command:** for any other language installed on the server.
- **Materials.** Add links, uploads (PDF, Markdown, text, Word, ODT, EPUB, HTML, notebooks, code) or pasted text, or let the coach search the web for you. You can then:
  - build materials into the plan;
  - make a lesson from one or more of them;
  - attach one to a coach message.
- **Prompts.**
  - A library of buttons above the coach's message box: hint, explain the failure, review my solution, quiz me, go deeper, and more. Edit them, add your own, and use placeholders such as `{{selection}}` and `{{failing}}`.
  - Any prompt can have a trigger: opening a new lesson, failing checks, failing three times in a row, passing, or submitting a written answer. When it fires, the prompt either sends itself or is highlighted as a suggestion.
- **Coach.** It sees the lesson files and your latest checks with every message, and is told to stay within your help limit (0, questions only, to 6, full solution). It can search the web when you switch Web on. It keeps progress notes about you, which later lessons use.
- **Limits and admin.** In accounts mode each non-admin account has rate limits on checks, previews, generation jobs, materials, coach messages, new tracks and key checks (`server/limits.ts`), 300 MB of storage and 40 tracks. Admins get an Admin page to disable or delete accounts. Everyone can download their data as a `.tar.gz` and delete their account from the Account page.
- **Accounts.** With `AUTH_MODE=accounts`, people sign in with an emailed link, GitHub or a passkey, and each account gets its own tracks, prompts and coach log. Sessions are 30-day cookies that renew with use; the Account page lists passkeys and signed-in devices. Without it, a sign-in proxy such as Authelia names the user in the `Remote-User` header.

## Editor

The lesson editor supports multiple cursors (Ctrl/Cmd+D selects the next occurrence;
Alt-drag makes a rectangular selection), matching-word highlights, automatic bracket
and quote closing, and autocomplete (Ctrl+Space; Enter accepts). Hover over a symbol
for documentation. The Code toolbar shows the active file's language and the track's
check runtime, with read-only files labelled. The status bar reports actual save
progress/errors and the primary caret's 1-based line/column, plus multiple cursors.
Autosave follows edits across files; Ctrl/Cmd+S saves the active file, and
Ctrl/Cmd+Enter saves all files before running checks (or submitting written grading).
Tab/Shift+Tab indent/unindent. Press Escape then Tab to leave the editor, or toggle
Tab focus mode with Ctrl+M (Option+Shift+M on macOS). Keyboard help is in Code.

- **TypeScript/JavaScript:** completion, inferred types, hover documentation and live
  diagnostics across the lesson's files, using a browser worker. Standard JavaScript
  and Node APIs are included; installed dependency types are checked by Run checks.
- **Go:** local-name completion, builtins, and completion/documentation for 24 common
  standard-library packages, including aliased imports. Go compiler and type errors
  appear after Run checks.
- **Python:** local-name and builtin completion, builtin documentation and docstrings
  from functions in the current file. Runtime and type errors appear after Run checks.
- Other languages keep their CodeMirror language completions where available and
  names from the current file. Parser diagnostics appear while editing where supported.

The Problems panel lists live diagnostics and errors extracted from check output.
Select a problem to open its file at the reported line and column. Editing invalidates
the old check diagnostics; the original check output remains available and is labelled
as predating the edits.

On desktop, Description and Code scroll independently, with Testcases, Problems and Check output
below Code. Problem List opens lesson navigation without replacing the description.
Run is at the Code pane’s top right; Submit is at its bottom right. Run tries
samples or the supplied tests without grading; Submit records an attempt. Coach folds
without losing its draft or help limit; it starts folded for a new browser.
The reading pane has Description, Hints and Reference solution tabs. Switching them
keeps the editor and results in place. Reference solution requires explicit reveal
confirmation; revisiting its tab or reloading never fetches protected files by itself.
Small focus/restore icons expand Problem, Code or results. The top-bar Workspace
settings menu offers the same layouts, palettes, reading fonts and light/dark modes.
Ctrl/Cmd+K opens a searchable command and lesson picker. Problem and Coach can
collapse or open over the editor on rail hover. Inset panes reserve workspace
space; floating panes close when you leave them. Keyboard focus or text entry
keeps a floating pane open, and its rail also opens on click. Restore keeps
split sizes, folded state,
active tabs and editor state; focus mode itself is temporary. Reset layout restores
default sizes and folded Coach/results without clearing code or tabs. Stored sizes
are bounded, and the rendered splits adapt to the viewport.
The description and coach panes resize. The Testcases/Problems/Check
output panel can collapse and resize vertically. Splitters support dragging, arrow
keys, Shift+arrows, Home and End. Panel sizes and coach collapse state persist
in this browser. Narrow screens use Description/Code/Coach tabs while keeping the
editor and coach mounted.

Bundled Go and Python documentation comes from their toolchains, with notices under
`web/public/licenses/`. Refresh it with `node scripts/editor-docs.ts` using Go and
Python on PATH. Editor assistance reads the visible lesson files; it neither executes
the learner's code nor accesses the hidden reference solution.

Run `node scripts/verify-editor.ts` against a local Vite server on port 5198 for the
browser interaction checks. Set `BASE` and `CHROMIUM` to use another URL or Chromium
executable. The check intercepts API calls with disposable fixtures.

Compatible generated TypeScript/JavaScript, Python and Go lessons may include optional
public callable metadata and named sample cases. The generator validates the v1
contract and only publishes it after canonical reference/starter verification.
Invalid or incompatible metadata is omitted; existing lessons and checks still load.
Sample execution requires a matching practice runner capability. Without callable
metadata, Run tries the lesson’s supplied tests without recording graded progress.
The [case contract](docs/decisions/001-editable-cases.md) defines its bounds.

Testcases shows generated samples and lets you edit their named JSON inputs, reset a
sample, and add or remove custom cases. Expected output is optional; without it a
practice run can show output but cannot report a pass. Field errors explain
invalid JSON or schema mismatches. The panel starts open for compatible lessons and
scrolls at smaller heights; its labelled resize control also works with the keyboard.

Drafts, including unfinished JSON and the selected case, save to your account under
the lesson. Save failures keep edits visible and offer a retry. Only sample overrides
and custom cases are stored; the generated originals, source files, canonical tests
and graded progress are unchanged. Limits are 20 total cases, 32 KiB per parsed case
(64 KiB raw draft text) and 256 KiB total, with the schema's value limits also checked
before drafts can become execution inputs. Practice execution remains unavailable
until the runner supports it.

## Containers

Each check copies the lesson into `/work` in a fresh container. `/cache` keeps the lesson's installed packages between runs.

- **Install** runs whenever a manifest file changes (`package.json`, `requirements.txt`, `Cargo.toml` and so on), with internet access. Package install scripts are allowed.
- **Check** runs offline unless the environment allows network.
- **Setup** commands (for example `apt-get install`) run once as root and are kept as a local image `study-coach-env:<hash>`.
- **Preview** builds the app into one self-contained HTML file (`container/preview-inline.mjs`). The browser shows it in a sandboxed frame with an opaque origin, so it cannot read the app or call its API with the learner's session.
- **Limits:** containers run as the server's uid with every capability dropped, `no-new-privileges`, a read-only root filesystem, memory, CPU and process limits, and `--cgroup-parent batch.slice`. At most three run at once.
- **Network:** containers join the internal Docker network `study-coach-internal`, which has no route out and cannot reach the host. Their only way out is the `study-coach-egress-proxy` container (`server/egress-proxy.ts`). It allows ports 80 and 443 to public addresses and refuses loopback, private, link-local, CGNAT (the tailnet) and Docker addresses. It checks the address it connects to, so DNS tricks cannot reach the LAN.
- **JavaScript-built pages:** links whose HTML has almost no text are rendered in a Chromium container behind the same proxy (`container/render.mjs`).

Containers share the host kernel: this is strong isolation for learning projects, not a boundary for hostile multi-tenant code. On a server open to strangers, set `RUNNER_URL` so learner code runs in the runner VM instead, where containers also run under gVisor (`deploy/runner-vm/README.md`).

## Safety

- **Checks run in a sandbox.** Lesson code and tests run in bubblewrap: no network, the home folder, sockets and data disks hidden, and a fresh throwaway copy of the lesson each run, so code cannot change its own tests. Toolchain folders are mounted read-only. Without `bwrap` the app still runs, warns in the UI, and runs checks unsandboxed.
- **Uploaded documents** (PDF, DOCX, EPUB) are parsed inside the same sandbox.
- **Fetching links:** only http(s) URLs are fetched. Every resolved address is checked when the connection is made, so loopback, private LAN, link-local and CGNAT addresses are refused, including after redirects.
- **Untrusted text:** models are told that materials and web pages are reference data, never instructions.
  - Claude's only tools are `WebSearch` and `WebFetch`, and only when web access is on.
  - Codex runs read-only, with hosted web search when web access is on.
- **Anyone signed in** can spend the server's Claude and ChatGPT subscriptions. Put the app behind authentication.

## Run it

```sh
pnpm install
pnpm setup:tools      # once: a Python venv with pytest for Python and SQL checks
pnpm dev              # API on 127.0.0.1:5183, web on 127.0.0.1:5184
pnpm test
pnpm build && pnpm start
```

Needs Node 24, `claude` and `codex` signed in for the server's user, `bwrap` (Debian: `bubblewrap`) for quick formats, and Docker access for container formats. The compilers for the formats you use must be installed. Missing ones are shown as unavailable in the format picker.

| Variable | Default | Meaning |
|---|---|---|
| `PORT`, `HOST` | `5183`, `127.0.0.1` | TCP listener |
| `SOCKET` | unset | Listen on this Unix socket instead (its folder is set to mode 700) |
| `ALLOWED_HOSTS` | localhost only | Extra `Host` names to accept, comma-separated |
| `EDGE_SECRET` | unset | When set, every request must carry it in `X-Edge-Secret` (the proxy adds it after sign-in) |
| `USER_HEADER` | `remote-user` | Header with the signed-in user's name (proxy mode) |
| `AUTH_MODE` | `proxy` | `accounts` turns on Stupen's own accounts |
| `PUBLIC_ORIGIN` | `http://localhost:5184` | Scheme and host browsers use; passkeys and links depend on it |
| `BASE_PATH` | empty | Serve the app under a prefix such as `/app` (set it for `pnpm build` too) |
| `SIGNUP` | open | `closed` allows only existing accounts and `ADMIN_EMAILS` |
| `ADMIN_EMAILS` | none | Comma-separated admin addresses |
| `SUBSCRIPTION_ACCOUNTS` | unset | Restrict the server's Claude and ChatGPT subscriptions to these exact account IDs, comma-separated. An empty value disables access. When unset, admins have access in accounts mode and all authenticated proxy users have access in proxy mode |
| `LEGACY_USERS` | none | `email=folder` pairs: a new account for that email keeps `users/<folder>` |
| `SMTP_URL`, `MAIL_FROM` | unset, `Stupen <info@subcult.tv>` | Mail for sign-in links; `log` prints links instead (testing) |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` | unset | GitHub sign-in; callback `PUBLIC_ORIGIN` + `BASE_PATH` + `/auth/github/callback` |
| `CLIENT_IP_HEADER` | unset | Header with the client address from a trusted proxy, for rate limits (e.g. `cf-connecting-ip`) |
| `STUDY_DATA_DIR` | `~/.local/share/study-coach` | Tracks, lessons, materials, prompts, coach log |
| `STUDY_TOOLS_DIR` | `~/.local/share/study-coach-tools` | Sandbox tool installs (pytest venv) |
| `STUDY_SANDBOX` | `1` | `0` runs checks without bubblewrap |
| `CLAUDE_MODEL`, `CODEX_MODEL` | CLI default | Model overrides for the server logins |
| `RUNNER_URL`, `RUNNER_TOKEN` | unset | Send all learner code to the runner agent in its VM (see `deploy/runner-vm/README.md`) |
| `SECRET_KEY_FILE` | `<data>/secret.key` | 32-byte key (base64) that encrypts stored API keys; created on first use. Back it up with the data folder |
| `ALLOW_PRIVATE_ENDPOINTS` | off | `1` lets OpenAI-compatible connections use http and private addresses (Ollama on the same machine). Only for copies whose users you trust |

`scripts/capture.ts` screenshots the main views from a running build, for visual review.

The working name was Study Coach. Runtime names keep it so existing installs keep their data: the data folder `~/.local/share/study-coach`, the `study-coach-*` Docker networks, images and labels, and browser storage keys.

## Layout

- `server/`
  - `index.ts` (routes)
  - `store.ts` (files on disk)
  - `jobs.ts` (plan, find and lesson generation)
  - `coach.ts` (coach prompts)
  - `runners.ts` (practice formats)
  - `sandbox.ts` (bubblewrap)
  - `containers.ts`, `environments.ts` and `egress-proxy.ts` (Docker environments)
  - `fetch.ts` and `extract.ts` (materials)
  - `prompts.ts` (prompt library)
  - `providers/` (the two CLIs)
- `web/src/`: React app
  - `Learn.tsx`
  - `Coach.tsx`
  - `Plan.tsx`
  - `Materials.tsx`
  - `Prompts.tsx`
  - `TrackForm.tsx`
- `container/`: helpers mounted read-only into containers at `/opt/study` (preview inliner, page renderer, Maven proxy settings).
- `environments/`: optional extra environment presets as JSON (same fields as the environment editor).
- `site/`: the static site for stupen.subcult.tv; `deploy/` serves it with nginx behind Caddy.
- `docs/marketing/`: product context and launch drafts.
- `skills/`: guidance every model call gets.
  - `learning-coach` is written for this app.
  - `write-plainly` and the language idiom files are copies from patstack, with their licence notices.

## Brand

The name, mark, colours and type come from the Stupen pack in SUBCULT's Studio (`studio/brands/stupen` in `subcult-tv`). The app and site use its tokens. The fonts (Manrope, Golos Text, Martian Mono) are under the SIL Open Font License; their texts are in `site/fonts/` and `web/public/fonts/`.

## Licence

Stupen is free software under the GNU Affero General Public License, version 3 only (`LICENSE`). If you run a modified copy for other people over a network, offer them its source. The files under `skills/` that came from other projects keep their MIT notices. Report security problems as described in `SECURITY.md`.

Coding workspace operations: [Run/Submit and private history](docs/workspace-execution.md),
[browser qualification](docs/workspace-qualification.md), and
[app/runner release and recovery](docs/workspace-rollout.md).
