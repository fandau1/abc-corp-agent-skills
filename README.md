# ABC Corp Coding — Agent Skills

ABC Corp's coding standards packaged as installable [Agent Skills](https://agentskills.io), delivered as an [Agent Plugin](https://agent-plugins.org) ([`plugin.json`](./plugin.json)).

## Install

With the [skills CLI](https://skills.sh):

```bash
# Install everything
npx skills add fandau1/abc-corp-agent-skills --all

# Install one skill
npx skills add fandau1/abc-corp-agent-skills --skill abc-corp-coding-core

# Install skill react
npx skills add fandau1/abc-corp-agent-skills --skill abc-corp-coding-react

# Install the whole C# API family
npx skills add fandau1/abc-corp-agent-skills --skill 'abc-corp-coding-csharp-api*'

# Choose the agent style: GitHub Copilot
npx skills add fandau1/abc-corp-agent-skills --all -a github-copilot

# ...or Cursor
npx skills add fandau1/abc-corp-agent-skills --all -a cursor
```

Preview first with `--list`. Add `-g` to install user-wide (default is project scope). Pick a different agent with `-a <agent>`; if you omit it, the CLI auto-detects installed agents. Update later with `npx skills update`.

**VS Code:** open **Chat: Open Customizations** and install the plugin from this repository (or a local folder) — all skills come in one step.

**Manual:** copy a skill folder into `.github/skills/` (project) or `~/.copilot/skills/` (personal).

## Skills

| Skill | What it covers |
| --- | --- |
| `abc-corp-coding-core` | Language-agnostic baseline: git, review, testing, security, dependencies, observability, deployment, definition of done. |
| `abc-corp-coding-react` | React stack (Vite, TS, Biome, TanStack Query/Router, Axios, MUI, i18n, Jest + RTL), WCAG 2.1 AA, 60% coverage floor. |
| `abc-corp-coding-csharp-api-core` | .NET 8 C# API stack and Clean Architecture solution structure. |
| `abc-corp-coding-csharp-api-endpoints` | Minimal APIs, versioning, OpenAPI, FluentValidation, Result, ProblemDetails. |
| `abc-corp-coding-csharp-api-data-access` | EF Core 8 + PostgreSQL: configs, migrations, projections, concurrency. |
| `abc-corp-coding-csharp-api-security` | OIDC/JWT auth, policy/resource authorization, rate limiting, CORS, OWASP API Top 10. |
| `abc-corp-coding-csharp-api-testing` | xUnit, WebApplicationFactory, Testcontainers, NSubstitute, 70% coverage floor. |
| `abc-corp-coding-csharp-api-resilience-observability` | IHttpClientFactory, resilience, Serilog, OpenTelemetry, health checks. |
| `abc-corp-coding-csharp-api-configuration-devops` | Options pattern, secrets, Dockerfile, CI/CD. |

`abc-corp-coding-core` and `abc-corp-coding-react` ship deep-dive references alongside `SKILL.md` under `skills/<name>/references/`.

The C# API skills live under `skills/abc-corp-coding-csharp-api/` (a category folder with no `SKILL.md` of its own, so all 7 sub-skills are discovered).

## Update

When skills are installed with the skills CLI, the CLI records them in `skills-lock.json`
(which source commit they came from + a content hash). To pick up newer changes from this repo:

```bash
# 1. Check: is there a newer version? (read-only, changes nothing)
npx skills check

# 2. Update: download the newer version
npx skills update
```

Simple rules:

- **`check`** only reports. It exits with code `1` if updates (or local changes) are found — handy
  as a CI check.
- **`update`** fetches the newer version. By default it asks for the scope.
  - `npx skills update -p` → update project skills only
  - `npx skills update -g` → update global skills only
  - `npx skills update -y` → skip the prompt

Notes:

- Updates work for skills installed from a **Git source** (the lock stores the commit). Skills
  installed from a local folder have no upstream to update from.
- Local edits to an installed skill are detected as *local changes* and are not silently
  overwritten.
- Editing the skills in **this** repo is the change itself — commit and push, then consumers run
  `npx skills check` / `npx skills update`.
- To restore the exact versions recorded in `skills-lock.json` (teammates, CI), run
  `npx skills install`.
