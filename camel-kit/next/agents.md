# Supported AI agents

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

`camel-kit init --ai <target>` generates the project layout for one coding agent. All targets share the same Markdown skills; `init` adapts them with agent-specific traits and writes the agent’s native configuration, so the workflow is the same everywhere and only the way you invoke it differs.

   
| Agent | Init flag | Start the workflow | How the public skill is installed |
| --- | --- | --- | --- |
| Anthropic Claude Code | `--ai claude` | `/camel-start` | Native skill in `.claude/skills/` in the development snapshot. See [Claude skill discovery and upgrades](#claude-native-skills). |
| IBM Bob 2 (default) | `--ai bob2` | `$camel-start` in Bob Shell, `/camel-start` in Bob IDE | Native skill in `.bob/skills/`. Bob Shell lists it in `/skills`. Kit also writes legacy command stubs. |
| Google Antigravity | `--ai antigravity` | `/camel-start` or ask for `camel-start` by name | Native skill in `.agents/skills/`. |
| OpenAI Codex CLI | `--ai codex` | `$camel-start` after trusting the repository | Native skill in `.agents/skills/`. Open `/skills` to browse. |
| GitHub Copilot CLI | `--ai copilot` | Ask Copilot to "Use the `/camel-start` skill" | Native skill in `.github/skills/`. |
| Pi | `--ai pi` | `/skill:camel-start` after `/trust` | Native skill in `.pi/skills/`. Kit also writes prompt shortcuts for every public skill except Ship. Use `/skill:camel-ship` to preserve quoted arguments. |
| Qwen Code | `--ai qwen` | `/camel-start` | Command stub in `.qwen/commands/`. Qwen loads `/camel-ship` from its native skill so it can dispatch Ship work. |
| OpenCode | `--ai opencode` | `/camel-start` | Command stub in `.opencode/commands/` loads the matching skill. |

The generated assets and the MCP configuration file of each target are listed in [the overview](index.md#agents). Every target gets two MCP servers by default _(development snapshot; released versions include all three)_ — `camel` (catalog, route validation, migration and security analysis) and `camel-knowledge` (documentation, CVE, release and component search) — with an optional third, `citrus` (test actions, endpoints and schemas), enabled via `--with-citrus-mcp`. All are configured as local JBang processes whose versions come from the Camel Kit distribution. See [MCP servers](mcp.md).

The pipeline skills delegate independent implementation and review tasks to fresh subagent contexts where the agent supports it. Where it does not, the skills run inline in the main session and record the missing isolation in their reports.

## Anthropic Claude Code

`init` writes `CLAUDE.md` (which points to `AGENTS.md`), the skills under `.claude/skills/`, project settings in `.claude/settings.json` and the MCP servers in `.mcp.json`. Start with `/camel-start`. During `/camel-execute`, independent tasks of the same wave are dispatched to parallel subagents with isolated context windows.

### Native skill discovery _(development snapshot only)_

Claude Code discovers the skills directly from `.claude/skills/<skill>/SKILL.md`; `init` no longer generates a second set of command files under `.claude/commands/`. The released 0.4.1 still writes those command stubs next to the skills.

-   The eleven public skills (`camel-start`, `camel-brainstorm`, `camel-migrate`, `camel-plan`, `camel-execute`, `camel-validate`, `camel-ship`, `camel-knowledge`, `camel-debug`, `camel-citrus` and `camel-prototype`) carry `user-invocable: true` in the generated copy, so each one is available as `/camel-*`.
    
-   Each public skill has a `description` that states when to use it. Claude Code may use that description to select a skill from the conversation, but the selection is the model’s decision and is not guaranteed; invoke the skill by name when you need a specific stage.
    
-   The four internal skills (`camel-design`, `camel-implement`, `camel-test` and `camel-verify`) carry `user-invocable: false` and `disable-model-invocation: true`. They are not listed as commands and the model does not select them on its own. The pipeline skills still reach their guides by reading the files.
    

### Upgrading an existing workspace _(development snapshot only)_

Regenerate a workspace created by an earlier Camel Kit from the project root, then restart Claude Code:

```bash
camel-kit init --here --ai claude --force
```

Run with `--dry-run` first to see which skills and commands will change. For recovery after losing the project configuration, see [Upgrading from 0.4.1 and earlier](getting-started.md#_upgrading_from_0_4_1_and_earlier).

-   From 0.4.0 or 0.4.1, the command above updates stock skills and removes the nine stock command stubs. Kit removes `.claude/commands/` if deleting the last stock stub leaves it empty. A customized skill stays in place. Compare its `.proposed` file under `.camel-kit/conflicts/catalog/claude/skills/`. To accept the selected skills as a group, add `--replace .claude/skills`.
    
-   Kit reports edited retired stubs. Claude Code gives a skill precedence over a command with the same name. Review the old stub and move it out of `.claude/commands/` to retire it from the command inventory. See [Claude Code skill precedence](https://code.claude.com/docs/en/skills#resolve-skills-that-share-a-name).
    
-   `init` stops before it writes anything when `.claude`, one of the Claude directories it manages or the legacy `.claude/commands` path is a symbolic link. The error names the link; replace it with a real directory and run `init` again.
    
-   `camel-kit doctor` accepts a configuration that still records `agent.folder=.claude/commands`, so a workspace that has not been regenerated yet is not reported as broken for that reason.
    

## IBM Bob 2

Use `--ai bob2` for both Bob Shell and Bob IDE; the generated assets are verified with Bob Shell 2.0.2 and Bob IDE 2.1.0. `init` writes `.bob/custom_modes.yaml`, rules, the shared skills under `.bob/skills/`, scoped agent presets under `.bob/agents/`, the role personas under `.bob/personas/` and the MCP servers in `.bob/mcp.json`.

In Launcher mode, Kit sets each Bob MCP server’s `cwd` to `.`, which Bob IDE resolves against the open workspace. In Bob Shell, start from the project root, open `/skills` or type `$camel-`, and select one of the eleven public skills: `camel-start`, `camel-brainstorm`, `camel-migrate`, `camel-plan`, `camel-execute`, `camel-validate`, `camel-ship`, `camel-knowledge`, `camel-debug`, `camel-citrus` and `camel-prototype`. Enter the request after the skill name:

```
$camel-migrate MuleSoft flows in src/main/mule
```

Bob Shell’s native skill picker uses `$camel-*`; its `/` picker holds built-in commands and MCP prompts, so a `/camel-*` name in this documentation corresponds to a `$camel-*` skill there. Bob IDE exposes the same skills as `/camel-*`. Legacy command stubs stay installed for compatibility. The four internal helper skills are hidden.

If a public skill does not appear in the picker, run `camel-kit doctor`: it reports each affected `SKILL.md` as `FAIL` with regeneration instructions. For example, to restore the generated validation skill after reviewing your local edits, run `camel-kit init --here --ai bob2 --force --replace .bob/skills/camel-validate/SKILL.md` and restart Bob.

## Google Antigravity

Install Antigravity following [Google’s getting-started guide](https://antigravity.google/docs/getting-started), then:

```bash
camel-kit init my-integration --ai antigravity
```

`init` writes `AGENTS.md`, the skills under `.agents/skills/`, three custom agents under `.agents/agents/` (`camel-worker` with file and sandboxed command tools, `camel-reviewer` with read and search tools plus the inherited MCP access, `camel-ship-worker` with read and search tools for Ship stages), the role personas under `.agents/camel-kit-personas/` and the MCP servers in `.agents/mcp_config.json` (two by default; three with `--with-citrus-mcp`). Open the project root in Antigravity and invoke `/camel-start` in the CLI, or ask it to use the `camel-start` skill by name; `/skills` lists the native skills and `/mcp` the connections. Launcher-mode MCP startup in Antigravity IDE is unverified. The generated Java command resolves its source file relative to the project root.

The primary conversation owns questions, approvals, orchestration and report writes, and dispatches independent tasks with the native `invoke_subagent`; the children inherit the workspace permissions and MCP servers. Tool calls stay subject to Antigravity’s permissions: Camel Kit generates no auto-approval policy. Reinitialization preserves unrelated MCP servers, settings and comments in `mcp_config.json`, which must contain a JSON object (`{}` when empty).

## OpenAI Codex CLI

```bash
camel-kit init my-integration --ai codex
cd my-integration
codex
```

`init` writes `AGENTS.md`, the skills under `.agents/skills/`, the custom agent roles under `.codex/agents/` (planner, implementer, tester, validator, migrator, catalog researcher and security reviewer; the development snapshot adds a Ship worker) and the MCP servers in `.codex/config.toml` (two by default; three with `--with-citrus-mcp`). It does not create `.codex/commands/`: Codex discovers the skills directly, so you start with `$camel-start` after trusting the repository, and inspect skills with `/skills` and servers with `/mcp`. In installed skill Markdown, Kit rewrites explicit skill mentions such as `/camel-debug` to `$camel-debug`. File paths and Markdown link destinations keep their original spelling.

Codex loads the repository `.codex/` configuration only for trusted projects. Review the repository before trusting it; until then the custom agents and the MCP servers are not active. The setup stays repository-scoped: Camel Kit does not edit `~/.codex/config.toml`, credentials or login state, generates no hooks, and does not loosen the sandbox or the approval policy. Keep the sandbox enabled and grant only the narrow approval needed when a command is blocked: repository trust lets the project configuration load, it is not a reason to approve every command. Each generated MCP server table carries an exact tool allowlist and `default_tools_approval_mode = "prompt"`. If `.codex/config.toml` already exists with valid unrelated settings they are preserved; invalid TOML or a conflicting server table makes `init` fail without changing the file.

`camel-kit doctor` validates the TOML, the server tables and their allowlists, the prompt approval defaults, the skills, the required custom-agent fields and the read-only sandbox of the research and security agents.

## GitHub Copilot CLI

`init` writes `.github/copilot-instructions.md`, the skills under `.github/skills/`, the custom agents under `.github/agents/`, the MCP servers in `.github/mcp.json` and a safety hook in `.github/hooks/camel-kit-safety.json` that denies destructive or secret-sensitive shell commands while leaving the normal permission prompts in place. Start Copilot CLI from the repository root and confirm folder trust after reviewing the generated config. Start by asking Copilot to "Use the `/camel-start` skill"; `/skills list` shows the project skills.

## Pi

```bash
camel-kit init my-integration --ai pi
cd my-integration
pi install npm:pi-mcp-adapter@2.11.0
```

`init` writes `AGENTS.md`, the skills under `.pi/skills/`, prompt templates under `.pi/prompts/`, `.mcp.json` for `pi-mcp-adapter`, and a guard extension (`.pi/extensions/camel-kit-guard.ts` with its JSON policy). In Pi, trust the project with `/trust`, then run `/skill:camel-start`. Headless checks must use `pi -a`.

Pi has no native subagents: the pipeline runs in the main session and records the missing isolation. For isolated read-only research, start a separate Pi session with constrained tools, for example `pi --tools read,grep,find,ls`, and bring the findings back.

## Qwen Code

`init` writes `QWEN.md`, the commands under `.qwen/commands/`, the skills under `.qwen/skills/`, five bounded leaf agents under `.qwen/agents/` (implementer, reviewer, tester, validator, ship-worker), the personas under `.qwen/camel-kit-personas/` and the MCP servers in `.qwen/settings.json`. Start with `/camel-start`. Interviews, approvals and phase handoffs stay in the primary session; only bounded work goes to the leaf agents. Eligible sessions relay Ship controller stages to the read-only `camel-ship-worker` named agent via `--backend qwen-native`; the worker returns structured results and artifact proposals without editing files or calling MCP tools.

## OpenCode

`init` writes `AGENTS.md`, the commands under `.opencode/commands/`, the skills under `.opencode/skills/`, the agent definitions under `.opencode/agents/`, the personas under `.opencode/camel-kit-personas/` and the MCP servers in `opencode.json`. Start with `/camel-start`. When a project configuration already exists (`opencode.json`, `opencode.jsonc`, or the same files under `.opencode/`), `init` preserves unrelated settings, permissions and MCP servers and writes its own entries to the highest-precedence file; invalid or conflicting configuration fails before any file is changed. The generated executor can delegate to allowlisted child agents one level deep; you can also address them directly with the `@agent-name` syntax.

### MCP permissions and headless mode

The generated `opencode.json` uses OpenCode’s permission model with rule-order precedence: wildcards first, then exact grants. Wildcard fallbacks (`camel_*: "ask"`, `camel-knowledge_*: "ask"`, `citrus_*: "ask"` when enabled) ensure any unlisted tools require approval, while exact `"allow"` permissions for each MCP tool listed in the workflow manifest follow (e.g., `camel_camel_catalog_component_doc`, `camel-knowledge_camel_docs_search`, `citrus_citrus_catalog_actions`). By default, 38 tools are explicitly granted exact `"allow"` permissions (33 from `camel`, 5 from `camel-knowledge`); with `--with-citrus-mcp`, 46 tools receive exact grants (adding 8 from `citrus`). These tools are read-only operations (catalog lookups, documentation search, route validation, migration analysis, test actions) with no file writes or shell execution, making them safe to allow without user approval.

OpenCode matches permission rules in declaration order. Wildcard rules must appear first so that exact grants can override them. This order ensures that listed tools receive `"allow"` while unlisted tools from the same server fall back to `"ask"`.

This permission model enables **headless execution** (scripts, CI, `opencode run "..."`) without requiring the `--auto` flag, which would approve all operations including shell commands. In headless mode, OpenCode rejects permission requests configured as `"ask"` with `auto-rejecting`, causing MCP calls to fail and preventing Iron Law 1 (MCP catalog verification) from being followed. The exact allow-list ensures that only verified read-only tools run automatically, while unknown tools default to asking.

Each MCP server is configured with `"timeout": 120000` (2 minutes). This allows first-run initialization when JBang downloads the server runner JARs (`camel-jbang-mcp`, `camel-kit-knowledge-mcp`, `citrus-mcp-server`), which can exceed the OpenCode default 30-second timeout.

**Permission override for interactive approval:**

To require approval for specific tools, set them to `"ask"` in a higher-precedence file (`.opencode/opencode.json` or `opencode.jsonc`). The generator preserves these restrictions during regeneration with `init --force`:

```json
{
  "permission": {
    "camel_camel_validate_route": "ask",
    "camel_camel_validate_yaml_dsl": "ask"
  }
}
```

To require approval for all MCP tools, place namespace wildcards at the end of the permission object so they override the generated exact grants:

```json
{
  "permission": {
    "camel_*": "ask",
    "camel-knowledge_*": "ask",
    "citrus_*": "ask"
  }
}
```

**Headless execution with custom restrictions:**

For headless runs with restricted permissions, either pass `--auto` to approve all operations (not recommended for CI/production), or place specific tool restrictions in a higher-precedence file before running. The generator preserves explicit restrictions from any configuration file during regeneration.

### Ship backend

OpenCode supports the native Ship backend. Eligible sessions that have the `subagent` tool available and the `camel-ship-worker` agent installed (generated by `init` under `.opencode/agents/`) dispatch controller tasks to a read-only worker child; the worker has `edit: deny`, `bash: deny` and `subagent: deny` permissions and denies all inherited MCP server tools via per-server glob rules. The `/camel-ship` command stub in `.opencode/commands/` is the entry point; the native skill handles dispatch and falls back to the existing CLI model when native dispatch is unavailable.

## Retired targets

Camel Kit 0.4.0 replaced the `gemini` target with Google Antigravity and removed IBM Bob v1. Reinitialize an existing project from its root with the replacement target, then check it:

```bash
# Former Gemini target
camel-kit init --here --ai antigravity --force

# Former IBM Bob v1 target
camel-kit init --here --ai bob2 --force

camel-kit doctor
```

Before reinitializing, `.agents/mcp_config.json` must be valid JSON without duplicate keys (`doctor` reports duplicates as failures), and `AGENTS.md`, `GEMINI.md` and everything under `.agents/` must be real files or directories, so replace symbolic links first; these checks run before any project file is changed. `--force` replaces the generated skills and the Camel Kit block in `AGENTS.md` ([Existing projects](getting-started.md#existing-project)), so preserve custom additions to the skills first; custom project rules can live in `GEMINI.md`, which Antigravity also reads. Antigravity reinitialization removes the four old Camel Kit `@.gemini/...` imports from `GEMINI.md` and keeps custom text, imports and other `.gemini/` files. Move custom MCP servers from `.gemini/settings.json` to `.agents/mcp_config.json` using Google’s MCP schema, and custom skills from `.gemini/skills/<name>/` to `.agents/skills/<name>/`. Bob 2 reinitialization replaces the generated gate skills and modes with the shared pipeline and native subagents, removing only the known obsolete Bob v1 mode-rule files.

## Claude MCP approvals

Fresh and regenerated Claude workspaces pre-approve only the explicit MCP tools listed in the workflow manifest. Other server tools remain visible and require Claude Code permission. Regenerate older workspaces to replace overly-broad wildcard grants; review user-level settings separately. The generated Read and Maven command grants retain their existing behavior.

## Generated path checks

Initialization checks generated paths before writing. Checks cover generated leaves and their ancestors, plus Camel-owned skill, shared-guide and template subtrees. Unrelated worktrees (including `.claude/worktrees`), custom skills, and existing data links are left alone. Fresh generated files use normal umask permissions; replacing an existing file preserves its POSIX mode. Replace symbolic links inside the managed paths with real files or directories before running init; this includes links at generated file destinations. The explicitly selected project directory may itself be an alias. Existing unrelated project directories are not treated as generated outputs.

Catalog, Citrus and Forage cache versions must be single safe path components. Citrus and Forage refuse linked cache ancestors and output paths, so an existing workspace cannot redirect extraction or generated quick references outside the chosen destination.