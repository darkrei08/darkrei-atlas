# /root/git layout

Working area for all cloned GitHub repositories. Nested repositories are never tracked by this
repository; `/*/` is ignored so this index can hold documentation only.

## Convention

| Path | Purpose |
| --- | --- |
| `ref/<upstream-owner>/<repo>` | Read-only clone of an upstream project. Never push, never commit features. |
| `fork/<upstream-owner>/<repo>` | Writable fork of `<upstream-owner>/<repo>`, or an owned project. |
| `local/<name>` | Repository with no remote at all, local history only. |

Owner directories always mirror the GitHub owner slug of the remote, not the local account.

## Current inventory

- `ref/`: `Gentleman-Programming/{Gentleman.Dots,gentle-ai-community-docs,gentleman-guardian-angel,gentleman-kanagawa-blur}`,
  `HKUDS/CLI-Anything`, `router-for-me/CLIProxyAPI`, `thonean/pi-context-hint`,
  `vekexasia/{dotenv,pi-ext-roles,pi-extensible-workflows}`.
- `fork/Gentleman-Programming/`: `engram`, `gentle-ai`, `gentle-shell`, `gentleman-guardian-angel`
  (all origin `github.com/darkrei08/...`, upstream `github.com/Gentleman-Programming/...`).
- `fork/cleanyourtv/`: single repository `cleanyourtv` checked out at the `fork/cleanyourtv` level,
  so the git toplevel is the owner directory itself.
- `fork/darkrei08/`: mixed vocabularies, see "Planned: group forks by upstream" below.
- `local/pi-codex-image`: no remote.

Directories that are not repositories (for example `cpa-usage-keeper/`, a compose deployment with
its own `.env`) also live here; `/*/` keeps them out of this index on purpose.

## Deferred moves

These are knowingly left where they are. Each one needs a separate, verified migration.

- `personale/pi.dev/second-brain-stack` - owned repo (`darkrei08/pi-second-brain-stack`), currently
  inside the `personale` aggregate tree. Deferred together with that tree, so a single migration
  moves the session paths once instead of twice.
- `personale` aggregate - a git repository (unborn `master`, `.gitignore` only excludes `.atl/`)
  that holds `apt`, `cliproxy`, `data-research-stack`, `odd`, `p-iva`, `pi.dev`, `pr-worktrees`.
  Splitting it into per-project repositories under `fork/` and `local/` is a history decision, not
  a move: several children carry their own remotes and the aggregate has no commits yet.
  `personale/{data,media,tooling}` were empty and have been removed.
- `personale/pr-worktrees` - contains live worktrees (`pi-codex-image-pr1`,
  `pi-high-availability-pr36`) whose `gitdir:` pointers reference
  `/root/.pi/agent/git/github.com/vekexasia/...`, not repositories under `/root/git`. Moving or
  deleting them without `git worktree repair` would orphan the checkouts.

## Planned: group forks by upstream

Requested change: group the fork tree by upstream project instead of by the local account, that is
`/root/git/fork/darkrei08/<repo>` -> `/root/git/fork/<upstream-owner>/<repo>`. Derived from each
repository's own remote. Not executed.

New owner directories required:

```sh
mkdir -p /root/git/fork/micio86dev /root/git/fork/michaelmjhhhh /root/git/fork/microsoft
```

Repositories whose upstream owner differs from `darkrei08` (move):

```sh
mv /root/git/fork/darkrei08/engineering-excellence /root/git/fork/micio86dev/engineering-excellence
mv /root/git/fork/darkrei08/pi-atelier             /root/git/fork/michaelmjhhhh/pi-atelier
mv /root/git/fork/darkrei08/pi-high-availability   /root/git/fork/vekexasia/pi-high-availability
mv /root/git/fork/darkrei08/skillopt               /root/git/fork/microsoft/skillopt
```

`vekexasia/` already exists under `ref/`; the `fork/vekexasia/` directory is created by the move.

Owned projects, no upstream remote and not GitHub forks, so they stay under the account directory
(no move):

```text
/root/git/fork/darkrei08/apt-basilicata-osservatorio-automation
/root/git/fork/darkrei08/apt-basilicata-osservatorio-backend
/root/git/fork/darkrei08/apt-basilicata-osservatorio-frontend
/root/git/fork/darkrei08/data-research-stack
/root/git/fork/darkrei08/media-distillation-toolkit
/root/git/fork/darkrei08/pi-data-search
/root/git/fork/darkrei08/polform
```

Notes for the executor:

- Directory names stay as they are; two remotes differ only in case
  (`Engineering-Excellence`, `SkillOpt`) and are not renamed by this plan.
- Any session, herdr pane, worktree, or script holding an absolute path under
  `/root/git/fork/darkrei08/<moved repo>` must be updated in the same step.
