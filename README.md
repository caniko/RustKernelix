# RustKernelix

Build and deploy out-of-tree Rust Linux kernel modules with Nix.

[![License: GPL-2.0](https://img.shields.io/badge/License-GPL--2.0-blue.svg)](LICENSE)

## Why RustKernelix?

Linux Rust kernel modules must be built through Kbuild (`make -C $KDIR`), not
`cargo build`. Kbuild supplies the required compiler flags and bindgen
invocations, and RustKernelix uses the rustc from the target kernel's
`moduleBuildDependencies` so the module matches the ABI of the kernel that will
load it.

The builder rejects kernels without `withRust = true` at evaluation time.
If set, `rustcVersion` is checked against the kernel's bundled rustc in
`preBuild`, before module compilation.

## Quick Start

Scaffold a project with `nix flake init`:

```bash
nix flake init -t codeberg:caniko/RustKernelix
```

Or add this input to an existing flake:

```nix
{
  inputs.rustkernelix = {
    url = "codeberg:caniko/RustKernelix";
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
      url = "codeberg:caniko/RustKernelix";
      inputs.nixpkgs.follows = "nixpkgs";
    };
  };

  outputs = { nixpkgs, rustkernelix, ... }: let
    system = "x86_64-linux";
    pkgs = import nixpkgs { inherit system; };
    kernel = pkgs.linuxPackages_latest.kernel.override { withRust = true; };
  in {
    packages.${system}.default = rustkernelix.lib.buildRustKernelModule {
      inherit kernel;
      src = ./src;          # Directory with Kbuild + .rs files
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
    author: "Your Name",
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

```nix
# In your NixOS configuration:
{
  imports = [ rustkernelix.nixosModules.default ];

  rustKernelix = {
    modules = [ my-module-package ];   # Built with buildRustKernelModule
    autoload = [ "my_module" ];        # Load at boot
  };
}
```

### Development Shell

Pass your kernel's exact `rustcVersion` to pin a matching toolchain with
rust-analyzer, clippy, fmt, rust-src, clang, and LLVM:

```nix
devShells.${system}.default = rustkernelix.lib.mkDevShell {
  inherit system;
  rustcVersion = "1.85.0";  # Must match your kernel's Rust version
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

The kernel needs `CONFIG_RUST=y`, which `withRust = true` enables. In NixOS:

```nix
boot.kernelPackages = pkgs.linuxPackages_latest.extend (final: prev: {
  kernel = prev.kernel.override { withRust = true; };
});
```

Or override the kernel directly:

```nix
kernel = pkgs.linuxPackages_latest.kernel.override { withRust = true; };
```

## API Reference

### `lib.buildRustKernelModule`

| Argument | Type | Required | Description |
|---|---|---|---|
| `kernel` | package | yes | Kernel package with `withRust = true` |
| `src` | path | yes | Directory containing Kbuild + `.rs` files |
| `pname` | string | yes | Package name |
| `version` | string | yes | Package version |
| `rustcVersion` | string | no | Expected kernel rustc version; checked in `preBuild` before module compilation |
| `extraMakeFlags` | list | no | Additional flags passed to Kbuild |
| `meta` | attrs | no | Additional meta attributes |

### `lib.mkDevShell`

| Argument | Type | Required | Description |
|---|---|---|---|
| `system` | string | yes | Architecture (e.g., `"x86_64-linux"`) |
| `rustcVersion` | string | yes | Exact rustc version to pin (e.g., `"1.85.0"`) |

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
| `rustKernelix.autoload` | list of strings | `[]` | Module names for `boot.kernelModules` |

## Binary Cache

RustKernelix publishes pre-built artifacts to Cachix. Add to your NixOS
configuration or `~/.config/nix/nix.conf`:

```
extra-substituters = https://rustkernelix.cachix.org
extra-trusted-public-keys = rustkernelix.cachix.org-1:PLACEHOLDER
```

RustKernelix's own flake declares this cache in `nixConfig`, so Nix prompts for
trust when evaluating it directly. When using RustKernelix as a flake input,
add the substituter and key to your own `nixConfig` or Nix configuration.

## Troubleshooting

### "kernel does not have Rust support (withRust != true)"

Enable Rust in the kernel package:

```nix
kernel = pkgs.linuxPackages_latest.kernel.override { withRust = true; };
```

### "rustc not found in PATH"

The kernel's `moduleBuildDependencies` lacks the Rust toolchain. Check
`CONFIG_RUST` and rebuild the kernel with `withRust = true`.

### "rustc version mismatch"

Set `rustcVersion` to the rustc version printed after `Found:` in the error, or
rebuild the kernel with the expected Rust version. If your flake exposes the
kernel package as `kernel`, run `nix eval --raw '.#kernel.modDirVersion'` to
confirm the target kernel version.

### "rust-overlay does not provide rustc X.Y.Z"

The version is invalid or not yet available. Check
[rust-overlay releases](https://github.com/oxalica/rust-overlay).

## Examples

[`examples/hello-rust-mod/`](examples/hello-rust-mod/) is a minimal working module.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, formatting, and submissions.

## License

The framework is GPL-2.0-only; see [LICENSE](LICENSE). Out-of-tree modules need
a GPL-compatible license to access GPL-only kernel symbols.
