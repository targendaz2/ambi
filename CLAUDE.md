# ambi

A project-scoped dependency manager for [Amber](https://docs.amber-lang.com) (a language that
transpiles to shell script), built on top of [`bin`](https://github.com/marcosnils/bin).

## Why this exists

Amber scripts call external tools via `$ command $`, which shells out to whatever's on `PATH` at
run time. Amber has no manifest, no dependency declaration, and no version pinning of its own —
not even for the Amber compiler itself, which Amber's own docs recommend installing via `bin`.
`bin` is a capable installer but is global and single-namespace (one install location, one config
file, no concept of "project").

`ambi` adds the missing layer: a per-project manifest + lockfile (Cargo/Yarn/uv-style) for the
binaries a project depends on — including Amber itself — with project-local isolated installs,
reproducible cross-platform locking, and `run`/`build`/`check`/`test` commands that delegate to
the Amber compiler with the project's dependencies on `PATH`.

## Design decisions

- **Shell out to `bin`, don't reimplement it.** `ambi` never talks to GitHub/providers directly —
  all downloads go through the `bin` binary as a subprocess.
- **Project-scoped `bin` state via `BIN_CONFIG`, not `bin`'s global config.** Every `bin`
  invocation gets `BIN_CONFIG` set to a project-local `.ambi/bin-config.json` (gitignored),
  pre-created if missing (`bin` requires the file to already exist — it won't create one at a
  `BIN_CONFIG` path itself). This isolates `ambi` projects from the user's global
  `~/.config/bin/config.json` and from each other, and lets `ambi` learn the resolved version
  after an install by reading that project-local file back — no home-directory lookup, no path
  canonicalization, since `ambi` is the only writer/reader and always passes the same `dest` path
  for both the install call and the later lookup.
- **Project-local installs, not global.** Binaries land in `.ambi/bin/` (gitignored), isolated per
  project — analogous to `node_modules/.bin`. Not the shared global `bin` store.
- **Lockfile is platform-agnostic.** `ambi.lock` pins only the source URL + exact version _tag_
  per dependency — no asset name or hash, since `bin` picks a different release asset per OS/arch.
  The right asset is re-resolved fresh on each machine via
  `bin install <url>/releases/tag/<version> <path>`.
- **No version ranges.** `bin` itself has no semver-range concept — a dependency is "latest" or
  pinned to a specific tag. `ambi.json` just declares the source; `ambi.lock` pins the tag.
- **`amber` is a first-class, known dependency.** `ambi init` pre-populates it in a fresh
  `ambi.json` automatically (name `amber`, url `github.com/amber-lang/amber`), rather than
  requiring the user to `ambi add` it themselves like other tools.
- **Amber-verb commands auto-install missing deps.** `run`/`build`/`check`/`test` each call the
  same install-missing routine as `ambi install` for the _whole_ dependency set (not just amber)
  before delegating — mirrors `cargo build`'s auto-fetch. A fresh clone should just work on first
  `ambi run`.
- **PATH injection is per-subprocess, not persistent.** `run`/`build`/`check`/`test` prepend
  `.ambi/bin` to `PATH` only for the one `amber` subprocess they spawn — no shell-integration/
  direnv-style mechanism in v1.

## Command surface (v1)

`init`, `add <url> [name]`, `remove <name>`, `install` (alias `sync`), `list`, `run`, `build`,
`check`, `test` (the last four forward args to the underlying `amber` verb).

Deferred past v1: `update`, and the Amber verbs `eval`/`docs`/`completion`.

## Files

- `ambi.json` — manifest, committed to git. `{ "dependencies": { "<name>": { "url": "..." } } }`
- `ambi.lock` — lockfile, committed to git. `{ "packages": { "<name>": { "url": "...", "version": "..." } } }`
- `.ambi/bin/` — project-local install dir, gitignored.
- `.ambi/bin-config.json` — `bin`'s own state file, redirected here via `BIN_CONFIG`, gitignored.
  Local cache only, not a source of truth — `ambi.lock` is.

## Full design spec

A more detailed (but not authoritative — this file wins on conflict) walkthrough of components,
data flow, and error handling lives at
`docs/superpowers/specs/2026-07-13-ambi-design.md`.
