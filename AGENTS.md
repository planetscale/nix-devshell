# nix-devshell

This repo (`planetscale/nix-devshell`) exports shared flake-parts modules consumed by PlanetScale projects.

## Architecture

```
flake.nix                        # exports flakeModules, owns the dev shell for this repo
.github/actions/setup-nix/       # composite action consumers use in CI: install Nix + Actions cache
modules/
  base.nix                       # company-wide tools, sets systems via lib.mkDefault
  nix.nix                        # nixfmt, statix, deadnix as devShells.nix
  go.nix                         # Go toolchain, parameterized by version (mattware + version args)
                                 # exported as a version namespace: flakeModules.go."1.27"
                                 # version = null resolves the toolchain from the consumer's
                                 # go.mod instead; exported as flakeModules.go.fromGoMod
                                 # nix-devshell.go.package defaults to the selected go-bin
  zig.nix                        # Zig toolchain, parameterized by version (mattware + version args)
                                 # exported as a version namespace: flakeModules.zig."0.17"
  teams/
    query-path.nix               # queryPath team module (imports base + adds just)
```

## How Modules Are Exported

Modules are exported via `flake.flakeModules` in `flake.nix`. Two patterns are used:

**Direct path** — for modules that only need nixpkgs (resolved by the consumer's flake-parts):
```nix
base = ./modules/base.nix;
```

**`importApply`** — for modules that need access to *this* flake's own inputs (e.g. `mattware`):
```nix
go = importApply ./modules/go.nix { inherit (inputs) mattware; };
```

`importApply` bakes in the provider-side values at export time. Without it, `inputs.mattware` inside a module would refer to the *consumer's* inputs, where mattware doesn't exist.

**Version namespace** — for toolchain modules that consumers pick a version of at import time (`go`, `zig`):
```nix
go = {
  "1.24" = go "1.24";
  "1.27" = go "1.27";
  fromGoMod = importApply ./modules/go.nix (withMattware // { version = null; });
};
zig = builtins.listToAttrs (
  map (version: {
    name = version;
    value = zig version;
  }) zigVersions
);
```
Consumers import `go."1.27"` / `zig."0.17"` (exactly one — two versions conflict on the `devShells.<name>` attrpath). The zig keys are generated (`0.10` through `0.99`, `1.0` through `1.19`) rather than listed by hand, so a new Zig minor needs no change here: `zig."0.18"` evaluates as soon as the nixpkgs pin carries `zig_0_18`, and on an older pin the module fails and names the missing attribute. The zig module maps the version onto nixpkgs attrs (`zig_0_17`, and `zls_0_17` when that attribute exists); the go module maps it onto mattware attrs (`go-bin_1_27`) and defaults `nix-devshell.go.package` to it.

The go namespace also has `fromGoMod`, which is not a version: it passes `version = null`, and the module calls mattware's `go-bin.fromGoMod` on the consumer's `go.mod` (`self.outPath + "/go.mod"`, overridable with `nix-devshell.go.goMod`). `go.fromGoMod` conflicts with a version entry on `devShells.go`, so importing both fails loudly. The pinned overlay only tracks the last four minor versions, so a `go.mod` naming anything older fails evaluation and names the version.

## Module Structure

A module that needs nix-devshell inputs (like `mattware`) takes them as the first argument:

```nix
{ mattware }: { lib, ... }: {
  perSystem = { system, pkgs, config, ... }: {
    options = {
      nix-devshell.go.package = lib.mkOption {
        type = lib.types.package;
        default = mattware.packages.${system}.go-bin_1_27;
      };
    };
    config = {
      devShells.go = pkgs.mkShell {
        packages = [ config.nix-devshell.go.package pkgs.gopls ];
      };
    };
  };
}
```

A module that only uses nixpkgs (no nix-devshell inputs needed) skips the first argument:

```nix
{ lib, ... }: {
  systems = lib.mkDefault [ "x86_64-linux" "aarch64-linux" "aarch64-darwin" ];
  perSystem = { pkgs, ... }: {
    devShells.base = pkgs.mkShell { ... };
  };
}
```

## Adding a New Module

1. Create `modules/<name>.nix`
2. If it needs `mattware` (or other nix-devshell inputs), use the two-argument form above
3. Export it in `flake.nix`:
   - Direct path if no nix-devshell inputs needed
   - `importApply ./modules/<name>.nix { inherit (inputs) mattware; }` otherwise
4. If it adds a `devShells.<name>`, consumers use `inputsFrom = [ config.devShells.<name> ]`

## Package Sources

- **Go packages** (`go-bin_1_27`, `go-bin_1_24`, etc.) — come from `mattware` (`github:mattrobenolt/nixpkgs`), not upstream nixpkgs. Mattware keeps these more up to date. The `go` namespace maps version strings to these attrs.
- **Zig** (`zig_0_17`/`zls_0_17`) — come from upstream nixpkgs; the zig module uses the matching `zls_<v>` when that attribute exists and omits the language server when it does not (zls trails Zig). Any `0.<minor>` string up to the pin's newest is available without a repo change.
- **Zig tools** (`ziglint`, `zigdoc`) — come from `mattware`

## Key Rules

- **`main` only takes pull requests.** An org ruleset (`Baseline review (org-level)`) requires a pull request with one approving review on the default branch, and it has no bypass actors. Nothing pushes to `main` directly, not even a bot.
- **Everything with a version updates itself.** `update-dependencies.yml` runs every Monday and updates the flake inputs (`nix flake update`, nixpkgs included), the action pins (`pinact run --update --min-age 3`), and the Nix installer patch (URL and SHA-256). It validates the result with `nix flake check`, zizmor and pinact, pushes the `update-deps` branch, opens a pull request and arms auto-merge. Approval is the only step left. When updating by hand, name the inputs: `nix flake lock --update-input <name>`.
- **A new Nix minor is a decision, not a schedule.** The weekly job only moves within the pinned major.minor, because a newer Nix can write a `flake.lock` that consumers' older Nix cannot read. When a minor is out, the job names it in the pull request body and leaves the pin alone.
- **Bot pull requests carry no CI run.** Events triggered by `GITHUB_TOKEN` start no workflows, so nothing runs on `update-deps` after the job pushes it. The job's own validation step is the gate, which is why it repeats the checks `ci.yml` runs.
- **The root `nixpkgs` input is this repo's own pin** — consumers pin nixpkgs independently (do not follow from planetscale)
- **`x86_64-darwin` is not supported** — base sets `lib.mkDefault` to the three supported systems; consumers can restrict further for Linux-only projects
- **`inputsFrom` does not propagate env vars or shellHook** — consumers needing shared config across multiple shells must use a `let mkDevShell = ...` pattern

## The setup-nix Action

`.github/actions/setup-nix` installs Nix and restores the Nix store through
`nix-community/cache-nix-action`. Consumers pin it by SHA:

```yaml
- uses: planetscale/nix-devshell/.github/actions/setup-nix@<sha> # vX.Y.Z
```

Constraints that must not regress:

- `magic-nix-cache-action` is no faster than no cache on Depot runners. Measured
  with all three installers, a warm devShell entry took 29 to 32 seconds, the
  same as a cold one. With plain Nix every store upload fails with
  `405 Method Not Allowed`, once per path. With Determinate Nix the action
  reports `Subscribing to Determinate Nixd build events` and logs no uploads at
  all. `cache-nix-action` restores in 4 to 9 seconds and leaves devShell entry
  at under a second, so use that instead.

  Untested: whether `permissions: actions: write` changes the 405, and why
  Determinate Nix logs no uploads. Do not restate either as fact.
- Every `run:` step in the composite takes its inputs through `env:`, never
  through `${{ }}` interpolation, so zizmor's template-injection audit stays
  quiet.
- All `uses:` in `.github/` stay SHA-pinned with a version comment.
  `.github/workflows/ci.yml` enforces this with `pinact run --check --verify`.
- `pinact` and `zizmor` come from `devShells.dev`. zizmor 1.32.0 failed to
  build because nixpkgs did not provide the AWS-LC it links against. Current
  nixpkgs passes `aws-lc` as a build input, so zizmor builds normally and the
  `nixpkgs` input floats with the other inputs.

## Dev Shell for This Repo

The `.envrc` loads `devShells.dev` through direnv. That shell provides the
treefmt wrapper (`nixfmt`, `statix`, `deadnix`), `pinact`, and `zizmor`. The
default base shell is `devShells.base`.

```bash
nix flake check      # runs treefmt check + validates all devShells
```
