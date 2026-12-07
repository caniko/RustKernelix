# RustKernelix

Build and deploy out-of-tree Rust Linux kernel modules with Nix.

[![License: GPL-2.0](https://img.shields.io/badge/License-GPL--2.0-blue.svg)](LICENSE)

## Why RustKernelix?

Linux Rust kernel modules must be built through Kbuild (`make -C $KDIR`), not
`cargo build`. Kbuild supplies the required compiler flags and bindgen
invocations, and RustKernelix uses the rustc from the supplied `kernel`'s
`moduleBuildDependencies` so the module matches the ABI of that kernel. On
NixOS, build against `config.boot.kernelPackages.kernel` so the module matches
the booted kernel.

The builder rejects kernels without `kernel.withRust == true` at evaluation time.
If set, `rustcVersion` is checked against the kernel's bundled rustc in
`preBuild`, before module compilation.

## Quick Start

Scaffold a project with `nix flake init`:

```bash
nix flake init -t github:caniko/RustKernelix
```

Note: `templates/default/` still contains an unsupported `codeberg:` flake URL
(`templates/default/flake.nix`), an obsolete `withRust = true` kernel override,
a hardcoded `rustcVersion`, and the pre-6.17 `author:` field in
`src/my_module.rs`. After scaffolding, update those to match the walkthrough
below.

Or add this input to an existing flake:

```nix
{
  inputs.rustkernelix = {
    url = "github:caniko/RustKernelix";
    inputs.nixpkgs.follows = "nixpkgs";
  };
}
```

## Usage

### Building a Kernel Module

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    rustkernelix = {
      url = "github:caniko/RustKernelix";
      inputs.nixpkgs.follows = "nixpkgs";
    };
  };

  outputs = { nixpkgs, rustkernelix, ... }: let
    system = "x86_64-linux";
    pkgs = import nixpkgs { inherit system; };
    kernel = pkgs.linuxPackages_latest.kernel.override {
      structuredExtraConfig = {
        RUST = pkgs.lib.kernel.yes;
      };
    };
  in {
    packages.${system}.default = rustkernelix.lib.buildRustKernelModule {
      inherit kernel;
      src = ./src;          # Directory with Kbuild, Makefile, and .rs files
      pname = "my-module";
      version = "0.1.0";
    };
  };
}
```

Add three files to `src/`:

**`src/my_module.rs`**:
```rust
// SPDX-License-Identifier: GPL-2.0
use kernel::prelude::*;

module! {
    type: MyModule,
    name: "my_module",
    authors: ["Your Name"],
    description: "My Rust kernel module",
    license: "GPL",
}

struct MyModule;

impl kernel::Module for MyModule {
    fn init(_module: &'static ThisModule) -> Result<Self> {
        pr_info!("my_module: loaded\n");
        Ok(MyModule)
    }
}

impl Drop for MyModule {
    fn drop(&mut self) {
        pr_info!("my_module: unloaded\n");
    }
}
```

**`src/Kbuild`**:
```makefile
obj-m := my_module.o
```

**`src/Makefile`**:
```makefile
KDIR ?= /lib/modules/$(shell uname -r)/build

default:
	$(MAKE) -C $(KDIR) M=$(CURDIR) LLVM=1

modules_install:
	$(MAKE) -C $(KDIR) M=$(CURDIR) LLVM=1 modules_install

clean:
	$(MAKE) -C $(KDIR) M=$(CURDIR) LLVM=1 clean
```

Build the module:

```bash
nix build
```

### NixOS Module

Pass `rustkernelix` through `specialArgs` and build the module against
`config.boot.kernelPackages.kernel` so it targets the same kernel NixOS boots:

```nix
# In your system flake:
nixosConfigurations.my-host = nixpkgs.lib.nixosSystem {
  system = "x86_64-linux";
  specialArgs = { inherit rustkernelix; };
  modules = [ ./configuration.nix ];
};

