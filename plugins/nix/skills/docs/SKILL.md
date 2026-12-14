---
name: docs
description: Look up packages, lib functions, the official NixOS and Nixpkgs manuals and every NixOS option, for the exact nixpkgs the project uses, by asking the project's own Nix and mddocs.nix.center. Use before adding a package by name or overriding one, before writing or changing NixOS configuration or modules (services.*, networking.*, boot.*, systemd.*, users.*), before using a nixpkgs build helper, fetcher or lib function (buildGoModule, buildPythonPackage, rustPlatform, fetchFromGitHub, lib.*, overrides, cross-compilation), when an option or attribute is unknown, renamed or removed, and when upgrading between NixOS releases.
allowed-tools: Bash(curl -sL https://mddocs.nix.center/*) Bash(nix eval *) Bash(nix search *) Bash(nix build --dry-run *)
---

# NixOS and Nixpkgs docs

## Ask the project's Nix first

For packages and functions, the evaluator is the exact source: it sees the nixpkgs the project
pins, not whatever release a website or your memory has. In a flake, `--inputs-from .` resolves
`nixpkgs` to the project's locked input. Without a flake, `-f '<nixpkgs>'` takes the place of
`--inputs-from . nixpkgs#` (`nix eval --raw -f '<nixpkgs>' ripgrep.version`), but that nixpkgs
may differ from the one the project builds with.

- **Does a package exist, which version:** `nix eval --raw --inputs-from . nixpkgs#ripgrep.version`.
  An error means the attribute doesn't exist in that nixpkgs: don't use it.
- **How a package is built:** `nix eval --raw --inputs-from . nixpkgs#ripgrep.meta.position`
  prints `/nix/store/…/pkgs/by-name/ri/ripgrep/package.nix:68`. Read that file before overriding
  the package or guessing its inputs, flags or outputs.
- **Docs of a `lib` or `builtins` function:**
  `printf ':doc lib.optionalString\n' | nix repl --inputs-from . nixpkgs` prints its doc comment
  with type and examples. `builtins.*` works in a plain `nix repl`.
- **A package whose name you don't know:**
  `nix search --inputs-from . nixpkgs '^ripgrep' 2>/dev/null`. It evaluates all of nixpkgs and
  takes a while, so prefer `nix eval` when you have a likely name.
- **Will it build locally or come from the binary cache:** `nix build --dry-run .#foo`.

For NixOS options, the manuals and the release notes, use mddocs.nix.center.

## mddocs.nix.center

https://mddocs.nix.center serves the NixOS manual, the Nixpkgs manual, all NixOS options and the
release notes as small Markdown files, for the current stable release and for unstable. Look
things up there instead of relying on memory: option names, types, defaults and build-helper
arguments change between releases.

Fetch with `curl -sL`. If you have no shell, use your web fetch tool and ask for the text verbatim.
Summaries lose exact types and defaults.

### 1. Pick the release

Use the release of the nixpkgs the project uses (the examples below use `26.11`):

- `flake.lock`, the `nixpkgs` input's `original.ref`: `nixos-26.11` → `26.11`,
  `nixos-unstable` or `nixpkgs-unstable` → `unstable`.
- No flake: `nix-instantiate --eval -E '(import <nixpkgs> {}).lib.version'`, or `nixos-version`
  on NixOS. A version with `pre` → `unstable`.
- Otherwise, or for a release the site doesn't have: `stable`.

The available releases are listed at https://mddocs.nix.center/llms.txt. Always write the full
URL in `curl` commands, without shell variables.

### 2. Look it up

**A NixOS option.** Find its file, then print only that option:

```bash
curl -sL https://mddocs.nix.center/26.11/nixos-options/names.tsv | awk -F'\t' '$1=="services.nginx.clientMaxBodySize"{print $2}'
curl -sL https://mddocs.nix.center/26.11/nixos-options/services.nginx.md | awk '/^## services.nginx.clientMaxBodySize /{p=1;print;next} /^## /{p=0} p'
```

To browse a whole module, list its options with `grep '^## '` on its file before reading all of it.
Some option files are large.

**Nixpkgs (packaging, build helpers, fetchers, `lib`) or the NixOS manual (modules, tests,
administration):** grep the index, then read the chunk:

```bash
curl -sL https://mddocs.nix.center/26.11/nixpkgs/index.md | grep -i 'buildGoModule'
curl -sL https://mddocs.nix.center/26.11/nixpkgs/sec-language-go.md
```

Use `nixos/index.md` for the NixOS manual.

**Upgrading between releases:** read the release notes of the target release, especially the
backward-incompatible changes:

```bash
curl -sL https://mddocs.nix.center/26.11/nixos-release-notes/index.md
curl -sL https://mddocs.nix.center/26.11/nixpkgs-release-notes/index.md
```

### 3. Use it

- Follow what the docs say for that release, even where it differs from what you remember.
- If the docs have no option or attribute by that name, don't invent one. Say so and check the
  release notes for a rename.
- In your reply, link the page you used, e.g. https://mddocs.nix.center/26.11/nixpkgs/sec-language-go.md.
  Don't put such links or citations into code comments.

For flake structure use `nix:flakes`, for formatting `nix:formatting`, for reviews `nix:anti-patterns`.
