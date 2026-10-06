Below is a unsorted, more or less up to date list of tentative subjects for writing a thesis (Masters/Bachelor) or a software project around Ariel-OS and embedded Rust. For more details on available topics, contact emmanuel.baccelli@fu-berlin.de and/or another Ariel OS maintainer.

- Time synchronization: Lingua Franca reactor (no_std, no alloc version for [this](https://github.com/lf-lang/reactor-rs) or [that](https://github.com/erlingrj/reactor-uc ))
- Link layer: integrate and test LoRa support, e.g. with [lora-rs](https://github.com/lora-rs/lora-rs) crates
- Link layer: integrate and test 802.15.4 support
- Network layer: integrate [MeshCore](https://github.com/meshcore-dev/meshcore) support for simple mesh networking on top of LoRa
- Network layer: add [Meshtastic](https://meshtastic.org/) support for mesh networking on top of LoRa, e.g. similar to what was attempted [here](https://pointinthecloud.com/2024-07-24-000000.html)
- Security: [DTLS](https://datatracker.ietf.org/doc/html/rfc8094) no_std, no alloc implementation 
- CI: add/extend Hardware-in-the-Loop support
- Build system: explore integrating SAT solver into dependency resolution in [laze](https://github.com/kaspar030/laze)
- Build system: automate generation of a software bill of materials ([SBOM](https://scribesecurity.com/sbom/standard-formats/#swid-tag)) for any laze -C examples/foo invocation. Starting point: things like [cargo tree](https://doc.rust-lang.org/cargo/commands/cargo-tree.html) and [sbom-rs](https://github.com/psastras/sbom-rs). Also see on-going work at [arielosbom](https://github.com/Nerving/ArielOSBOM)
- Cryptography: [rustcrypto](https://github.com/rustcrypto) integration and benchmarks
- Hardware support: embedded-hal-async support for the [atsamd crate](https://github.com/atsamd-rs/atsamd/pull/635) to add MicroChip hardware support, focus first on SAME54, SAMD51, SAML21. 
- Edge AI / TinyML: extend support of [Ariel-ML](https://github.com/ariel-os/Ariel-ML) to more models, more hardware. Swap IREE engine with more Rust-oriented equivalents eg [microflow-rs](https://github.com/matteocarnelos/microflow-rs)
- Application layer connectivity: add [Matter](https://github.com/project-chip/connectedhomeip) support, for example based on [rs-matter](https://github.com/project-chip/rs-matter), for which an incomplete port to RIOT was started [here](https://github.com/RIOT-OS/rust-riot-wrappers/pull/92/files)
- Power Management, low-power support. Design and implement a practical, portable power management solution. Something like [RIOT's pm_layered](https://doc.riot-os.org/group__sys__pm__layered.html) but awesome.
- Application layer: integrate/extend WASM support. Also see on-going work at [treVM](https://github.com/ariel-os/trevm)
- Application layer: some kind of webserver "hosted" on Ariel OS devices (Bachelor)
- Post-quantum crypto: integrate and evaluate hash-based signatures (for instance [LMS](https://github.com/Fraunhofer-AISEC/hbs-lms-rust))
- Network: add [BTHome](https://lwn.net/Articles/925125/) support eg on top of an integration of [trouBLE](https://github.com/embassy-rs/trouble), with security layer (e.g. using IETF stack COSE, EDHOC) above/independent of Bluetooth security
- Network protocol: async mqtt client (add async to [minimq](https://github.com/quartiq/minimq)?)
- Network: setup and demo [HomeAssistant](https://www.home-assistant.io/) integration for applicable boards and sensors supported by Ariel OS, e.g. via MQTT or via [BTHome](https://www.home-assistant.io/integrations/bthome/)
- Hardware support: add MPU support on several microcontroller architectures (e.g. Cortex-M and RISC-V). Goals: stack smashing protection, and/or sandboxing some processes
- Browser: integrate the use of [WebUSB](https://github.com/surban/webusb-web) or equivalents to facilitate interaction with Ariel OS devices in dev workflows.

*Hint: did you also take a look at the [good first issues](https://github.com/future-proof-iot/RIOT-rs/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) in the repo?*