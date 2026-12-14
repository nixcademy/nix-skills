# Nixcademy skills for Claude

Nix, NixOS and flakes expertise for Claude Code, from [Nixcademy](https://nixcademy.com).

## Install

Run these once, inside your agent.

**Claude Code** ([plugin docs](https://code.claude.com/docs/en/discover-plugins))

```
/plugin marketplace add nixcademy/nix-skills
/plugin install nix@nixcademy
/reload-plugins
```

**Oh My Pi** ([plugin docs](https://omp.sh/docs/plugins))

```
/marketplace add nixcademy/nix-skills
/marketplace install nix@nixcademy
/reload-plugins
```

## Update

We update the skills often. Pull the latest version like this:

**Claude Code**, from your shell:

```
claude plugin marketplace update nixcademy
claude plugin update nix@nixcademy
```

Then run `/reload-plugins` in open sessions. Or turn on auto-update once and forget about it:
`/plugin`, tab *Marketplaces*, pick `nixcademy`, *Enable auto-update*.

**Oh My Pi**, inside omp:

```
/marketplace update nixcademy
/marketplace upgrade nix@nixcademy
/reload-plugins
```

Or turn on auto-update once, from your shell: `omp config set marketplace.autoUpdate auto`.

## What you get

| Skill | Helps with |
| --- | --- |
| `nix:flakes` | Creating and refactoring flake.nix files the Nixcademy way |
| `nix:formatting` | `nix fmt`, treefmt, and formatting checks in `nix flake check` |
| `nix:docs` | Looking up NixOS options and the NixOS and Nixpkgs manuals for your nixpkgs release |
| `nix:anti-patterns` | Reviewing Nix code against the *Nix Anti-Patterns* book (needs sign-in, see below) |

Claude picks the right skill on its own. Just ask, e.g. *"create a flake for this project"* or
*"clean up my flake.nix"*.

The skills work without an account. Sign in to nix.institute for more:

- **Claude Code:** run `/mcp`, pick `plugin:nix:nix-institute` and choose *Authenticate*
  ([MCP docs](https://code.claude.com/docs/en/mcp)).
- **Oh My Pi:** run `/mcp reauth nix-institute` ([MCP docs](https://omp.sh/docs/mcp)). If that
  name isn't found, `/mcp list` shows the right one.
- **Other agents:** use their MCP sign-in command.

If the server doesn't show up, run `/reload-plugins` or restart your agent.
Working over SSH? The sign-in ends on a `localhost` redirect: paste that URL back into your
client, or forward the callback port (`ssh -L <port>:localhost:<port> …`).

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
