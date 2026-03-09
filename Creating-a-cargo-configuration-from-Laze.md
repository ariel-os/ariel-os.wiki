This document describes how the current version of Laze can be used to create a working Cargo setup, allowing integration with more IDEs (RustRover was used to verify) to give auto-complete and test support. Also allows simply running cargo build/run/test etc from the command line.

# Prerequisites
The edits suggested in this document may actually break the laze build, so any changes suggested here should be commented out in order to repeat the process after the first run.

# Exporting Laze
We start by creating a vscode export from Laze, using the build command. In this example the espressif-esp32-s3-devkitc-1 board is used:
```laze build -b espressif-esp32-s3-devkitc-1 vscode-config ```
This generates the file .vscode/settings.json. The contents will look something like this:
```
{
  "rust-analyzer.cargo.buildScripts.overrideCommand": [
    "cargo",
    "check",
    "--config",
    "./build/imports/ariel-os/ariel-os-cargo.toml",
    "-Zbuild-std=core,alloc",
    "--features=ariel-os/semihosting,ariel-os/single-core,ariel-os/executor-thread,ariel-os/esp-println,ariel-os/panic-printing,ariel-os/debug-console,ariel-os/idle-threads,ariel-os/log",
    "--message-format=json"
  ],
  "rust-analyzer.cargo.features": [
    "ariel-os/semihosting",
    "ariel-os/single-core",
    "ariel-os/executor-thread",
    "ariel-os/esp-println",
    "ariel-os/panic-printing",
    "ariel-os/debug-console",
    "ariel-os/idle-threads",
    "ariel-os/log"
  ],
  "rust-analyzer.check.allTargets": false,
  "rust-analyzer.check.command": "clippy",
  "rust-analyzer.check.extraArgs": [
    "--config",
    "./build/imports/ariel-os/ariel-os-cargo.toml",
    "-Zbuild-std=core,alloc",
    "--features=ariel-os/semihosting,ariel-os/single-core,ariel-os/executor-thread,ariel-os/esp-println,ariel-os/panic-printing,ariel-os/debug-console,ariel-os/idle-threads,ariel-os/log"
  ],
  "rust-analyzer.files.watcher": "server",
  "rust-analyzer.server.extraEnv": {
    "CARGO_BUILD_TARGET": "xtensa-esp32s3-none-elf",
    "CARGO_TARGET_DIR": "./build/bin/espressif-esp32-s3-devkitc-1/cargo",
    "CARGO_TARGET_XTENSA_ESP32S3_NONE_ELF_RUNNER": "espflash flash --monitor ",
    "CARGO_TARGET_XTENSA_ESP32S3_NONE_ELF_RUSTFLAGS": "--cfg context=\"espressif-esp32-s3-devkitc-1\" --cfg context=\"esp32-s3-wroom-1\" --cfg context=\"esp32s3\" --cfg context=\"esp\" --cfg context=\"ariel-os\" --cfg context=\"default\" -Clink-arg=-Tlinkall.x -Cembed-bitcode=yes -Clto=fat -Ccodegen-units=1 --cfg context=\"xtensa\" --cfg nightly -Clink-arg=-Tisr_stack_xtensa.x",
    "CONFIG_BOARD": "espressif-esp32-s3-devkitc-1",
    "CONFIG_EXECUTOR_STACKSIZE": "8192",
    "CONFIG_ISR_STACKSIZE": "32768",
    "CONFIG_WIFI_NETWORK": "test-wifi",
    "CONFIG_WIFI_PASSWORD": "test-password",
    "DEBUG_LOG_LEVEL": "",
    "OPENOCD_ARGS": "",
    "RUSTFLAGS": "--cfg context=\"espressif-esp32-s3-devkitc-1\" --cfg context=\"esp32-s3-wroom-1\" --cfg context=\"esp32s3\" --cfg context=\"esp\" --cfg context=\"ariel-os\" --cfg context=\"default\" -Clink-arg=-Tlinkall.x -Cembed-bitcode=yes -Clto=fat -Ccodegen-units=1 --cfg context=\"xtensa\" --cfg nightly -Clink-arg=-Tisr_stack_xtensa.x",
    "RUSTUP_TOOLCHAIN": "esp",
    "SCRIPTS": "./scripts",
    "TARGET_CC": "xtensa-esp32s3-elf-gcc",
    "TARGET_CFLAGS": "-mlongcalls"
  }
}
```
The contents of this file, along with some additional edits, will be adjusted and spread over 3 files
## Cargo.toml
### Features
The features that should be enabled in Ariel OS are copied over to this file. They appear in multiple places in the settings.json file, the easiest place to copy from is the `"rust-analyzer.cargo.features": [...]` block. This block should be placed in Cargo.toml, formatted as content of a ```
[features]
default = [
...
]``` -block.
### Linter
Ariel OS passes some context directly to rustc, which will generate a warning. This can be solved without disabling the warning by adding the following to the linter options:
```
[lints.rust]
# Warn for unexpected config flags, except #[cfg(context = "foo")]
# Prefer adding the option in .cargo/config.toml. If passing manually to rustc, add here
unexpected_cfgs = { level = "warn", check-cfg = [
    'cfg(context, values(any()))',
] }
```

