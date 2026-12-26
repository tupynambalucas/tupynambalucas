<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Profile Renderer Agent Context Router (`@profile/renderer`)

Layer-2 bounded context router for `@profile/renderer`, the dynamic asset generation and document compilation engine producing GitHub profile SVG statistics cards and templated Markdown documents.

## Verification Commands (Commands-First)

```bash
pnpm --filter @profile/renderer typecheck
pnpm --filter @profile/renderer lint
pnpm --filter @profile/renderer generate
```

## Architectural Boundaries & Ubiquitous Language

| Term       | Definition                                                          | Forbidden Synonyms   |
| :--------- | :------------------------------------------------------------------ | :------------------- |
| `Pipeline` | Registered module executing a single document compilation workflow  | task, job, process   |
| `Renderer` | Engine compiling metadata and templates into SVG or Markdown output | generator, compiler  |
| `Template` | A `*.template.*` source file containing interpolation placeholders  | source, layout       |
| `Card`     | Generated SVG file representing a visual GitHub stats visualization | image, badge, widget |

- **Design Token Binding**: Text styles, layout dimensions, and palette colors MUST resolve from `@profile/assets`.
- **Exclusion Filters**: `EXCLUDE_REPOS`, `EXCLUDE_LANGS` (CSV or JSON array globs), and `EXCLUDE_PRIVATE` filter repositories and languages via [`src/utils/glob.ts`](./src/utils/glob.ts).

## Navigation Table

| Structural Unit              | Path                                                           | Responsibility                                                                           |
| :--------------------------- | :------------------------------------------------------------- | :--------------------------------------------------------------------------------------- |
| **Package Documentation**    | [`README.md`](./README.md)                                     | PAT setup, orphan `generated` branch runbook, exclusions, and scripts.                   |
| **Orchestration Entrypoint** | [`src/index.ts`](./src/index.ts)                               | Discovers and executes all registered compilation pipelines.                             |
| **GitHub API Client**        | [`src/clients/github.ts`](./src/clients/github.ts)             | GraphQL and REST client with retries and backoff handling.                               |
| **Runtime Config & Schemas** | [`src/config/env.config.ts`](./src/config/env.config.ts)       | Environment loader validated by Zod schemas in [`src/schemas/`](./src/schemas/).         |
| **Compilation Pipelines**    | [`src/pipelines/`](./src/pipelines/)                           | Modular `readme`, `conduct`, and `license` pipelines ([spec](./references/pipeline.md)). |
| **SVG Renderers & Utils**    | [`src/renderers/stats-card.ts`](./src/renderers/stats-card.ts) | SVG stats card compiler, interpolator, and glob matcher in [`src/utils/`](./src/utils/). |

## Operational & Security Guardrails

- **Fine-Grained PAT Hygiene**: `RENDERER_GH_PAT` requires `Contents: read/write`, `Metadata: read-only`, and `Email: read-only`; never commit plaintext tokens or `.env` files.
- **Modular Pipeline Contract**: Every compilation target MUST adhere to [`references/pipeline.md`](./references/pipeline.md) and name source templates `*.template.*`.
- **Base64 Font Inlining**: Inline base64-encoded Nunito fonts inside generated SVGs to bypass GitHub image sandboxing.
- **Orphan Branch Prerequisite**: The remote `generated` orphan branch MUST exist to host compiled SVG cards under `cards/`.

## Architectural Plans & Dual-Storage Matrix

- Execution plans in `pt-BR` reside under `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` and are mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `router-architect`, `readme-architect`, `readme-auditor`, `developer-profile-architect`.
