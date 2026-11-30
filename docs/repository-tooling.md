# Repository, memory and graph tooling

This document is the durable decision record and operating runbook for the repositories under `/root/git`.

## Why this location

`/root/git` is the existing catalog repository for the local checkout hierarchy. Its README defines the `ref/`, `fork/` and `local/` layout and intentionally keeps nested repositories untracked. It is the right place for cross-repository policy and history.

`/root/git/personale/dotenv` remains the operational source of truth for installing Pi, shared skills, agent extensions, provider configuration and GGA. Its `docs/` directory documents runtime configuration. This document does not duplicate those installation instructions and does not modify the dotenv working tree.

Each repository keeps its own `docs/graphify.md` for commands and local graph paths. This file explains the cross-repository decisions, boundaries and recovery rules.

## How the design was reached

1. A shallow repository inventory found 67 Git roots. A full marker scan found 229 `.git` markers, including linked worktrees and nested recovery copies. A marker is not automatically a unique project.
2. The aggregate CodeGraph index at `/root/git/personale/.codegraph` contains 1,698 files, 43,516 nodes, 155,619 edges, 10,046 duplicate qualified names and 550 worktree files. It is not a safe canonical index for all nested repositories.
3. An empty `/root/git/.codegraph` exists and can shadow repositories that do not have a nearer index. CodeGraph indexes must therefore be per repository, with worktrees classified as aliases rather than independent projects.
4. Engram identifies a project logically. A project name/configuration is not the same thing as a separate physical database. Use an explicit project identity for each repository; do not rely on a parent directory basename.
5. Graphify 0.9.103 was tested with local AST extraction. It is valuable for documented multi-repository boundaries, not as a replacement for exact search, tests or symbol-level CodeGraph analysis.
6. The review loop rejected one global graph plan. The accepted scope is four families: APT, Second Brain, Pi agent tooling and CLIProxy.

The result is: one canonical graph per repository, optional merged Graphify family views, per-repository CodeGraph indexes, and Engram project identity per repository.

## Tool boundaries

| Tool | Use it for | Do not use it as |
| --- | --- | --- |
| `rg` / `git grep` | Exact paths, route names, config keys, secret-name checks and stale references | A semantic dependency graph |
| CodeGraph | Symbols, callers, callees, impact and affected tests inside one repository | A single index over `/root/git` |
| Engram | Decisions, rationale, durable discoveries and cross-session memory | A secret store or a physical repository database boundary |
| Graphify | Code/document structure, communities and cross-repository family bridges | Tests, deployment validation or exact-text search |
| GGA | Review of staged changes before commit | Graph generation or branch synchronization |

## Repository and document hierarchy

```text
/root/git/README.md
  checkout layout and repository roles

/root/git/docs/repository-tooling.md
  cross-repository policy, decisions, boundaries and recovery

/root/git/personale/dotenv/README.md
/root/git/personale/dotenv/docs/
  Pi installation, skills, providers, extensions, Herdr and GGA runtime policy

<repository>/README.md
  project landing page and entry points

<repository>/docs/graphify.md
  local graph commands, generated artifact path and hook status

<repository>/graphify-out/graph.json
  tracked per-repository Graphify graph, when that repository has adopted Graphify

/root/.local/share/graphify-families/<family>/
  external family views and source graphs for multi-repository analysis
```

Repository roles under `/root/git`:

- `ref/<upstream-owner>/<repo>`: read-only upstream reference; never add feature commits.
- `fork/<upstream-owner>/<repo>`: writable fork or owned project, grouped by the upstream owner when known.
- `local/<name>`: local-history repository without a remote.
- `personale/...`: existing personal checkouts and worktrees; migrate only after every absolute path reference is updated.
- runtime, recovery and backup directories: not repositories and never graph sources unless explicitly selected.

## When to create each graph

### CodeGraph

Use a separate `.codegraph` index per repository when symbol-level navigation, callers/callees or affected-test analysis is needed. Never index `/root/git` or `/root/git/personale` as one canonical source.

### Graphify

Use Graphify when at least two repositories have a documented operational contract, for example:

- APT backend, frontend and automation;
- Second Brain stack, backend and shell;
- Pi workflow/orchestration repositories and the Herdr integration;
- CLIProxy stack and store.

Do not create a family graph merely because repositories share a name. Standalone repositories are better served by `rg`, CodeGraph, tests and local documentation.

Current external family outputs:

```text
/root/.local/share/graphify-families/apt/
/root/.local/share/graphify-families/second-brain/
/root/.local/share/graphify-families/pi-agent/
/root/.local/share/graphify-families/cliproxy/
```

Individual repository graphs are canonical. `family-graph.json` files are derived views and can be regenerated.

### Engram

Use Engram for why a decision was made, durable discoveries, known risks and resumption context. Set an explicit project identity for each repository. Use `scope` to describe audience, not as a security boundary. Do not store credentials, tokens, private transcripts or raw `.env` content.

### GGA