### cargo patch
Ariel OS packages specific versions of some crates. An out-of-tree application should reference those same libraries, or linker errors will arise. Locate the ariel-os-cargo.toml file in the Ariel OS git and copy any content in its `[patch.crates-io]` block. Some of these patches may be unused and will generate a warning. You can comment these lines.

### Final Cargo.toml file example
```
[package]
name = "test-esp32"
version = "0.1.0"
edition = "2024"

[dependencies]
ariel-os.path = "../ariel-os-nedap-fork/src/ariel-os"

[lints.rust]
# Warn for unexpected config flags, except #[cfg(context = "foo")]
# Prefer adding the option in .cargo/config.toml. If passing manually to rustc, add here
unexpected_cfgs = { level = "warn", check-cfg = [
    'cfg(context, values(any()))',
] }

####### The part below this line comes from the laze export #########

[features]
default = [
    "ariel-os/semihosting",
    "ariel-os/single-core",
    "ariel-os/executor-thread",
    "ariel-os/esp-println",
    "ariel-os/panic-printing",
    "ariel-os/log",
    "ariel-os/debug-console",
    "ariel-os/idle-threads",
]

######## The patches below this line are copied from ariel-os-cargo.toml of Ariel OS #########
[patch.crates-io]
# ariel-os embassy forks

# includes bt-hci 0.6.0 update
#cyw43 = { git = "https://github.com/ariel-os/embassy", rev = "603583d9" } # Is commented because it generates a warning for being unused

# branch = "embassy-hal-internal-v0.3.0+ariel-os"
embassy-hal-internal = { git = "https://github.com/ariel-os/embassy", rev = "0feffeb3c90748112a64c6570a39e1251311accb" }
# branch = "embassy-nrf-v0.8.0+ariel-os"
embassy-nrf = { git = "https://github.com/ariel-os/embassy", rev = "3940a79a29ae578a35625cae949bea473abf21d1" }
# branch = "embassy-net-v0.7.1+ariel-os"
#embassy-net = { git = "https://github.com/ariel-os/embassy", rev = "f88320aea64cf24026dd95ce3405ac23253b1117" }
# branch = "embassy-rp-v0.8.0+ariel-os"
embassy-rp = { git = "https://github.com/ariel-os/embassy", rev = "0314802282e112a47b4ccb303c0e7f09cf33df53" }
# branch = "embassy-stm32-v0.4.0+ariel-os"
embassy-stm32 = { git = "https://github.com/ariel-os/embassy", rev = "1b75c3d6e61a99a312e2d12f039fa6e76e9c3a9c" }
# branch = "embassy-time-v0.5.0+ariel-os"
embassy-time = { git = "https://github.com/ariel-os/embassy", rev = "32919cd38e4a5ad5fc21dfb339abd45a74bd1dc9" }

# ariel-os esp-hal fork, using branch = "esp-hal-v1.0.0+20251203+ariel-os"
esp-alloc = { git = "https://github.com/ariel-os/esp-hal", rev = "531c629afdd80ea464682ce7f4db8baed97967a6" }
esp-bootloader-esp-idf = { git = "https://github.com/ariel-os/esp-hal", rev = "531c629afdd80ea464682ce7f4db8baed97967a6" }
esp-hal = { git = "https://github.com/ariel-os/esp-hal", rev = "531c629afdd80ea464682ce7f4db8baed97967a6" }
esp-metadata-generated = { git = "https://github.com/ariel-os/esp-hal", rev = "531c629afdd80ea464682ce7f4db8baed97967a6" }
#esp-println = { git = "https://github.com/ariel-os/esp-hal", rev = "531c629afdd80ea464682ce7f4db8baed97967a6" }
esp-radio = { git = "https://github.com/ariel-os/esp-hal", rev = "531c629afdd80ea464682ce7f4db8baed97967a6" }
esp-radio-rtos-driver = { git = "https://github.com/ariel-os/esp-hal", rev = "531c629afdd80ea464682ce7f4db8baed97967a6" }
esp-rom-sys = { git = "https://github.com/ariel-os/esp-hal", rev = "531c629afdd80ea464682ce7f4db8baed97967a6" }
esp-sync = { git = "https://github.com/ariel-os/esp-hal", rev = "531c629afdd80ea464682ce7f4db8baed97967a6" }
xtensa-lx-rt = { git = "https://github.com/ariel-os/esp-hal", rev = "531c629afdd80ea464682ce7f4db8baed97967a6" }
```

