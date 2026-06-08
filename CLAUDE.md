# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A 90-minute hands-on workshop teaching students to deploy and iterate a Microsoft Foundry **hosted agent** using GitHub Copilot. Five labs (`Lab-0-setup` through `Lab-4-observability`); the main code is in `Lab-2-vibe-coding/`. The default scenario is a market/competitive research agent (`research-agent`), but Lab 2 is designed so students swap the persona/skills/tools for their own business.

Students **do not provision Azure infrastructure**. Instructors pre-create a shared Foundry account/project/model deployment and an ACR. Each student deploys a hosted agent named `research-agent-<STUDENT_SUFFIX>` into the shared project.

## Critical conventions

- **Single `.env` at repo root** (copy from `.env.example`). All scripts and the `azd deploy` postdeploy hook resolve credentials from it. Never write another `.env`; never duplicate values into `Lab-*/`.
- **`agent.yaml` and `agent.manifest.yaml` are generated** from `*.tpl` files by `Lab-2-vibe-coding/hooks/render-agent-yaml.ps1` (azd `prepackage` hook). They are gitignored. The hook substitutes `${STUDENT_SUFFIX}` only — azd substitutes other `${VAR}` references at deploy time. If you edit agent config, edit the `.tpl` files.
- **Never run `azd up` / `azd provision` / `azd down`.** This workshop only runs `azd deploy research-agent`. Students have no infra to provision.
- **Two non-overlapping credential paths, both required:**
  - SP (`AZURE_TENANT_ID` / `AZURE_CLIENT_ID` / `AZURE_CLIENT_SECRET`) → `azd auth login` + `azd deploy` + postdeploy role grants. Do **not** use `az login`.
  - `FOUNDRY_API_KEY` → all `chat-hosted.*` / `invoke-hosted.*` / `sanity-check.*` scripts hit Foundry directly via `api-key` header. No AAD/OAuth round-trip.
- **Don't touch other students' agents.** Only operate on `research-agent-<your STUDENT_SUFFIX>`. The shared Foundry account, project, model deployment, and ACR are read-only for students.

## Common commands

All paths assume repo root unless noted. Cross-platform variants live in `scripts/Windows/` (`.ps1`) and `scripts/macOSLinux/` (`.sh`).

### Deploy / verify hosted agent (Lab 1 / Lab 3)

```bash
cd Lab-2-vibe-coding
azd deploy research-agent                                     # build via ACR remote build, publish hosted agent
../scripts/macOSLinux/invoke-hosted.sh --prompt "ping"        # POST /responses with api-key, append to Lab-4 trace index
../scripts/macOSLinux/chat-hosted.sh                          # open local HTML chat UI with #cfg= prefilled
../scripts/macOSLinux/sanity-check.sh                         # verify .env + Foundry deployment + agent reachable + ACR push perms
```

The hosted agent URL format: `<endpoint>/agents/<agent-name>/endpoint/protocols/openai/responses?api-version=2025-11-15-preview`.

### Local dev (Lab 2)

```bash
cd Lab-2-vibe-coding
pip install -r requirements.txt                # includes agent-framework + agent-dev-cli (pre-release)
agentdev run src/research_agent/main.py --port 8087     # local /responses server using FoundryChatClient
agentdev inspect                                # MAF inspector
pytest                                          # unit tests for tools/ — uses Lab-2-vibe-coding/tests/conftest.py
pytest tests/unit/test_tools.py::test_web_search_falls_back_to_mock_when_forced  # single test
python scripts/lint-persona.py Lab-2-vibe-coding/personas/research-agent.md      # persona frontmatter / include check
```

`pytest` must run from `Lab-2-vibe-coding/` — `pyproject.toml` and `conftest.py` add the lab root to `sys.path` so `tools.*` / `src.shared.*` imports resolve.

### Observability (Lab 4)

```bash
./scripts/macOSLinux/invoke-hosted.sh --prompt "..."          # generate traffic; appends to Lab-4-observability/data/responses.jsonl
./Lab-4-observability/fetch-traces.sh --minutes 60 --interval PT5M   # SP→ARM token, pull Azure Monitor metrics → data/my-metrics.js
open Lab-4-observability/index.html                           # local dashboard reads data/my-metrics.js
```

### Mock mode (no network for tools)

Set `WORKSHOP_WEB_SEARCH_FORCE_MOCK=1` and/or `WORKSHOP_WEB_FETCH_FORCE_MOCK=1` to force the tools' built-in fixtures. Tests rely on this.

## Architecture

The hosted agent has three layers; only L3 is in this repo.

