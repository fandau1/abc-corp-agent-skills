# ABC Corp Coding — Agent Plugin

> Test project for tryout vercel skills

One installable [Agent Plugin](https://agent-plugins.org) bundling ABC Corp's coding skills.
Each skill is a standard [Agent Skill](https://agentskills.io) folder under `skills/`.

## Contents

```
.
├── plugin.json                                  # plugin manifest (Agent Plugins 1.0)
└── skills/
    ├── abc-corp-coding-core/
    │   ├── SKILL.md                             # language-agnostic enterprise baseline
    │   └── references/
    │       ├── pr-and-review.md
    │       ├── security-checklist.md
    │       └── testing-strategy.md
    ├── abc-corp-coding-react/
    │   ├── SKILL.md                             # React front-end standards
    │   └── references/
    │       ├── accessibility-checklist.md
    │       ├── hooks-and-state-patterns.md
    │       ├── performance-checklist.md
    │       ├── project-structure.md
    │       └── testing-patterns.md
    └── abc-corp-coding-csharp-api/              # category folder (no SKILL.md here)
        ├── abc-corp-coding-csharp-api-core/SKILL.md
        ├── abc-corp-coding-csharp-api-endpoints/SKILL.md
        ├── abc-corp-coding-csharp-api-data-access/SKILL.md
        ├── abc-corp-coding-csharp-api-security/SKILL.md
        ├── abc-corp-coding-csharp-api-testing/SKILL.md
        ├── abc-corp-coding-csharp-api-resilience-observability/SKILL.md
        └── abc-corp-coding-csharp-api-configuration-devops/SKILL.md
```

## Skills

| Skill | Description |
| --- | --- |
| `abc-corp-coding-core` | Git workflow, code review, testing strategy, secure coding, dependencies, observability, deployment readiness, definition of done. |
| `abc-corp-coding-react` | Corporate React stack (Vite, TypeScript, Biome, TanStack Query, TanStack Router, Axios, MUI, always-on i18n, Jest + RTL), WCAG 2.1 AA, and a 60% coverage floor. |
| `abc-corp-coding-csharp-api-core` | .NET 8 C# API stack, Clean Architecture solution structure, build/style conventions, review checklist. |
| `abc-corp-coding-csharp-api-endpoints` | Minimal APIs, versioning, OpenAPI, FluentValidation filter, Result pattern, ProblemDetails. |
| `abc-corp-coding-csharp-api-data-access` | EF Core 8 + PostgreSQL: configurations, migrations, projections, concurrency, transactions. |
| `abc-corp-coding-csharp-api-security` | OIDC/JWT auth, policy + resource authorization (BOLA-safe), rate limiting, CORS, OWASP API Top 10. |
| `abc-corp-coding-csharp-api-testing` | xUnit, WebApplicationFactory, Testcontainers PostgreSQL, NSubstitute, 70% coverage floor. |
| `abc-corp-coding-csharp-api-resilience-observability` | IHttpClientFactory, resilience, Serilog, OpenTelemetry, health checks. |
| `abc-corp-coding-csharp-api-configuration-devops` | Options pattern, secrets, Dockerfile, CI/CD. |

> The C# API skill is split into 7 focused skills under a category folder
> `skills/abc-corp-coding-csharp-api/`. That folder has **no** `SKILL.md` of its own, so the
> skills CLI discovers the 7 sub-skills inside it (a shallower `SKILL.md` would shadow them).

## Install

### With the skills CLI

```bash
# List available skills in this repo
npx skills add <your-org>/abc-corp-agent-skills --list

# Install everything
npx skills add <your-org>/abc-corp-agent-skills --all

# Install a single skill by name
npx skills add <your-org>/abc-corp-agent-skills --skill abc-corp-coding-core
npx skills add <your-org>/abc-corp-agent-skills --skill abc-corp-coding-react

# Install the whole C# API family (all 7 sub-skills)
npx skills add <your-org>/abc-corp-agent-skills --skill 'abc-corp-coding-csharp-api*'
```

Useful flags: `-g` installs globally (user-wide) instead of project scope; `-a github-copilot`
targets a specific agent; `--list` previews without installing.

Replace `<your-org>` with the GitHub owner of this repository once it is pushed.

### With VS Code (Agent Plugin)

Open **Chat: Open Customizations** and install this plugin from its Git repository or local
folder. The plugin (`plugin.json`) delivers all skills in one action.

### Manually

Copy a skill folder into the consuming repository's `.github/skills/` (project scope) or
`~/.copilot/skills/` (personal scope). The folder name must match the `name` field in `SKILL.md`.
