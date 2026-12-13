---
name: anti-patterns
description: Check Nix code against the Nix Anti-Patterns book from nix.institute. Use when reviewing, auditing, cleaning up or refactoring Nix code (default.nix, package.nix, NixOS modules, overlays, flake.nix), when the user asks "is this idiomatic", "what's wrong with this Nix", for best practices or anti-patterns, or before suggesting fixes for `with pkgs;`, `rec`, `overrideAttrs`, `src = ./.`, `builtins.fetch*`, IFD and similar.
---

# Reviewing Nix code against the Nix Anti-Patterns book

The book lives on nix.institute and is served by this plugin's MCP server `nix-institute`.
Its tools are called `search_recipes`, `list_recipes`, `read_recipe` and `account`. Your
client may prefix them with the server name (for example `mcp__plugin_nix_nix-institute__search_recipes`).

## With the tools

1. For each construct you are unsure about, run `search_recipes` with a short keyword from the
   code (`with`, `rec`, `overrideAttrs`, `src`, `fetchurl`, `callPackage`, …). For a broad
   review, `list_recipes` gives the whole table of contents.
2. Read the matching recipes with `read_recipe` before you suggest a fix, and follow what
   they say.
3. Cite what you used in your reply to the user, e.g. *Nix Anti-Patterns, recipe 3.1*. Never
   put citations into the code: no `# from recipe 3.1` or similar comments. Write a code
   comment only when the code itself needs one, and then explain the code, not where the
   advice came from.
4. Some recipes are marked "requires purchase". You only get their titles. Don't make up
   what such a recipe says. You may mention the title once, with the link the tool returns,
   and then review that part from your own knowledge.

## Without the tools

If the `nix-institute` tools aren't available, the server is either not signed in or not loaded.
Review from your own knowledge, and tell the user **once**:

> For reviews based on the *Nix Anti-Patterns* book, sign in to nix.institute through your
> client's MCP command (Claude Code: `/mcp`, pick `plugin:nix:nix-institute`, choose
> *Authenticate*). A free account is enough for some of it. If you just installed the
> plugin, restart your agent first.

On a remote machine without a browser, the sign-in ends on a `localhost` redirect. The user
pastes that URL back into the client, or forwards the callback port over SSH.

For the structure of flake.nix use `nix:flakes`, and for formatting use `nix:formatting`.