# In configuration.nix:
{ config, rustkernelix, ... }: {
  imports = [ rustkernelix.nixosModules.default ];

  rustKernelix = {
    modules = [
      (rustkernelix.lib.buildRustKernelModule {
        kernel = config.boot.kernelPackages.kernel;
        src = ./src;
        pname = "my-module";
        version = "0.1.0";
      })
    ];
    autoload = [ "my_module" ];        # Load at boot
  };
}
```

### Development Shell

Pass your kernel's exact `rustcVersion` to pin a matching toolchain with
rust-analyzer, clippy, fmt, rust-src, clang, and LLVM. For a stock kernel from
the same `pkgs` set, use `pkgs.rustc.version`; for custom kernels, use the
rustc version reported in the builder's `preBuild` log:

```nix
devShells.${system}.default = rustkernelix.lib.mkDevShell {
  inherit system;
  rustcVersion = pkgs.rustc.version;  # Must match your kernel's Rust version
};
```

### Userspace Companion Tools

Build companion CLI tools with [crane](https://github.com/ipetkov/crane) for
incremental builds and artifact caching:

```nix
packages.${system}.my-tool = rustkernelix.lib.buildUserspaceTool {
  inherit system;
  src = ./my-tool;
  pname = "my-tool";
  version = "0.1.0";
};
```

## Prerequisites

The kernel needs `CONFIG_RUST=y` (which causes nixpkgs to derive
`kernel.withRust = true`, the attribute RustKernelix checks). In NixOS:

```nix
boot.kernelPackages = pkgs.linuxPackages_latest.extend (final: prev: {
  kernel = prev.kernel.override {
    structuredExtraConfig = {
      RUST = pkgs.lib.kernel.yes;
    };
  };
});
```

Or override the kernel directly:

```nix
kernel = pkgs.linuxPackages_latest.kernel.override {
  structuredExtraConfig = {
    RUST = pkgs.lib.kernel.yes;
  };
};
```

If a kernel's `dev` output omits `scripts/target.json`, `lib/builder.nix`
invokes the kernel's `scripts/generate_rust_target.rs` during `preBuild`, which
panics on Linux 6.19 ARM64 kernels.

## API Reference

### `lib.buildRustKernelModule`

| Argument | Type | Required | Description |
|---|---|---|---|
| `kernel` | package | yes | Kernel package with `kernel.withRust == true` (enabled via `CONFIG_RUST=y`) |
| `src` | path | yes | Directory containing `Kbuild`, a wrapper `Makefile` (see `src/Makefile` above), and `.rs` files |
| `pname` | string | yes | Package name |
| `version` | string | yes | Package version |
| `rustcVersion` | string | no | Expected kernel rustc version; checked in `preBuild` before module compilation |
| `extraMakeFlags` | list | no | Additional flags passed to Kbuild |
| `meta` | attrs | no | Additional meta attributes |

### `lib.mkDevShell`

| Argument | Type | Required | Description |
|---|---|---|---|
| `system` | string | yes | Architecture (e.g., `"x86_64-linux"`) |
| `rustcVersion` | string | yes | Exact rustc version to pin (e.g., `pkgs.rustc.version`) |

### `lib.buildUserspaceTool`

For CLI tools, NOT kernel modules.

| Argument | Type | Required | Description |
|---|---|---|---|
| `system` | string | yes | Architecture |
| `src` | path | yes | Cargo project source |
| `pname` | string | yes | Package name |
| `version` | string | yes | Package version |
| `rustcVersion` | string | no | Rust toolchain version (defaults to latest stable) |

### `nixosModules.default`

| Option | Type | Default | Description |
|---|---|---|---|
| `rustKernelix.modules` | list of packages | `[]` | Module packages for `boot.extraModulePackages` |
| `rustKernelix.autoload` | list of strings | `[]` | Module names for `boot.kernelModules` (applied only when `rustKernelix.modules` is non-empty) |

## Binary Cache

A public Cachix binary cache (`rustkernelix.cachix.org`) is planned, but a
verified public signing key is not yet published in `flake.nix`. Do not add a
placeholder key to your Nix configuration; cache setup instructions will be
added once a verified key is available.

## Troubleshooting

### "kernel does not have Rust support (withRust != true)"

Enable `CONFIG_RUST=y` in the kernel package (nixpkgs derives `kernel.withRust`
from `CONFIG_RUST`):

```nix
kernel = pkgs.linuxPackages_latest.kernel.override {
  structuredExtraConfig = {
    RUST = pkgs.lib.kernel.yes;
  };
};
```

### "rustc not found in PATH"

The kernel's `moduleBuildDependencies` lacks the Rust toolchain. Check
`CONFIG_RUST` and rebuild the kernel with `structuredExtraConfig.RUST = pkgs.lib.kernel.yes`.

### "rustc version mismatch"

Set `rustcVersion` to the rustc version printed after `Found:` in the error, or
rebuild the kernel with the expected Rust version. If your flake exposes the
kernel package as `kernel`, run `nix eval --raw '.#kernel.modDirVersion'` to
confirm the target kernel version.

### Missing stable toolchain in `mkDevShell` or `buildUserspaceTool`

`mkDevShell` and `buildUserspaceTool` select stable Rust toolchains through
`rust-overlay`. If evaluation fails because a requested `rustcVersion` is not
present in `rust-overlay`, check
[rust-overlay stable manifests](https://github.com/oxalica/rust-overlay/tree/master/manifests/stable)
or update the `rust-overlay` flake input.

## Examples

[`examples/hello-rust-mod/`](examples/hello-rust-mod/) is a minimal example
module (like `templates/default/`, it still uses the pre-6.17 `author:` field in
`module!`, whereas Linux 6.17+ requires `authors: [...]` as shown in the
walkthrough above).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, formatting, and submissions.

## License

The framework is GPL-2.0-only; see [LICENSE](LICENSE). Out-of-tree modules need
a GPL-compatible license to access GPL-only kernel symbols.