```
L3 Hosted agent container (Lab 2/3)
   src/research_agent/main.py builds an Agent(
       client = FoundryChatClient (via src/shared/client_factory.py, DefaultAzureCredential),
       instructions = load_persona("research-agent.md"),     # src/shared/persona.py expands {{include: ...}}
       context_providers = [SkillsProvider(FileSkillsSource([repo/skills]))],
       tools = [web_search, web_fetch, report_builder],      # @tool-decorated httpx-based functions
   )
   Served by ResponsesHostServer (agent_framework_foundry_hosting) on port 8088.

L2 Foundry server-side tools + model deployment    # instructor-managed
L1 Foundry account/project + shared ACR            # instructor-managed
```

**Personas, skills, tools are the iteration units** (the "vibe coding" loop in Lab 2):

- `personas/*.md` — soul/role/refusal policy. `shared/guardrails.md` is included via `{{include: ...}}` (expanded by `src/shared/persona.py`, scoped to the personas root).
- `skills/<name>/SKILL.md` — step-by-step procedures consumed by MAF `SkillsProvider`. Optional `scripts/*.py` are run via `src/shared/skill_runner.py` (sandboxed: path must stay inside skill dir, `.py` only, 60s timeout).
- `tools/*.py` — `@ai_function` (alias for `agent_framework.tool`) decorated async functions. They use `httpx` + emit OTel spans. `_shared/auth.py` holds shared credential helpers.

**Deploy pipeline** (`Lab-2-vibe-coding/azure.yaml`):

1. `prepackage` hook → `render-agent-yaml.ps1` renders `agent.yaml`/`agent.manifest.yaml` from `.tpl` with `${STUDENT_SUFFIX}`.
2. azd builds the Docker image via ACR **remote build** (Docker context is repo root `../..` so the image can import `tools/`, `src/`, etc. from outside the service dir).
3. `azure.ai.agents` extension registers the container as a hosted agent in the shared Foundry project.
4. `postdeploy` hook → `postdeploy-grant-roles.ps1` delegates to `scripts/Windows/grant-agent-runtime-roles.ps1`, granting the agent's per-version managed identity `AcrPull` (image pull) and `Azure AI User` (model access). Without these grants the container starts but model calls 403.

**Why two yamls:** `azure.yaml` is for azd (build/deploy). `agent.manifest.yaml` is the ContainerAgent schema the Foundry runtime consumes (protocols, resources, env). They both need `${STUDENT_SUFFIX}` baked in **before** the azd extension validates the `name` field, hence the prepackage hook.

## Copilot customizations (Lab 2)

`Lab-2-vibe-coding/.github/` ships chatmodes, instructions, and prompts that VS Code Copilot auto-loads when the workspace is `Lab-2-vibe-coding/`:

- `chatmodes/maf-agent.chatmode.md` (Chat dropdown)
- `instructions/maf-{tools,personas,skills}.instructions.md` (auto-injected when editing matching globs)
- `prompts/{persona,skill,tool,deploy}.prompt.md` (slash commands)

When working inside `Lab-2-vibe-coding/`, keep behavior aligned with these files — they encode the workshop's expected agent-driven workflow.

## Known footguns (see `Lab-2-vibe-coding/Lab-2-Tips.md` for the full incident log)

- **otel versions are pinned hard.** `src/research_agent/requirements.txt` uses `opentelemetry-*==1.40.0 / instrumentation==0.61b0` because `agent-framework-foundry-hosting → azure-ai-agentserver-core → microsoft-opentelemetry` hard-pins them. Loosening these causes pip to backtrack and time out the remote build. Do not switch to `>=`.
- **azd ≥ 1.25.2 + `azure.ai.agents` ≥ 0.1.37 required.** Older extension versions spawn an `azd auth token` subprocess that the Go SDK kills at 10s on slow networks (`signal: killed`). Check with `azd extension list --installed`.
- **Variable rename:** the extension now reads `FOUNDRY_PROJECT_ENDPOINT` / `FOUNDRY_PROJECT_ID` (in addition to `AZURE_AI_PROJECT_*`). Both are set in `.env.example`.
- **Model name must really exist** in the shared Foundry project. `DeploymentNotFound` only surfaces at runtime, not at deploy time. Default is `gpt-5.4-mini`.
- **`STUDENT_SUFFIX` validation:** alphanumeric + dashes, 1–48 chars, no leading/trailing dash (full agent name capped at 63). The render hook rejects invalid suffixes.
- **Postdeploy hook needs `AZURE_TENANT_ID` in azd env**, not just `.env`. Set with `azd env set AZURE_TENANT_ID <guid>` (it's a public GUID; the secret stays in `.env`).
- **`azd deploy` exit code 1 ≠ deploy failed.** The agent may already be `Done` and the postdeploy hook is what failed. Read the tail of the output.

## Localization

`README.md` (zh-CN), `README.zh-TW.md`, `README.en.md` exist for the root and every Lab. Keep edits in sync across all three when changing student-facing instructions.
