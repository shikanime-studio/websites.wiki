<!-- owner: Automata | zone: technical | purpose: Commit style, PR stacking workflow, and main-branch protection rules for the websites repo. -->
# Process

The tree carries a real, documented process in AGENTS.md, so this page exists.

## Commits

- Plain-text capitalized title, no conventional-commit prefix.
- Body uses labels: `Design:`, `Related:`, `Closes #`.
- Keep Markdown lines wrapped at 80 columns; run `nix fmt` before shipping.
- Never delete `pnpm-lock.yaml` — if the lockfile must drift, use
  `--no-frozen-lockfile`.

## Stacks

One logical change per PR. Split large work into a stack of PRs with
[`gh-stack`](https://github.com/github/gh-stack):

```sh
gh extension install github/gh-stack   # once
gh stack init && gh stack add          # per branch; commit on active branch
gh stack submit --open --auto    # create/update PRs; resubmit after changes
gh stack rebase                        # cascading rebase onto trunk
gh stack merge <PR_NUMBER> --yes --squash
```

- Pull an existing stack down with `gh stack checkout <PR_NUMBER>`.
- Never `gh pr merge` a stacked PR — only `gh stack merge` lands stacks.
- Never force-push stack branches; `gh stack` owns branch pointers.

## Protected Main Branch

- 1 approving review required.
- Linear history — no merge commits, squash+rebase merge only.
- Signed commits required.

Integration CI at `.github/workflows/integration.yaml` runs JavaScript jobs for
pnpm build/lint and Nix jobs for `nix flake check` on every non-draft PR.
See [Operations](Operations).
