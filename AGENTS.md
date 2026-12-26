# Developer Profile Agent Context Router (`@tupynambalucas/profile`)

Layer-1 root context router for `@tupynambalucas/profile` (`tupynambalucas/tupynambalucas`), the special GitHub profile monorepo with automated SVG statistics card rendering and templated Markdown compilation.

## Verification Commands (Commands-First)

```bash
pnpm typecheck
pnpm lint
pnpm build
pnpm renderer:generate
```

## Architectural Boundaries & Ubiquitous Language

- **Special Profile Display Surface**: Root [`README.md`](./README.md) is rendered verbatim by GitHub on `github.com/tupynambalucas` and compiled from renderer templates; preserve its public profile branding layout.
- **Workspace Topology**: `renderer/` compiles GitHub GraphQL stats, SVG cards, and root legal/profile documents; `assets/` provides design tokens, brand icons, and vector cards consumed by `@profile/renderer`; `scripts/` holds Lefthook automation.
- **Orphan Asset Branch**: Compiled SVG cards (`overview.svg`, `languages.svg`) are published to the remote `generated` orphan branch under `cards/` for raw GitHub serving.

## Bounded Context Navigation

|  Layer  | Structural Unit                    | Context Router                               | Documentation                                | Responsibility                                                                 |
| :-----: | :--------------------------------- | :------------------------------------------- | :------------------------------------------- | :----------------------------------------------------------------------------- |
|  **1**  | **Profile Root (`.`)**             | [`AGENTS.md`](./AGENTS.md)                   | [`README.md`](./README.md)                   | Root monorepo orchestration and special GitHub profile display page.           |
|  **2**  | **Profile Renderer (`renderer/`)** | [`renderer/AGENTS.md`](./renderer/AGENTS.md) | [`renderer/README.md`](./renderer/README.md) | Dynamic SVG stats card renderer and Markdown template compilation engine.      |
| **Cfg** | **Design Assets (`assets/`)**      | Governed by this router                      | [`assets/README.md`](./assets/README.md)     | Design tokens, brand icons, and visual assets consumed by `@profile/renderer`. |
| **Cfg** | **Agent Workspace (`.agents/`)**   | [`.agents/AGENTS.md`](./.agents/AGENTS.md)   | [`.agents/AGENTS.md`](./.agents/AGENTS.md)   | Local agent configurations, hooks, and execution plans.                        |

## Operational & Security Guardrails

- **Personal Git Identity**: Commits MUST use `Tupynamba Lucas V. R.` (`tupynambalucas@gmail.com`) signed with `~/.ssh/github_tupynambalucas_ed25519.pub`.
- **Zero-Plaintext-Secret Invariant**: Never commit `RENDERER_GH_PAT` or `.env` files; use `renderer/.env.example` for local configuration and GitHub Actions Secrets in CI.
- **No Template Token Leakage**: Hardcode `Tupynambalucas` and `tupynambalucas.dev` in non-templated docs; restrict `%PROJECT_*%` placeholders strictly to `*.template.*` files.

## Architectural Plans & Dual-Storage Matrix

- Execution plans in `pt-BR` reside under `.agents/plans/{pending,backlog,completed,superseded}/<slug>/` and are mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `router-architect`, `readme-architect`, `readme-auditor`, `developer-profile-architect`, `plan-architect`.
