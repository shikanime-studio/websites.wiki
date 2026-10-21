<!-- owner: Automata | zone: technical | purpose: Commit style, PR stacking workflow, and main-branch protection rules for the websites repo. -->
# Process

The tree shows a real, documented process (AGENTS.md), so this page exists.

## Commits

- Plain-text capitalized title, no conventional-commit prefix.
- Body uses labels: `Design:`, `Related:`, `Closes #`.
- Keep Markdown lines wrapped at 80 columns; run `nix fmt` before shipping.
- Never delete `pnpm-lock.yaml` — if the lockfile must drift, use
  `--no-frozen-lockfile`.

## Stacks

One logical change per PR; large work is split into a stack of PRs using
PRs using [`gh-stack`](https://github.com/github/gh-stack):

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

## Protected `main`

- 1 approving review required.
- Linear history — no merge commits; squash+rebase merge only.
- Signed commits required.

Integration CI (`.github/workflows/integration.yaml`) runs JavaScript
(pnpm build/lint) and Nix (`nix flake check`) jobs on every non-draft PR;
see [Operations](Operations).
