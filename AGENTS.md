# AGENTS.md

This repo is a [chezmoi](https://www.chezmoi.io/) source state for dotfiles.

## Rule

Never edit deployed dotfiles directly (`~/.zshrc`, `~/.config/...`). Always
edit the corresponding file in this repo's source state, then apply.

Source state naming: `dot_foo` → `~/.foo`, `private_foo` → deployed with
restricted perms, `*.tmpl` → templated at apply time. See
`chezmoi source-path` on a target to map it back if unsure.

## Layout

- `.chezmoiscripts/` — run_once/run_onchange scripts
- `dot_config/` — → `~/.config/`
- `dot_local/` — → `~/.local/`
- `dot_var/` — → `~/.var/` (e.g. Flatpak VS Code settings)
- `install/` — bootstrap/install scripts
- `.chezmoi.toml.tmpl` — chezmoi config template (source of machine-specific vars)
- `.chezmoiexternal.toml.tmpl` — externally-fetched files (not vendored in repo)
- `.chezmoiignore` — paths excluded from apply
- `dot_zshrc` — → `~/.zshrc`
- `renovate.json` — Renovate config; bumps pinned versions/checksums
  in `.chezmoiexternal.toml.tmpl` and the CI image digest
- `.forgejo/` — CI and the export to `main` (see Branches); never
  published, and chezmoi ignores it like every other dot directory

## Workflow

1. Edit the source file in this repo.
2. `chezmoi diff` — review what would change before touching the target.
3. `chezmoi apply` — deploy.
4. Commit with conventional commits (`feat:`, `fix:`, `chore:`, `refactor:`,
   optional scope).

## Branches

- `dev` is the default branch: branch from it and open pull requests into
  it. Never push to `main`, push `export/*` branches or open pull requests
  into `main`: only Marco publishes the export.
- `main` holds only the export of `dev`, and is pushed unchanged to the
  public GitHub mirror. `.forgejo/export/export.sh` builds the export with
  git-filter-repo: it leaves out `.forgejo/`, publishes the commits of the
  agents, Renovate and Marco's own Forgejo identities under Marco's GitHub
  noreply address (`mailmap`), and publishes only each message's subject
  line (`messages`), without the ` (#N)` that Forgejo adds to squash merges
  and with internal host names shortened to their first label. The full
  pull request description stays on `dev`. It blocks when an internal host
  name or an agent identity is left. A new commit identity needs a line in
  `mailmap`: one that names neither the domain nor an agent is published
  unchanged.
- No internal host name in a file name, file or symlink target outside
  `.forgejo/`: the export publishes files unchanged, so CI
  (`export.sh check`) fails on one.
- To export (Marco): from an up-to-date checkout of `dev` (`git switch dev
  && git pull --ff-only`), run `.forgejo/export/export.sh`. The script runs
  from the working tree, so a stale checkout runs a stale script; it fetches
  `origin` itself and exports `origin/dev` into the local branch
  `export/<sha>`. It prints the commits to publish and one command that
  pushes the export's full SHA to `main` and then deletes that branch;
  without `--force`, git accepts the push only as a fast-forward, and a
  rejected push keeps the branch. If a file already on `dev` blocks the export, stop and ask
  Marco: only rewriting `dev` removes it.
- The export is deterministic, so commits already on `main` come out
  identical. A change to `mailmap` or `messages` that changes how a commit
  already on `main` is rewritten makes the export stop (`main has commits
  that dev lacks`) until Marco rewrites `main` once; a pull request with
  such a change says so.

## Gotchas

- `.chezmoiexternal.toml.tmpl` entries are fetched, not stored here — don't
  try to "find" that content in the repo.
- Templated files (`.tmpl`) render using `.chezmoi.toml.tmpl` vars — check
  before assuming a value is hardcoded.
- Idempotency: scripts under `.chezmoiscripts/` should be safe to re-run.
