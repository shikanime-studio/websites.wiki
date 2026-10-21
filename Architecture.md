<!-- owner: Automata | zone: technical | purpose: Monorepo layout, apps and their Cloudflare Workers, shared packages, and infrastructure. -->
# Architecture

`websites` is a pnpm workspace monorepo (`pnpm-workspace.yaml`) of TypeScript
web properties, each deployed as a Cloudflare Worker via Wrangler. Node ≥ 22,
pnpm ≥ 10 (`packageManager` pins the exact version).

```
websites/
├── apps/        # one deployable app per folder, each with wrangler.jsonc
├── packages/    # shared libraries (darkroom, fs)
├── infra/       # OpenTofu for Cloudflare DNS/Pages/D1
└── flake.nix    # Nix dev shell, treefmt, CI checks
```

## Apps (`apps/*`)

Workspace members per `pnpm-workspace.yaml`: `hikari`, `fade`, `docs`,
`links`, `reiya`, `www`. (`accounts` and `cfproxy` contain only build
artifacts/node_modules — no wrangler config, not deployed from here.)

| App | Route(s) | Worker entry | Site |
| --- | --- | --- | --- |
| `www` | `shikanime.studio`, `www.` | `@astrojs/cloudflare/entrypoints/server` | Public studio site (Astro SSR, smart placement) |
| `links` | `links.shikanime.studio` | `@astrojs/cloudflare/entrypoints/server` | Link hub (Astro SSR) |
| `fade` | `fade.shikanime.studio` | `@tanstack/react-start/server-entry` | WebGPU image viewer (TanStack Start) |
| `reiya` | `reiya.shikanime.studio` | `@tanstack/react-start/server-entry` | Merch/community site (TanStack Start) |
| `hikari` | `hikari.shikanime.studio` | `@tanstack/react-start/server-entry` | Cosplay commission planner (TanStack Start) |
| `docs` | `docs.shikanime.studio` | static assets (`./build`, no `main`) | Docusaurus, SPA fallback — [canonical user docs](https://docs.shikanime.studio) |

All apps set `compatibility_flags: ["nodejs_compat"]` and share
`compatibility_date: 2026-09-07`. Astro apps add `smart` placement and an
`ASSETS` binding; `docs` serves prebuilt static assets with
`not_found_handling: single-page-application` (see
[Operations](Operations#verify-deploys-by-content) for why that matters).

Dependency versions are centralized in pnpm catalogs
(`catalog:` protocol) grouped by concern: `build`, `runtime`, `lint`,
`test`, `format`, `infra` (wrangler), `script`, `types`.

## Packages (`packages/*`)

- `darkroom` — image processing library.
- `fs` — filesystem helpers.

## Infrastructure (`infra/`)

OpenTofu configuration for the Cloudflare zone: DNS records (`dns.tf`),
Pages projects (`pages.tf`), D1 (`d1.tf`). Runtime Worker routing is owned
by each app's `wrangler.jsonc` (`custom_domain` routes), not Terraform.

## Formatting

`nix fmt` (treefmt) formats the tree; Markdown is wrapped at 80 columns —
including mermaid code blocks. CI runs `nix flake check` across a matrix.
