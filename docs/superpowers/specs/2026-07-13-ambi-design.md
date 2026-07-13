# ambi — project-scoped dependency management for Amber, built on `bin`

## Purpose

[Amber](https://docs.amber-lang.com) is a language that transpiles to shell script. Its only
mechanism for calling external tools is the `$ command $` syntax, which shells out to whatever is
on `PATH` at execution time. Amber has no manifest, no dependency declaration, and no version
pinning of its own — including for the Amber compiler itself, which Amber's docs recommend
installing via [`bin`](https://github.com/marcosnils/bin). `bin` is a capable binary
installer, but it is global and single-namespace: one install location, one config file, no
concept of "project."

`ambi` closes that gap: a per-project manifest and lockfile (in the style of Cargo/Yarn/uv) for
the binaries an Amber project depends on — including Amber itself — with project-local,
isolated installs, reproducible cross-platform locking, and first-class `run`/`build`/`check`/
`test` commands that transparently delegate to the Amber compiler with the project's dependencies
on `PATH`.

## Non-goals (v1)

- Reimplementing `bin`'s download/extract/checksum/asset-scoring logic. `ambi` shells out to an
  installed `bin` binary for all of that.
- Version ranges / semver constraints. `bin` itself has no such concept — a dependency is either
  "latest" or pinned to a specific release tag. `ambi` mirrors that: the lockfile pins an exact
  tag, the manifest just declares the source.
- `ambi update` (bump a dependency to latest and rewrite the lock). Deferred past v1; for now,
  bumping a version means removing and re-adding the dependency.
- Any command surface beyond the Amber verbs `run`, `build`, `check`, `test` (Amber also has
  `eval`, `docs`, `completion` — not mirrored in v1).
- A shim/PATH-persistence mechanism for interactive shells (e.g. a `direnv`-style auto-PATH). The
  Amber-verb commands inject `PATH` only for the one subprocess they spawn.

## Architecture

`ambi` is a thin orchestration layer over the `bin` CLI (invoked as a subprocess), plus:

- **`ambi.json`** (manifest, committed to git) — declares which tools the project depends on,
  keyed by name, each with a source URL. `amber` is a known dependency name that `ambi init`
  pre-populates automatically.
- **`ambi.lock`** (lockfile, committed to git) — pins the exact resolved _version tag_ per
  dependency. Deliberately platform-agnostic: no asset name or hash is stored, since `bin` selects
  a different release asset per OS/arch. Only the source URL and version tag are locked; the
  correct asset is re-resolved fresh on each machine via
  `bin install <url>/releases/tag/<version> <path>`.
- **`.ambi/bin/`** (project-local install directory, gitignored) — where all managed binaries
  actually land, including the Amber compiler. Isolated per project, analogous to
  `node_modules/.bin`.
- **`.ambi/bin-config.json`** (gitignored, local cache only) — `bin` supports a `BIN_CONFIG`
  environment variable that redirects its own state file. `ambi` points every `bin` invocation at
  this project-scoped file instead of `bin`'s global `~/.config/bin/config.json`, isolating
  installs from the user's global `bin` usage and from other `ambi` projects. Per `bin`'s source
  (`pkg/config/config.go`, `getConfigPath`), the file must already exist before `bin` runs — `ambi`
  creates it empty if missing. `ambi` reads this file back after an install to learn the version
  `bin` resolved; because `ambi` is the only writer/reader, it can match on the exact `dest` path
  string it passed to `bin install`, with no canonicalization needed.
- `ambi` never talks to GitHub or any provider directly. All installs go through `bin` as a
  subprocess.

## Components

1. **CLI** (`clap`, derive API) — subcommands: `init`, `add`, `remove`, `install` (alias `sync`),
   `list`, `run`, `build`, `check`, `test`.
2. **Manifest module** (`serde_json`) — reads/writes `ambi.json`:

   ```json
   {
     "dependencies": {
       "jq": { "url": "github.com/jqlang/jq" },
       "amber": { "url": "github.com/amber-lang/amber" }
     }
   }
   ```

3. **Lockfile module** (`serde_json`) — reads/writes `ambi.lock`:

   ```json
   {
     "packages": {
       "jq": { "url": "github.com/jqlang/jq", "version": "jq-1.7.1" }
     }
   }
   ```

4. **Project resolution** — locates the project root by walking up from the current directory
   looking for `ambi.json` (mirrors how Cargo finds `Cargo.toml`).
5. **bin-integration module** — subprocess wrapper around the `bin` binary:
   - Locates `bin` on `PATH`; fails with an actionable error (pointing at bin's install
     instructions) if absent.
   - Ensures `.ambi/bin-config.json` exists (creating it empty if missing), then invokes
     `bin install <url>[/releases/tag/<version>] <path>` with `BIN_CONFIG` set to that file,
     surfacing `bin`'s stderr on failure rather than swallowing it.
   - Reads `.ambi/bin-config.json` after a successful install to extract the resolved version
     for the given install path.
6. **Dependency sync engine** — a shared `ensure_installed()` routine used by both `ambi install`
   and the Amber-verb commands: for every entry in the manifest, install it if the binary is
   missing from `.ambi/bin/` (resolving and locking "latest" if the dependency isn't yet in the
   lock; otherwise installing the locked version).
7. **Amber integration module** — `amber` (`github.com/amber-lang/amber`) is a known constant
   dependency name. `ambi init` adds it to a fresh manifest automatically. The `run`/`build`/
   `check`/`test` commands each: call `ensure_installed()` for the full dependency set, then exec
   `.ambi/bin/amber <verb> <forwarded args>` with `.ambi/bin` prepended to the subprocess's `PATH`,
   forwarding stdout/stderr/exit code untouched.
8. **Command handlers** — one per subcommand, composing the modules above.
9. **Error handling** (`anyhow`) — clear messages for: `bin` missing from `PATH`, install/network
   failure (via surfaced `bin` stderr), malformed manifest/lock JSON, unknown dependency name on
   `remove`, missing binary on the Amber-verb commands.

## Data flow

- **`ambi init`** → creates `ambi.json` in the current directory with `amber` pre-declared as a
  dependency (not yet installed; no lock entry yet).
- **`ambi add <url> [name]`** → `name` defaults to the repo name parsed from `url` unless given →
  `bin install <url> .ambi/bin/<name>` (with `BIN_CONFIG=.ambi/bin-config.json`) → read that file
  for the resolved version → write `{url}` to `ambi.json` and `{url, version}` to `ambi.lock`.
- **`ambi install` / `ambi sync`** → `ensure_installed()` over every `ambi.json` entry: for
  dependencies already in `ambi.lock`, install the locked version
  (`bin install <url>/releases/tag/<version> .ambi/bin/<name>`) if not already present on disk;
  for dependencies missing from the lock, resolve latest and extend the lock (same as `add`).
- **`ambi run <script.ab> [args...]`** (and `build [args...]`, `check [args...]`,
  `test [args...]` analogously) → `ensure_installed()` for the full dependency set → exec
  `.ambi/bin/amber <verb> <forwarded args>` with `PATH=.ambi/bin:$PATH` for that subprocess only →
  forward the child's exit code as ambi's own.
- **`ambi remove <name>`** → delete `.ambi/bin/<name>` from disk, drop the entry from both
  `ambi.json` and `ambi.lock`.
- **`ambi list`** → print a name/url/version table from `ambi.lock` (falling back to `ambi.json`
  for entries not yet locked, shown with version "not installed").

## Error handling

- `bin` not found on `PATH` → actionable error message pointing at bin's install instructions;
  ambi does not attempt to install `bin` itself.
- `bin` subprocess exits non-zero → surface its stderr to the user verbatim; do not swallow.
- `ambi.json` has an entry missing from `ambi.lock` → treated as "needs install" (normal
  first-run state), not an error.
- `ambi remove <name>` / `ambi run` etc. reference a name not in the manifest → error suggesting
  `ambi list`.
- Amber-verb commands (`run`/`build`/`check`/`test`) when `.ambi/bin/amber` still can't be found
  after `ensure_installed()` (e.g. `amber` was manually removed from the manifest) → clear error
  telling the user to `ambi add github.com/amber-lang/amber`.

## Testing

- Unit tests for manifest/lockfile JSON round-trips (including malformed-input error paths).
- Unit tests for project-root resolution (walking up through nested directories, and the
  no-`ambi.json`-found case).
- Command logic (the sync engine and command handlers) tested against an abstracted installer
  trait, so tests don't require a real `bin` binary, network access, or a real `amber` binary.
- No end-to-end tests against the real `bin`/`amber` binaries in v1; that's left to manual
  verification.
