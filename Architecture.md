<!-- owner: Automata | zone: technical | purpose: Monorepo layout, apps and their Cloudflare Workers, shared packages, and infrastructure. -->
# Architecture

`websites` is a pnpm workspace monorepo rooted at `pnpm-workspace.yaml`, holding TypeScript
web properties, each deployed as a Cloudflare Worker via Wrangler. Node ≥ 22,
pnpm ≥ 10, and `packageManager` pins the exact version.

The root [README](https://github.com/shikanime-studio/websites/blob/main/README.md)
is the map of apps and packages with their live URLs; each app and package
carries its own README below it.

```
websites/
├── apps/           # one deployable app per folder, each with wrangler.jsonc
├── packages/       # shared libraries (design, flags)
├── alchemy.run.ts  # alchemy.run stack: Cloudflare D1 databases
└── flake.nix       # Nix dev shell, treefmt, CI checks
```

## `apps/*` Apps

Workspace members per `pnpm-workspace.yaml`: `accounts`, `docs`, `fade`,
`hikari`, `links`, `reiya`, `www`. Every app carries a `wrangler.jsonc` and
deploys from this repo.

| App | Routes | Worker entry | Site |
| --- | --- | --- | --- |
| `www` | `shikanime.studio`, `www.` | `@astrojs/cloudflare/entrypoints/server` | Public studio site with Astro SSR and smart placement |
| `links` | `links.shikanime.studio` | `@astrojs/cloudflare/entrypoints/server` | Link hub with Astro SSR |
| `fade` | `fade.shikanime.studio` | `@tanstack/react-start/server-entry` | WebGPU image viewer built on TanStack Start |
| `reiya` | `reiya.shikanime.studio` | `@tanstack/react-start/server-entry` | Merch/community site built on TanStack Start |
| `hikari` | `hikari.shikanime.studio` | `@tanstack/react-start/server-entry` | Cosplay commission planner built on TanStack Start |
| `accounts` | `accounts.shikanime.studio` | `@tanstack/react-start/server-entry` | Accounts Center — the studio sign-in the product apps route through — built on TanStack Start, with a D1 binding (`DB`, database `accounts`) and smart placement |
| `docs` | `docs.shikanime.studio` | static assets at `./build` with no `main` | Docusaurus with SPA fallback — [canonical user docs](https://docs.shikanime.studio) |

All apps set `compatibility_flags: ["nodejs_compat"]`. Six share
`compatibility_date: 2026-09-07`; `accounts` pins `2025-12-25`. Astro apps add `smart` placement and an
`ASSETS` binding. `docs` serves prebuilt static assets with
`not_found_handling: single-page-application`. See
[Operations](Operations#verify-deploys-by-content) for why that matters.

Dependency versions are centralized in pnpm catalogs through the
`catalog:` protocol, grouped by concern: `build`, `runtime`, `lint`,
`test`, `format`, `infra` with wrangler, `script`, `types`.

## `packages/*` Packages

- `design` — shared design layer (tokens, header, footer, page shell) for
  the product apps `accounts`, `hikari`, `reiya` and `fade`; `links` and `www`
  are deliberately out of scope.
- `flags` — OpenFeature feature flags on Cloudflare Flagship, consumed as
  TypeScript source with no build step.

## Infrastructure

`alchemy.run.ts` is the alchemy.run stack (`@alchemy.run/cloudflare`), the
replacement for the old `infra/` OpenTofu tree. It declares one
`Alchemy.Stack("websites")` holding the three Cloudflare D1 databases the apps
bind — `accounts`, `hikari`, and `reiya`, each with `primaryLocationHint:
"weur"` — and returns their database ids. Runtime Worker routing is owned by
each app's `wrangler.jsonc` through `custom_domain` routes, which also create
and manage the DNS records; app deploys stay in wrangler too.

## Formatting

`nix fmt` under treefmt formats the tree. Markdown is wrapped at 80 columns,
including mermaid code blocks. CI runs `nix flake check` across a matrix.