Run GGA against staged changes before committing code, configuration or documentation that changes repository behavior. A GGA failure means no commit and therefore no post-commit Graphify refresh. GGA and Graphify are separate gates.

## Graphify commands and lifecycle

Run from a repository root:

```sh
# Initial code-only graph; no LLM and no documents, images or .env files.
graphify extract . --code-only --out .

# Incremental refresh after source changes.
graphify update .

# Force a shrink after deleting or renaming source files.
graphify update . --force

# Inspect the graph.
graphify query "where is retrieval configured?"
graphify path "SOURCE" "TARGET"
graphify explain "NODE"
graphify affected "NODE"
graphify god-nodes --top 10
graphify tree --graph graphify-out/graph.json

graphify export html --graph graphify-out/graph.json
```

`graphify look` does not exist in Graphify 0.9.103. Use `query` for a question, `explain` for node context, `path` for a relationship, `affected` for reverse impact and `tree` for visual browsing.

Install and verify the real Git hooks:

```sh
graphify hook install
graphify hook status
```

The supported automatic hooks are:

- `post-commit`;
- `post-checkout`;
- `post-merge`;
- `post-rewrite`.

Graphify 0.9.103 has no `pre-push` or `post-push` hook. A push does not regenerate a graph. Use CI or run `graphify update .` before committing the resulting graph. `graphify watch <path>` is a foreground watcher, not a persistent service managed by Git.

For a family graph, keep this layout so Graphify can derive stable repository labels:

```text
family/repos/<repository>/graphify-out/graph.json
family/family-graph.json
```

Then merge only canonical repository graphs:

```sh
graphify merge-graphs \
  family/repos/repository-a/graphify-out/graph.json \
  family/repos/repository-b/graphify-out/graph.json \
  --out family/family-graph.json
```

Ignore generated sidecars and retain only the deliberate graph artifact:

```gitignore
graphify-out/.graphify_*
graphify-out/manifest.json
```

Track the merge driver in `.gitattributes`:

```gitattributes
graphify-out/graph.json merge=graphify
```

The local merge driver is installed by `graphify hook install`; `.gitattributes` makes the intended file visible to Git.

## Safe publication workflow

1. Check for active agents, worktrees and service processes.
2. Check `git status --short --branch`; do not stage or reset unrelated work.
3. Fetch the target branch: `git fetch origin main`.
4. Compare both directions:

   ```sh
   git rev-list --count origin/main..HEAD
   git rev-list --count HEAD..origin/main
   ```

5. If the branch is not `main`, the tree is dirty, or either count is non-zero, do not publish automatically.
6. Stage only `graphify-out/graph.json`, Graphify documentation, `.gitignore` and `.gitattributes`.
7. Run JSON validation, `git diff --cached --check`, `graphify hook status` and relevant repository checks.
8. Commit only the graph work. Run GGA when the repository policy requires it.
9. Push `main` and verify local `HEAD` equals `origin/main`.

Never resolve divergence with `reset --hard`, force-push or blind merge. First inspect the local-only and remote-only commit subjects and preserve unrelated commits.

## Current adoption record

Published:

- `second-brain-stack`: `b2caf4f`, graph and docs on `main`.
- `second-brain-backend`: `3311a0d`, graph and docs on `main`.
- `second-brain-shell`: `ddcee6d`, 83-node graph and docs on `main`.
- `pi-extensible-workflows`: `9606acc` plus `6aff263`, external-graph docs and worktree/graphify-out ignores on `main`. The 5.7 MB generated graph is intentionally not tracked.

Prepared but blocked:

- `cliproxy-store`: local Graphify files remain uncommitted; local branch is 4 commits ahead and 1 behind `origin/main` after a remote force-update. Commits `f85603c`, `bd9c15f` and `9beadb3` touch `auths/*.json`; do not publish without credential rotation and history sanitization.
- `apt-basilicata-osservatorio-automation`: GGA-linked commit plus safe `docs/agents/*.md`, new `docs/graphify.md` and 134-node graph are staged but uncommitted. Commit blocked by GGA provider usage limit, not by code findings.

Other selected family repositories have external graphs but were not modified or published because they had dirty trees, non-main branches, untracked worktrees, local commits ahead of remote, or no usable upstream tracking. Recheck them individually before adopting Graphify.

## Evidence and recovery

The Graphify family extraction was code-only and produced 12 repository graphs plus four merged family graphs. The external index is reproducible and is not a replacement for repository history.

The current reorganization is intentionally incomplete. `~/.pi/agent/settings.json` and `~/.pi/agent/pi-packages.txt` contain live absolute references to `fork/boadij/pi-herdsman`, `personale/pi.dev/pi-herdr-orchestration` worktrees and `personale/pi.dev/pi-model-fit`. Update those references in the same controlled operation before moving repositories.

If a Graphify graph becomes stale, regenerate it from the canonical checkout, review the diff, run GGA if required, and commit only the graph/documentation change. If an Engram project is misdetected, use an explicit project override and repair the project identity separately; do not merge memories across projects blindly.
