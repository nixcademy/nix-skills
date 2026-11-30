---
name: formatting
description: Add formatters and linters to a Nix flake project with treefmt, configured via `pkgs.treefmt.withConfig` (no treefmt-nix input). Use when setting up `nix fmt`, adding a `formatter` output, adding a formatting check to `nix flake check`, adding nixfmt / statix / deadnix or language formatters (rustfmt, ruff, prettier, shfmt, …), or when the user asks for "formatting", "linting", "treefmt" or "pre-commit style checks" in a flake. For the general structure of flake.nix use `nix:flakes`.
---

# Formatting and linting with treefmt

[treefmt](https://github.com/numtide/treefmt) is a meta-formatter: one command runs every
configured formatter/linter on the files it matches, in parallel, and caches results so later
runs only touch changed files.

Generate its config with Nix. Then nobody installs tools by hand, the tools come from the
flake's nixpkgs (same binary cache, same versions on every distro and macOS), and there is no
version drift between developers and CI.

What the user gets:

- `nix fmt` formats and lints the whole tree.
- `treefmt` in the dev shell does the same, faster, because it skips flake evaluation.
- `nix flake check` fails if someone forgot to format.

## Use `pkgs.treefmt.withConfig`, not treefmt-nix

nixpkgs ships `pkgs.treefmt.withConfig`, which builds a treefmt wrapper from a Nix attrset.
[treefmt-nix](https://github.com/numtide/treefmt-nix) is a bit shorter (it has presets per
tool), but it is another flake input that needs `inputs.nixpkgs.follows` to avoid pulling a
second nixpkgs, and it ends up in every downstream `flake.lock`. The saving is a few lines per
tool, which does not justify the input.
If a project already uses treefmt-nix, keep it, unless the user wants to reduce inputs.

## Steps

1. Look at which languages the repo actually contains (`git ls-files`), and which formatter
   configs already exist (`.prettierrc`, `ruff.toml`/`pyproject.toml`, `rustfmt.toml`,
   `.clang-format`, `.editorconfig`). Only add formatters for languages present; keep the
   tools the project already uses.
2. Add `formatter`, the dev shell entry and the `checks` entry as in the example below.
   Always include nixfmt, statix and deadnix for `*.nix`.
3. Run `nix fmt`, then `nix flake check`. Fix what the linters report that they could not
   fix themselves (shellcheck findings, statix warnings without auto-fix).
4. On an existing codebase the first run usually rewrites many files. Tell the user, and
   suggest committing the reformat separately from other changes and adding that commit's
   hash to `.git-blame-ignore-revs`.

## Example

Fits the Level 1 flake style from `nix:flakes`. Add these outputs next to the existing ones,
with `inherit (inputs.nixpkgs) lib;` in a `let` around them.

```nix
formatter = builtins.mapAttrs (
  _system: pkgs:
  pkgs.treefmt.withConfig {
    settings = {
      tree-root-file = "flake.nix";
      on-unmatched = "info";
      excludes = [ "flake.lock" ];
      formatter = {
        nixfmt = {
          command = lib.getExe pkgs.nixfmt;
          includes = [ "*.nix" ];
        };
        statix = {
          command = lib.getExe pkgs.statix;
          options = [ "fix" ];
          no-positional-arg-support = true;
          includes = [ "*.nix" ];
          priority = -1;
        };
        deadnix = {
          command = lib.getExe pkgs.deadnix;
          options = [ "--edit" ];
          includes = [ "*.nix" ];
          priority = -1;
        };
        shfmt = {
          command = lib.getExe pkgs.shfmt;
          options = [ "-w" "-i" "2" "-s" ];
          includes = [ "*.sh" "*.envrc" ];
        };
        shellcheck = {
          command = lib.getExe pkgs.shellcheck;
          includes = [ "*.sh" ];
          priority = 1;
        };
      };
    };
  }
) inputs.nixpkgs.legacyPackages;

devShells = builtins.mapAttrs (system: pkgs: {
  default = pkgs.mkShell {
    packages = [ inputs.self.formatter.${system} ]; # provides `treefmt`
  };
}) inputs.nixpkgs.legacyPackages;

checks = builtins.mapAttrs (system: _pkgs: {
  formatting = inputs.self.formatter.${system}.check inputs.self;
}) inputs.nixpkgs.legacyPackages;
```

`.check <path>` is provided by `withConfig`: it copies the tree, runs treefmt, and fails if
anything changed. A linter that exits non-zero (shellcheck, a `ruff check` finding it can't
fix) fails it too.

## Per-tool settings that matter

treefmt passes the matched file paths as arguments and expects the tool to edit in place.
Tools that don't behave like that need options:

- **statix**: `fix` only accepts a single path, so set `no-positional-arg-support = true`
  (treefmt then runs it once on the tree).
- **deadnix**: needs `--edit`, otherwise it only reports.
- **Order**: formatters on the same file run by `priority`, lower first (default 0). Run code
  fixers (statix, deadnix, `ruff check --fix`) before the formatter, and pure linters
  (shellcheck) after it, so they see the final code.
- **rustfmt**: when called on single files it does not read the edition from `Cargo.toml`.
  Pass `--edition` matching the crate (e.g. `"--edition" "2024"`), or set `edition` in
  `rustfmt.toml`.
- Tools that need dependencies on `PATH` at runtime: list them in `runtimeInputs = [ … ];`
  next to `settings`.

## Standard tools per language

Only add these when the language is in the repo, and prefer what the project already uses.

| Files | Tool | `command` / `options` |
| --- | --- | --- |
| `*.nix` | nixfmt, statix, deadnix | always; see example |
| `*.sh` | shfmt + shellcheck | see example |
| `*.rs` | rustfmt | `lib.getExe pkgs.rustfmt`, `[ "--edition" "2024" ]` |
| `*.go` | gofmt | `lib.getExe' pkgs.go "gofmt"`, `[ "-w" ]` |
| `*.py`, `*.pyi` | ruff | two entries: `[ "check" "--fix" ]` (priority -1) and `[ "format" ]` |
| `*.js`, `*.ts`, `*.jsx`, `*.tsx`, `*.css`, `*.json`, `*.md`, `*.yaml` | prettier | `lib.getExe pkgs.prettier`, `[ "--write" ]` (use biome instead if the project does) |
| `*.c`, `*.h`, `*.cpp`, `*.hpp` | clang-format | `lib.getExe' pkgs.clang-tools "clang-format"`, `[ "-i" ]` |
| `*.hs` | ormolu or fourmolu (whichever the project uses) | `[ "--mode" "inplace" ]` |
| `*.toml` | taplo | `lib.getExe pkgs.taplo`, `[ "format" ]` |
| `.github/workflows/*.yml` | actionlint | `lib.getExe pkgs.actionlint` |

Linters that need the whole project built or its dependencies (clippy, eslint with plugins,
mypy, `go vet`) don't belong in treefmt. Add them as separate `checks` derivations instead.

## Pinning formatters separately

Formatters come from the flake's nixpkgs by default, so a nixpkgs bump can bring a new
formatter version that reformats many files in the same commit as the toolchain upgrade. If
the user wants to avoid that, give the formatters their own input and update it
deliberately:

```nix
inputs.nixpkgs-formatters.url = "https://channels.nixos.org/nixpkgs-unstable/nixexprs.tar.zst";

formatter = builtins.mapAttrs (
  _system: pkgs: pkgs.treefmt.withConfig { … }
) inputs.nixpkgs-formatters.legacyPackages;
```

`nix flake update nixpkgs` then leaves formatting alone; `nix flake update nixpkgs-formatters`
updates it on its own commit. Don't do this by default: it is a second nixpkgs to download.

## Pitfalls

- **New files are ignored** by `nix fmt`/`nix flake check` until git tracks them
  (`git add -N <file>`).
- **`no formatter for path` noise**: `on-unmatched = "info"` keeps unmatched files quiet.
  Put generated or vendored files into `excludes`.
- **Check passes locally but fails in CI** (or vice versa): someone ran a globally installed
  formatter of another version. Point them to `nix fmt` / the dev shell's `treefmt`.
