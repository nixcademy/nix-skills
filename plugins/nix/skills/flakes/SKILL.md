---
name: flakes
description: How to structure a flake.nix. Use whenever creating a new flake.nix, running or replacing `nix flake init`, or refactoring an existing flake — adding packages or dev shells, adding overlays or nixpkgs config (allowUnfree, CUDA), supporting more systems, or removing flake-utils / flake-parts / hardcoded system lists.
---

# Structuring flake.nix

Flake outputs are per system (`packages.x86_64-linux.hello`).
Users cannot pick the system on the command line, so every flake has to enumerate systems statically.
Reduce code lines and flake inputs.
Pick the **first** level below that covers what the project needs.

## Level 1 (default): map over `legacyPackages`

This is the standard style that `nix flake init` produces, also called "tomberek trick".
Use it unless the project needs nixpkgs config or
overlays at import time.

```nix
{
  description = "A very basic flake";

  inputs = {
    nixpkgs.url = "https://channels.nixos.org/nixpkgs-unstable/nixexprs.tar.zst";
  };

  outputs = inputs: {
    packages = builtins.mapAttrs (system: pkgs: {
      my-tool = pkgs.callPackage ./my-tool.nix { };
      my-server = pkgs.callPackage ./my-server.nix { };

      default = inputs.self.packages.${system}.my-tool;
    }) inputs.nixpkgs.legacyPackages;

    devShells = builtins.mapAttrs (system: pkgs: {
      default = pkgs.mkShell {
        inputsFrom = [ inputs.self.packages.${system}.default ];
        packages = [
          pkgs.jq
          pkgs.ripgrep
        ];
      };
    }) inputs.nixpkgs.legacyPackages;
  };
}
```

Why:

- The basic flakes boilerplate code should not require external helpers.
  The flake supports every system nixpkgs supports, and it keeps up as nixpkgs
  adds or drops platforms. Hardcoded lists go stale. If the user deliberately
  wants to limit the systems, use Level 3 with its explicit `systems` list.
- `legacyPackages` is the already-instantiated nixpkgs set.
  It's called "legacy" only because it doesn't fit the flat `packages.<system>`
  schema (it has nested sets like `python3Packages` and functions like `mkShell`).
  The packages are not legacy. Reusing it is cheaper than
  `import nixpkgs { inherit system; }`, which creates a new nixpkgs instance
  (evaluation time and memory) every time.
  All flakes that share the same nixpkgs (e.g. via the flakes `follows` mechanism),
  also share the same `legacyPackages` instance.
- Put each package in its own file and call it with
  `pkgs.callPackage ./file.nix { }`. This is also called "package normal form".

## Level 2: own packages visible inside `pkgs` (overlay via `pkgs.extend`)

Use this when packages depend on each other through `pkgs`, or when you want static or
cross builds of your own packages. A package added with an overlay is also available
through `pkgsStatic` and `pkgsCross.*`, so those builds need no extra code.

Both attributes go directly inside `outputs = inputs: { … }`. `overlays` is not per
system, so it must stay outside the `mapAttrs`.

```nix
overlays.default = final: prev: {
  my-tool = final.callPackage ./my-tool.nix { };
};

packages = builtins.mapAttrs (
  system: pkgs':
  let
    pkgs = pkgs'.extend inputs.self.overlays.default;
  in
  {
    inherit (pkgs) my-tool;
    my-tool-static = pkgs.pkgsStatic.my-tool;
    default = pkgs.my-tool;
  }
) inputs.nixpkgs.legacyPackages;
```

`pkgs'.extend` creates one new nixpkgs instance per system, just like
`import nixpkgs` would. That's the price for having your packages inside `pkgs`,
so only go to Level 2 when you need that.

Providing packages via the packages output and overlays leaves users the choice
if they want the package from the flake's pkgs or if they inject it into their own.

## Level 3: nixpkgs config at import time (`eachSystem` helper)

Use this when you need nixpkgs config such as `config.allowUnfree` or `cudaSupport`.
`legacyPackages` can't provide these, so import nixpkgs per system. If you only need an
overlay, use Level 2 instead. Write the
small helper inline instead of adding flake-utils. It saves a flake input, and the system list
stays visible at the top of `flake.nix`.

```nix
{
  description = "Minimal starter flake";

  inputs = {
    nixpkgs.url = "https://channels.nixos.org/nixpkgs-unstable/nixexprs.tar.zst";
  };

  outputs =
    inputs:
    let
      systems = [
        "x86_64-linux"
        "aarch64-linux"
        "aarch64-darwin"
      ];

      eachSystem =
        systems: f:
        builtins.foldl' (
          a: s: a // builtins.mapAttrs (k: v: (a.${k} or { }) // { ${s} = v; }) (f s)
        ) { } systems;
    in
    eachSystem systems (
      system:
      let
        pkgs = import inputs.nixpkgs {
          inherit system;
          config.allowUnfree = true;
        };
      in
      {
        packages = {
          default = pkgs.hello;
          inherit (pkgs) hello;
        };

        devShells.default = pkgs.mkShell {
          inputsFrom = [ inputs.self.packages.${system}.default ];
        };
      }
    );
}
```

Starting point: `nix flake init -t github:applicative-systems/templates#default`
(Level 1: `#minimal`).

## flake-parts and flake-utils

- **Don't add flake-utils** (or similar helpers) to enumerate systems. Each extra input ends
  up in every downstream user's `flake.lock`, often as many pinned copies. Level 1 or Level 3
  does the same job without an input.
- **Use flake-parts only for its extra features** (its module system, reusable flake
  modules), never just for enumerating systems. If the project already uses flake-parts
  for those features, keep it.

## When refactoring an existing flake

1. Run `nix flake show` before changing anything, and keep the output for comparison.
2. Choose the lowest level that covers what the flake actually uses. Replace
   `flake-utils.lib.eachDefaultSystem` / `eachSystem` and hardcoded system lists with
   it.
3. Remove inputs that are no longer used, then run `nix flake lock` so they are dropped from
   `flake.lock`.
4. Run `nix flake show` again and compare. Package and dev shell names should be the
   same. With Level 1, expect more systems than before (every system nixpkgs lists).
   Then run `nix flake check`.
5. Tell the user which level you chose and why, and which inputs you removed.

## Notes

- New files must be tracked by git before the flake can see them (`git add -N <file>`).
- Determinate Nix's `nix flake init` uses different default templates, so on Determinate
  Nix use the templates above explicitly.
- With Level 1 on nixpkgs ≥ 26.11, `nix flake check --all-systems` and
  `nix flake show --all-systems` fail on x86_64-darwin ("Nixpkgs 26.11 has dropped
  support for x86_64-darwin"). Plain `nix flake check` works. If the user needs
  `--all-systems` to pass, use Level 3 with an explicit `systems` list.
