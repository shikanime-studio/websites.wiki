<!-- owner: Automata | zone: technical | purpose: Commit style, PR review doctrine, and main-branch protection rules for the websites repo. -->
# Process

The tree carries a real, documented process in AGENTS.md, so this page exists.

## Commits

- Plain-text capitalized title, no conventional-commit prefix.
- Body uses labels: `Design:`, `Related:`, `Closes #`.
- Keep Markdown lines wrapped at 80 columns; run `nix fmt` before shipping.
- Never delete `pnpm-lock.yaml` — if the lockfile must drift, use
  `--no-frozen-lockfile`.

## Pull requests

One logical change per PR. Bot-authored PRs are led by the reviewer, not
the author: the bot never acts on review comments, so the reviewer
applies the verdict at review time — merge clean PRs, fix or close
broken ones — instead of commenting and waiting.

## Protected Main Branch

- 1 approving review required.
- Linear history — no merge commits, squash+rebase merge only.
- Signed commits required.

Integration CI at `.github/workflows/integration.yaml` runs JavaScript jobs for
pnpm build/lint and Nix jobs for `nix flake check` on every non-draft PR.
See [Operations](Operations).
