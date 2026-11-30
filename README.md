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
| `nix:formatting` | `nix fmt`, treefmt, and formatting checks in `nix flake check` |

Claude picks the right skill on its own. Just ask, e.g. *"create a flake for this project"* or
*"clean up my flake.nix"*.

The skills work without an account. Sign in to nix.institute for more: run
`/mcp`, pick `plugin:nix:nix-institute` and choose *Authenticate*.

| | You get |
| --- | --- |
| No account | The skills above |
| Free account | Claude can use all free content on nix.institute, such as this month's free recipe from the *Nix Anti-Patterns* book |
| Customer | Everything you bought, as soon as you buy it |

## Want to go deeper?

Courses and trainings at [nix.institute](https://nix.institute).

## License

Copyright © 2026 Applicative Systems GmbH. Free to use, share and adapt under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit Nixcademy.
The Nixcademy and nix.institute names and logos are not covered by this license.
See [LICENSE](LICENSE).

By contributing to this repository, you agree that your contributions are licensed
under the same terms.

## Development

```sh
claude plugin validate .               # marketplace manifest
claude plugin validate plugins/nix     # plugin, skills
claude --plugin-dir plugins/nix        # try local changes
```

The plugin's MCP server always points at https://nix.institute/mcp (the directory requires a
fixed URL). To test against a development instance, add it as a separate server:

```sh
claude mcp add --transport http nix-institute-dev https://<your-tunnel>.ngrok-free.dev/mcp
```
