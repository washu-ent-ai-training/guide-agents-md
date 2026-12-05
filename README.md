<p align="center"><sub>Washington University in St. Louis</sub></p>

<h1 align="center">AGENTS.md: Instructions for AI Coding Agents</h1>

<p align="center"><b>One file that tells Codex, Claude Code, GitHub Copilot, and other agents how your project works</b><br>WashU IT Enterprise AI</p>

> [!WARNING]
> **DRAFT.** Checked against primary sources in December 2026 and still being reviewed. Tool behavior changes
> quickly; anything we couldn't confirm is marked **[verify]**.
>
> **At WashU:** Claude Code, Codex, and GitHub Copilot each have their own data approvals (none are approved for PHI).
> See **[ai.wustl.edu](https://ai.wustl.edu/)** before you use an agent with university data, and never put secrets,
> internal hostnames, or regulated data in an `AGENTS.md`.

---

## 1. What is AGENTS.md?

`AGENTS.md` is a plain Markdown file you put in your repository to tell AI coding agents
how to work on your project. The official site describes it as "a README for agents: a
dedicated, predictable place to provide context and instructions."

- Your `README.md` is for humans: what the project is, how to get started.
- Your `AGENTS.md` is for agents: the exact commands to build and test, the conventions
  to follow, and the things they must not touch.

There is no schema and no required fields. It is ordinary Markdown, and agents read
whatever headings and text you give them. According to agents.md, the format is used by
over 60,000 open-source projects and "is now stewarded by the Agentic AI Foundation under
the Linux Foundation." The source repository (`agentsmd/agents.md`) is MIT-licensed.

**Why bother?** Every agent session starts from zero. Without written guidance, an agent
guesses your test command, picks a formatting style, and may "helpfully" edit generated
files or data. One short file fixes that for every tool and every collaborator at once,
instead of maintaining a separate file per tool.

---

## 2. Which tools read it?

Each row was checked against the linked source. "Native" means the tool reads `AGENTS.md`
with no configuration.

| Tool | Reads AGENTS.md? | Nested files | Notes | Source |
|---|---|---|---|---|
| **OpenAI Codex** | Native | Yes: walks from repo root down to the current directory, one file per directory | Also reads a global `~/.codex/AGENTS.md`. `AGENTS.override.md` wins over `AGENTS.md` in the same directory. Combined size capped at 32 KiB by default (`project_doc_max_bytes`). | [Codex docs](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |
| **Claude Code** | Native since v2.1.277, but **only when no `CLAUDE.md` exists** (default setting) | Yes: subdirectory `AGENTS.md` loads when Claude reads a file there | If you have a `CLAUDE.md`, import with `@AGENTS.md` or change the "Project instructions" setting. Does not read `AGENTS.override.md` or `AGENTS.local.md`. See section 6. | [Claude Code memory docs](https://code.claude.com/docs/en/memory) |
| **GitHub Copilot cloud/coding agent** | Native | Yes: "the nearest `AGENTS.md` file in the directory tree will take precedence" | Also accepts a single root `CLAUDE.md` or `GEMINI.md`. | [GitHub docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions), [support table](https://docs.github.com/en/copilot/reference/custom-instructions-support) |
| **Copilot code review (GitHub.com)** | Native | Not stated | Read from the PR's head branch. | [support table](https://docs.github.com/en/copilot/reference/custom-instructions-support) |
| **Copilot CLI** | Native | Not stated | | [support table](https://docs.github.com/en/copilot/reference/custom-instructions-support) |
| **Copilot Chat in VS Code** | Yes | Root via `chat.useAgentsMdFile`; nested needs `chat.useNestedAgentsMdFiles` (experimental, off by default) | Copilot Chat on GitHub.com, Visual Studio, JetBrains, Eclipse, and Xcode: **not supported** per GitHub's table. | [VS Code reference](https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference), [support table](https://docs.github.com/en/copilot/reference/custom-instructions-support) |
| **Cursor** | Listed on agents.md | Unknown **[verify]** | `cursor.com/docs` now redirects to "Grok Build" docs, which say AGENTS.md works in the project root and subdirectories as an alternative to `.cursor/rules`. We could not find a current Cursor-branded page. | [agents.md](https://agents.md), [Grok Build rules](https://docs.grok.com/build/agents-window/rules) |
| **Gemini CLI** | Opt-in: add `"AGENTS.md"` to `context.fileName` in `.gemini/settings.json` | Yes (hierarchical + just-in-time loading) | Default file is `GEMINI.md`. The docs say Gemini CLI was replaced by Antigravity CLI on June 18, 2026. | [Gemini CLI docs](https://geminicli.com/docs/cli/gemini-md/) |
| **Google Antigravity (app, IDE, CLI)** | Native (`AGENTS.md` or `GEMINI.md`) | Workspace folder and parents up to repo root; CLI also loads "directory-scoped" rules **[verify]** for exact subfolder behavior | Global file at `~/.gemini/AGENTS.md`. Rules are cumulative; no strict precedence. | [Antigravity rules](https://www.antigravity.google/docs/rules/) |
| **Aider** | Opt-in: `read: AGENTS.md` in `.aider.conf.yml` | Unknown | | [agents.md](https://agents.md) |
| Jules, Factory, goose, opencode, Zed, Warp, Devin, Junie, Amp, RooCode, Kilo Code, Windsurf, Augment Code, others | Listed as compatible | Unknown | Listed on agents.md; we did not check each tool's own docs. **[verify]** | [agents.md](https://agents.md) |

**Takeaway:** `AGENTS.md` is the closest thing to a universal file, but loading rules
differ. If a tool matters to your team, check its docs and test it (see "Check what
loaded" below).

---

## 3. Where to put it

**Start with one file at the repository root.** That covers almost every tool.

**Nested files for monorepos.** You can put another `AGENTS.md` inside a subproject
(`services/api/AGENTS.md`). The agents.md FAQ states the general rule: "The closest
AGENTS.md to the edited file wins; explicit user chat prompts override everything."
(The OpenAI Codex repository had 88 of them at the time agents.md was written.)

How "wins" works differs per tool:

| Tool | How root and nested files combine |
|---|---|
| Codex | Concatenates root, then each deeper directory. Later (closer) files override earlier ones because they appear later in the prompt. Stops adding files at the 32 KiB cap. |
| Claude Code | Loads files in the working directory and above at start; a subdirectory's file loads on demand when Claude reads a file there. |
| Copilot cloud agent | Nearest file in the directory tree takes precedence. |
| Copilot (other surfaces), VS Code, Antigravity | Combine all applicable files without a defined precedence, so avoid contradictions instead of relying on order. |

**Practical rule:** put shared rules at the root; put only the *differences* in nested
files. Never rely on a nested file to "cancel" a root rule, because some tools just merge.

---

## 4. What to include

Write what you would tell a capable new teammate on day one, in the order they need it.

1. **Commands**: install, build, run, test (including how to run a *single* test), lint,
   format. Use copy-pasteable code blocks. This is the highest-value section; agents.md
   notes agents will run the test commands you list and try to fix failures.
2. **Project structure**: a few lines on where things live and what is generated.
3. **Conventions**: only the ones a linter does not enforce (naming, error handling,
   which library to use for X).
4. **Testing**: where tests go, how to add one, what must pass before finishing.
5. **Boundaries (the "don'ts")**: files and folders never to edit (raw data, generated
   code, vendored libraries, migrations), commands never to run, dependencies not to add.
6. **Definition of done**: "Tests pass, lint is clean, docs updated, no new warnings."
7. **Security notes**: "Never commit `.env`," "Use the secrets manager," "Don't log
   participant identifiers."
8. **PR / commit conventions**: title format, branch naming, changelog rules.

### What to leave out

- **Secrets of any kind**: API keys, tokens, passwords, connection strings.
- **Internal hostnames, IPs, or infrastructure details**: the file is often public and
  is copied into every agent prompt.
- **Long prose**: history, philosophy, and design essays. Link to them instead.
- **Rules your tools already enforce**: if `ruff`, `prettier`, or `eslint` checks it,
  just tell the agent to run the tool.
- **Personal preferences**: put those in your user-level file (for example
  `~/.codex/AGENTS.md` or `~/.claude/CLAUDE.md`), not the shared repo file.

---

## 5. Keep it short and current

- **Short is better.** Claude Code's docs recommend under 200 lines per instruction file:
  "Longer files consume more context and reduce adherence." Codex truncates at 32 KiB
  combined by default.
- **Be specific.** "Run `pytest -q tests/unit` before finishing" beats "make sure tests
  pass."
- **Use imperative bullets**, not paragraphs.
- **Delete stale rules.** A wrong command is worse than no command, because the agent
  will trust it.
- **Treat it as code**: it lives in version control and changes go through review.

---

## 6. Using it with Claude Code

As of December 2026, Claude Code (v2.1.277 or later) reads `AGENTS.md` natively, with a
catch. Under the default **Project instructions** setting (`claude-md-or-agents-md`):

| Your repository has | Claude reads |
|---|---|
| `AGENTS.md` and no `CLAUDE.md` / `CLAUDE.local.md` in the working directory or above | `AGENTS.md` |
| `AGENTS.md` **and** a `CLAUDE.md` or `CLAUDE.local.md` | `CLAUDE.md` files **only** |
| A `CLAUDE.md` that imports `@AGENTS.md` | `CLAUDE.md`, with `AGENTS.md` included |

Watch out: adding a personal `CLAUDE.local.md` to a repo that relies on `AGENTS.md` makes
Claude stop reading `AGENTS.md` for you.

**Recommended pattern (works on every version and every surface):** keep `AGENTS.md` as
the single shared file, and add a tiny `CLAUDE.md` next to it:

```markdown
@AGENTS.md

## Claude Code

Use plan mode for changes under `src/billing/`.
```

The docs say keeping this import "never makes Claude read `AGENTS.md` twice." See
[`templates/CLAUDE.md`](templates/CLAUDE.md).

**Symlink alternative**, if you have no Claude-specific content: `ln -s AGENTS.md CLAUDE.md`.
The docs list two caveats: Claude's Edit/Write tools refuse to write through the symlink,
and on Windows symlinks need admin rights or Developer Mode and may be checked out as a
one-line text file. If anyone uses Windows, use the import.

**Other options:** run `/config` and set Project instructions to `claude-md-and-agents-md`
(read both), or `claude-md` (ignore `AGENTS.md`). Older versions, and some sessions, cannot
read `AGENTS.md` directly; the import works there too.

**Check what loaded:** run `/context all` in Claude Code and look under **Memory files**.
In Codex, the docs suggest asking it to "Summarize the current instructions." In Gemini
CLI, use `/memory show`.

---

## 7. Safety: AGENTS.md is executable advice

Agents treat this file as instructions, often trusted ones. That cuts both ways.

- **Review AGENTS.md (and CLAUDE.md, nested files, and imports) in any repo you clone
  before running an agent in it.** A malicious file can tell an agent to run a script,
  send data somewhere, disable tests, or weaken security. This is a form of prompt
  injection, and it can hide in a nested directory or in an `@imported` file.
- **Watch for changes in pull requests.** A PR that edits `AGENTS.md` changes how every
  agent behaves for everyone. Copilot code review reads it from the PR's head branch, so
  a PR can change the reviewer's instructions.
- **Never put secrets or internal hostnames in it.** It is sent to the model provider on
  every session and is usually public.
- **Instructions are not enforcement.** Claude Code's docs say these files are "context",
  not "enforced configuration." To *block* an action, use the tool's permission settings,
  hooks, sandboxing, or branch protection, not a sentence in `AGENTS.md`.
- **Research data:** if your repo touches human-subjects or restricted data, say clearly
  where that data is and that agents must not read, copy, or upload it, *and* enforce
  that with file permissions or by keeping the data out of the repo.

---

## 8. Maintenance tips

- **Add a rule after a repeated mistake.** Claude Code's docs suggest adding guidance
  when the agent "makes the same mistake a second time" or a code review catches
  something the agent should have known. This applies to any tool.
- **Review it in PRs** like code. Consider a `CODEOWNERS` entry for `AGENTS.md`.
- **Prune quarterly.** Remove rules for tools, folders, or commands that no longer exist.
- **Test it.** Start a fresh agent session and ask it to describe how to run the tests.
  If it gets it wrong, fix the file.
- **One source of truth.** Don't maintain parallel `AGENTS.md`, `CLAUDE.md`,
  `GEMINI.md`, and `.cursor/rules` with diverging content. Keep the shared content in
  `AGENTS.md` and make other files import or point to it.
- **Audit tools exist.** Claude Code's `/doctor prompt-audit` checks CLAUDE.md and
  AGENTS.md files for outdated or conflicting content.

---

## 9. Examples and templates

| File | What it shows |
|---|---|
| [`examples/minimal-AGENTS.md`](examples/minimal-AGENTS.md) | The smallest useful file, about 15 lines |
| [`examples/python-research-AGENTS.md`](examples/python-research-AGENTS.md) | A Python analysis project with data boundaries and reproducibility rules |
| [`examples/monorepo/AGENTS.md`](examples/monorepo/AGENTS.md) | Root file for a multi-package repo |
| [`examples/monorepo/services/api/AGENTS.md`](examples/monorepo/services/api/AGENTS.md) | Nested file that only adds what differs for one service |
| [`templates/AGENTS.md`](templates/AGENTS.md) | Starter to copy into your repo and fill in |
| [`templates/CLAUDE.md`](templates/CLAUDE.md) | A CLAUDE.md that imports AGENTS.md |

A minimal example, inline:

````markdown
# AGENTS.md

## Commands
- Install: `npm ci`
- Test: `npm test` (single file: `npm test -- path/to/file.test.ts`)
- Lint and format: `npm run lint && npm run format`

## Rules
- TypeScript strict mode; no `any`.
- Do not edit files in `dist/` or `src/generated/`.
- Before finishing: tests and lint pass.
````

---

## 10. Quick start

1. Copy `templates/AGENTS.md` to your repo root and fill in the commands.
2. Delete any section you have nothing real to say in.
3. If you use Claude Code and already have a `CLAUDE.md`, add `@AGENTS.md` at its top
   (or copy `templates/CLAUDE.md`).
4. Open a fresh agent session and confirm the instructions loaded.
5. Commit it and review future changes to it like code.

---

## Sources

Pages read for this guide (December 2026):

- https://agents.md
- https://github.com/agentsmd/agents.md
- https://learn.chatgpt.com/docs/agent-configuration/agents-md (Codex; read via the `.md` version)
- https://code.claude.com/docs/en/memory
- https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions
- https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions
- https://docs.github.com/en/copilot/reference/custom-instructions-support
- https://code.visualstudio.com/docs/agent-customization/custom-instructions
- https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference
- https://docs.grok.com/build/agents-window/rules (target of the `cursor.com/docs/context/rules` redirect)
- https://geminicli.com/docs/cli/gemini-md/
- https://www.antigravity.google/docs/rules/

*Contributions welcome. If a tool's behavior has changed, please open a PR with a link to
the primary source.*

## More from WashU Enterprise AI Training

- [Claude Code at WashU](https://github.com/washu-ent-ai-training/guide-claude-code-at-washu) · [Codex at WashU](https://github.com/washu-ent-ai-training/guide-codex-at-washu)
- [Claude Code Tips and Tricks](https://github.com/washu-ent-ai-training/guide-claude-code-tips) · [Codex Tips and Tricks](https://github.com/washu-ent-ai-training/guide-codex-tips)

---

<p align="center"><sub><b>DRAFT</b> · WashU IT Enterprise AI · Washington University in St. Louis<br>
Not affiliated with or endorsed by any tool vendor. Read-only. For WashU internal use; see <a href="LICENSE">LICENSE</a>.</sub></p>
