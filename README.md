# Nixcademy skills for Claude

Nix, NixOS and flakes expertise for Claude Code, from [Nixcademy](https://nixcademy.com).

## Install

In Claude Code:

```
/plugin marketplace add nixcademy/nix-skills
/plugin install nix@nixcademy
```

## What you get

| Skill | Helps with |
| --- | --- |
| `nix:flakes` | Creating and refactoring flake.nix files the Nixcademy way |

Claude picks the right skill on its own. Just ask, e.g. *"create a flake for this project"* or
*"clean up my flake.nix"*.

## Want to go deeper?

Courses and trainings at [nix.institute](https://nix.institute).

## Development

```sh
claude plugin validate .               # marketplace manifest
claude plugin validate plugins/nix     # plugin, skills
claude --plugin-dir plugins/nix        # try local changes
```
