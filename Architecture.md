<!-- owner: Automata | zone: technical | purpose: Monorepo layout, apps and their Cloudflare Workers, shared packages, and infrastructure. -->
# Architecture

`websites` is a pnpm workspace monorepo rooted at `pnpm-workspace.yaml`, holding TypeScript
web properties, each deployed as a Cloudflare Worker via Wrangler. Node ≥ 22,
pnpm ≥ 10, and `packageManager` pins the exact version.

```
websites/
├── apps/        # one deployable app per folder, each with wrangler.jsonc
├── packages/    # shared libraries (darkroom, fs)
├── infra/       # OpenTofu for Cloudflare DNS/Pages/D1
└── flake.nix    # Nix dev shell, treefmt, CI checks
```

## `apps/*` Apps

Workspace members per `pnpm-workspace.yaml`: `hikari`, `fade`, `docs`,
`links`, `reiya`, `www`. The `accounts` and `cfproxy` folders contain only build
artifacts/node_modules, carry no wrangler config, and are not deployed from here.

| App | Routes | Worker entry | Site |
| --- | --- | --- | --- |
| `www` | `shikanime.studio`, `www.` | `@astrojs/cloudflare/entrypoints/server` | Public studio site with Astro SSR and smart placement |
| `links` | `links.shikanime.studio` | `@astrojs/cloudflare/entrypoints/server` | Link hub with Astro SSR |
| `fade` | `fade.shikanime.studio` | `@tanstack/react-start/server-entry` | WebGPU image viewer built on TanStack Start |
| `reiya` | `reiya.shikanime.studio` | `@tanstack/react-start/server-entry` | Merch/community site built on TanStack Start |
| `hikari` | `hikari.shikanime.studio` | `@tanstack/react-start/server-entry` | Cosplay commission planner built on TanStack Start |
| `docs` | `docs.shikanime.studio` | static assets at `./build` with no `main` | Docusaurus with SPA fallback — [canonical user docs](https://docs.shikanime.studio) |

All apps set `compatibility_flags: ["nodejs_compat"]` and share
`compatibility_date: 2026-09-07`. Astro apps add `smart` placement and an
`ASSETS` binding. `docs` serves prebuilt static assets with
`not_found_handling: single-page-application`. See
[Operations](Operations#verify-deploys-by-content) for why that matters.

Dependency versions are centralized in pnpm catalogs through the
`catalog:` protocol, grouped by concern: `build`, `runtime`, `lint`,
`test`, `format`, `infra` with wrangler, `script`, `types`.

## `packages/*` Packages

- `darkroom` — image processing library.
- `fs` — filesystem helpers.

## `infra/` Infrastructure

OpenTofu configuration for the Cloudflare zone covers DNS records in `dns.tf`,
Pages projects in `pages.tf`, and D1 in `d1.tf`. Runtime Worker routing is owned
by each app's `wrangler.jsonc` through `custom_domain` routes, not by Terraform.

## Formatting

`nix fmt` under treefmt formats the tree. Markdown is wrapped at 80 columns,
including mermaid code blocks. CI runs `nix flake check` across a matrix.
