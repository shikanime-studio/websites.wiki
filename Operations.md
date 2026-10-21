<!-- owner: Automata | zone: technical | purpose: Build and deploy runbook for the apps, CI gates, and how to verify a deploy actually landed. -->
# Operations

## Build

The build requires the Nix dev shell, through `direnv allow` once or `nix develop`.
It pins Node and pnpm.

```sh
pnpm install
pnpm build        # all workspace apps
pnpm -C apps/docs build   # single app: output in apps/docs/build
```

CI enforces the build gates in
[.github/workflows](https://github.com/shikanime-studio/websites/tree/main/.github/workflows):

- `nix fmt` under treefmt — formatting, Markdown wrapped at 80 columns.
  Mermaid blocks count: keep every line inside a ```mermaid fence ≤ 80 chars
  or the format check fails.
- `pnpm build` fails on broken internal links — Docusaurus runs with
  `onBrokenLinks: throw` in `apps/docs/docusaurus.config.ts`. A red link
  breaks the build, not just a lint warning.
- `nix flake check` runs on the Integration workflow across a runner matrix.

## Deploy

**Nothing in `.github/workflows` deploys the apps.** CI builds and checks
only. `release.yaml` cuts GitHub releases for tags. Deploys happen per app:

- **All apps except `docs`:** Cloudflare Workers Builds picks up the merge
  and rebuilds + deploys automatically, path-filtered per app.
- **`docs` at docs.shikanime.studio is manual** — it has no Builds
  configuration yet. Runbook:

```sh
git fetch origin && git worktree add /tmp/websites-docs origin/main
cd /tmp/websites-docs/apps/docs
pnpm install && pnpm build    # output in ./build
pnpm wrangler deploy          # uses wrangler.jsonc: assets directory ./build
git worktree remove /tmp/websites-docs
```

## Verify deploys by content

**A green build proves nothing.** `docs` serves static assets with
`not_found_handling: single-page-application`, so any unknown path falls
back to the SPA shell with HTTP 200. A stale or failed deploy still
returns 200 everywhere. Check content, not status:

```sh
curl -s https://docs.shikanime.studio/ | grep -c "<unique-string>"
```

Pick a string that only exists in the newly shipped revision. For the SSR
apps www, links, fade, reiya, and hikari, the same rule applies: fetch a page
and grep for content introduced by the deploy.

Observability: every Worker enables Cloudflare logs, invocation logs, and
traces in `wrangler.jsonc`. Check them in the Cloudflare dashboard when a
deploy looks wrong.