## .cargo/config.toml
This is where we setup the rust compiler. Most of the content for this file is copied from the `"rust-analyzer.server.extraEnv"` block. First we take the `CARGO_BUILD_TARGET` and `CARGO_TARGET_DIR` and copy it to the `[build]` block:
```
[build]
target = "xtensa-esp32s3-none-elf"
target-dir = "./build/bin/espressif-esp32-s3-devkitc-1/cargo"
```
A `[target.xtensa-esp32s3-none-elf]` (or whatever your target is called) block should be created with two lines: 
The content of `"CARGO_TARGET_XTENSA_ESP32S3_NONE_ELF_RUNNER"` should be set as `runner = ...`. The content of `RUSTFLAGS` should be set as `rustflags = ...`. 

Finally, any environment variables you might want to include in the build should be put in the `[env]` block. This may include things like `CONFIG_EXECUTOR_STACKSIZE` or `CONFIG_ISR_STACKSIZE`. 

Other things to add are optimization levels and build features. For instance, for the ESP32 the core and alloc crates are recompiled, which is set by:
```
[unstable]
build-std = ["core", "alloc"]
```
### Example .cargo/config.toml file
```
[build]
target = "xtensa-esp32s3-none-elf"
target-dir = "./build/bin/espressif-esp32-s3-devkitc-1/cargo"

[profile.dev]
opt-level = 3

[unstable]
build-std = ["core", "alloc"]

[target.xtensa-esp32s3-none-elf]
runner = "espflash flash --monitor"
rustflags = [
    "--cfg", "context=\"espressif-esp32-s3-devkitc-1\"",
    "--cfg", "context=\"esp32-s3-wroom-1\"",
    "--cfg", "context=\"esp32s3\"",
    "--cfg", "context=\"esp\"",
    "--cfg", "context=\"ariel-os\"",
    "--cfg", "context=\"default\"",
    "-Clink-arg=-Tlinkall.x",
    "-Cembed-bitcode=yes",
    "-Clto=fat",
    "-Ccodegen-units=1",
    "--cfg", "context=\"xtensa\"",
    "--cfg", "nightly",
    "-Clink-arg=-Tisr_stack_xtensa.x",
]

[env]
# Set any env variables here
CONFIG_EXECUTOR_STACKSIZE="8192"
CONFIG_ISR_STACKSIZE="32768"
```

## rust-toolchain.toml
This should specify the toolchain to be used for the compilation. For instance, a native build might select the nightly toolchain and an ESP build should specify the esp toolchain.

### Example rust-toolchain.toml file
```
[toolchain]
channel = "esp"
```