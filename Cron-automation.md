<!-- owner: Automata | zone: technical | purpose: Pointer page for cron automation; schedules live in the docs site, job stores in machines and the local profile. -->

# Cron automation

Canonical documentation: **[Webhooks and cronjobs](https://docs.shikanime.studio/automation/webhooks-cronjobs)** in the docs site — do not duplicate it here.

Ground truth, where the jobs actually live:

- **Hub (automata VM):** 12 jobs declared in
  `shikanime-labs/machines` → `modules/nixos/profiles/automata.nix`
  (`hermesHomeFiles."cron/jobs.json"`). Reach the fleet only through a
  containerdisk rebuild; the VM is ephemeral, runtime edits die with it.
- **Operator workstation:** 9 jobs in the local Hermes profile store
  `~/.hermes/cron/jobs.json`, outside VCS. Edits take effect on save.

Both sets sit in the night window — the hub band is 00:00–02:45 UTC
(moved there in shikanime-labs/machines#1588), the workstation mirrors
it in local time with 15-minute stagger. Night scheduling is the
standing convention: run cron jobs at night.

Workstation set (names are the store's job ids' names):

| Job | Schedule |
|---|---|
| `daily-cpn-docs-sync` | `0 0 * * *` |
| `daily-github-notification-sweep` | `15 0 * * *` |
| `daily-cpn-github-sweep` | `30 0 * * *` |
| `daily-cpn-github-triage` | `45 0 * * *` |
| `daily-cpin-github-actions-failure-triage` | `0 1 * * *` |
| `weekly-veille-technologique` | `15 0 * * 1` |
| `weekly-cpin-security-audit` | `0 1 * * 2` |
| `weekly-cpin-security-redteam` | `15 1 * * 3` |
| `monthly-org-process-improvement` | `30 1 1 * *` |

Contracts (read-only sweeps, proposals-only filing, dedup ledgers, the
console unsalted-hash whitelist) are documented in the docs page above;
this page exists so a wiki reader can find the store paths and the
schedule table without leaving GitHub.
