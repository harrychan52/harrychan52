<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/neofetch-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/neofetch-light.svg" />
  <img alt="lazywolf@github:~$ neofetch --profile" src="./assets/neofetch-dark.svg" width="100%" />
</picture>

<br />

### `$ whoami`

**AI Agent Application Engineer** building reliable **multi-agent orchestration**, **agent harnesses**, and **developer-facing AI tooling**.  
Focused on context engineering, agent protocols & tool execution (`MCP` / `Skills` / `Hooks`), and deterministic behavior across local CLI and remote runtimes.

---

### `$ gh pr list --repo stablyai/orca --author harrychan52 --state merged`

Selected open-source contributions to [**`stablyai/orca`**](https://github.com/stablyai/orca) — an open-source runtime for orchestrating fleets of coding agents (Claude Code, Codex, Grok, Antigravity). 17 merged so far, one of them co-authored:

| PR | Scope | Summary |
| :--- | :--- | :--- |
| [`#81650`](https://github.com/stablyai/orca/pull/81650) | `git` | Report "Lint failed" only when the linter itself failed, not when a later hook step did |
| [`#81649`](https://github.com/stablyai/orca/pull/81649) | `github` | Show why a merged PR can't be closed instead of reading words in its title as a network or rate-limit error |
| [`#81460`](https://github.com/stablyai/orca/pull/81460) | `terminal` | Link each address in a comma-separated URL list such as `ALLOWED_ORIGINS=…` |
| [`#81459`](https://github.com/stablyai/orca/pull/81459) | `native-chat` | Keep literal `~`, `*` and `__` in subagent previews, so `ls ~/notes/*.md` stays intact |
| [`#78207`](https://github.com/stablyai/orca/pull/78207) | `bots` | List only the projects on the bot's own host when linking a project |
| [`#69376`](https://github.com/stablyai/orca/pull/69376) | `notifications` | Keep macOS notification click navigation working after the 5-minute TTL expires |
| [`#65490`](https://github.com/stablyai/orca/pull/65490) | `terminal` | Trigger Enter reliably once Claude Code collapses long pasted prompts into chips |
| [`#64612`](https://github.com/stablyai/orca/pull/64612) → [`#65045`](https://github.com/stablyai/orca/pull/65045) | `serve` | Prevent second-launch window activation on serve's own headless Linux Xvfb runtime *(co-authored & merged)* |
| [`#64406`](https://github.com/stablyai/orca/pull/64406) | `codex` | Link user skills cleanly over `skills/.system` in managed Codex homes with cross-platform symlink/junction guards |
| [`#64218`](https://github.com/stablyai/orca/pull/64218) | `checkpoints` | Sweep stale `.git` checkpoint index locks and enforce bounded recovery timeouts |
| [`#63914`](https://github.com/stablyai/orca/pull/63914) | `orchestration` | Propagate model and reasoning effort settings across retained worker follow-ups |

<details>
<summary>6 more merged PRs</summary>
<br />

| PR | Scope | Summary |
| :--- | :--- | :--- |
| [`#81458`](https://github.com/stablyai/orca/pull/81458) | `agent-session` | Show a link's words instead of raw Markdown in the message rail's reply preview |
| [`#80031`](https://github.com/stablyai/orca/pull/80031) | `docs` | Keep a Google Docs table row whole when a cell contains a line break |
| [`#80026`](https://github.com/stablyai/orca/pull/80026) | `tabs` | Name a tab after the first item of a numbered prompt instead of just "1" |
| [`#69587`](https://github.com/stablyai/orca/pull/69587) | `markdown` | Give the whole blockquote line the theme's quote style, not only the `>` marker |
| [`#69574`](https://github.com/stablyai/orca/pull/69574) | `settings` | Hide a Remove action that could only fail for servers Orca manages over SSH |
| [`#64972`](https://github.com/stablyai/orca/pull/64972) | `plugins` | Keep setting controls anchored in place when the Reset button appears |

</details>

---

### `$ cat ~/.config/agent-stack.toml`

```toml
[agent_architecture]
orchestration = ["Multi-Agent Fleets", "Subagent & Worker Lifecycle", "Human-in-the-Loop"]
harness       = ["Context Engineering", "Agent Skills & Hooks", "Checkpoint & Recovery"]
protocols     = ["MCP (Model Context Protocol)", "Tool / Function Calling", "AI SDK"]

[models_and_runtimes]
frontier_llms = ["Claude", "GPT / Codex", "Gemini", "Grok"]
coding_agents = ["Claude Code", "Codex CLI", "Antigravity CLI", "Orca"]
execution     = ["CLI Sandboxes", "Headless Xvfb / Remote SSH", "Cross-Platform Runtimes"]

[reliability]
evaluation    = ["Agentic Evals", "Deterministic Harness Tests", "Edge-Case Guardrails"]
ethos         = "reliable harnesses, tight context, zero magic"
```

---

### `$ ls ~/links`

- **GitHub** — [`github.com/harrychan52`](https://github.com/harrychan52)
- **Lab** — [`github.com/lazywolf-labs`](https://github.com/lazywolf-labs)
- **Open-Source PRs** — [`stablyai/orca · author:harrychan52`](https://github.com/stablyai/orca/pulls?q=is%3Apr+author%3Aharrychan52)
<!-- Uncomment to add your blog or contact links:
- **Blog** — [`your-blog.dev`](https://your-blog.dev)
- **Email** — [`you@example.com`](mailto:you@example.com)
-->
