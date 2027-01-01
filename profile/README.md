# `toyoshim-i // the wired` — Experimental AI & Systems Lab

> 🌐 **Web Portal (THE WIRED INDEX)**: **[https://toyoshim-i.github.io/](https://toyoshim-i.github.io/)**  
> Experimental AI, WebGPU inference runtimes, retro architecture operating systems, and autonomous agent playground.

---

## ⚡ `SEC_01` // Interactive Browser Demos

Zero-install live demos running directly in the browser. Browse the interactive index at **[toyoshim-i.github.io](https://toyoshim-i.github.io/)**.

| ID | Project | Live Demo | Runtime / Stack | Overview |
| :--- | :--- | :--- | :--- | :--- |
| **`SYS-01`** | **[PiPAPo](https://github.com/toyoshim-i/PiPAPo)**<br><sub>`pipapo // the wired`</sub> | **[▶ Launch CRT Demo](https://toyoshim-i.github.io/PiPAPo/)** | `v86` · `xterm.js` · `POSIX` · `Retro CPU` | Portable UNIX-like micro OS for bare-metal microcontrollers & retro CPUs. Boots into a dual-CRT emulator with the `push` shell, ~50 from-scratch POSIX utilities, and `Rogue 5.4.4`. |
| **`SYS-02`** | **[🪴 hachiue](https://github.com/toyoshim-i/hachiue)**<br><sub>`WebGPU LLM Runtime`</sub> | **[▶ Launch WebGPU](https://toyoshim-i.github.io/hachiue/)** | `WebGPU` · `GGUF Direct` · `OPFS` | Zero-dependency, mobile-optimized WebGPU LLM & translation runtime supporting PrismML Bonsai 1/2 (1-bit/ternary) and PFN PLaMo 3 Translate straight from `.gguf`. |
| **`SYS-03`** | **[🛠️ diorama](https://github.com/toyoshim-i/diorama)**<br><sub>`Weight-Space Patcher`</sub> | **[▶ Launch Playground](https://toyoshim-i.github.io/diorama/)** | `WebGPU` · `.safetensors` · `hachiue` | Weight-space modding playground for PLaMo 3 Translate. Hot-swaps ~792 KiB `.safetensors` sparse row patches directly in GPU storage buffers in ~5 ms. |
| **`SYS-04`** | **[neo](https://github.com/toyoshim-i/neo)**<br><sub>`WETWARE // NEURAL OVERCLOCK`</sub> | **[▶ Launch Trainer](https://toyoshim-i.github.io/neo/)** | `WebGPU LLM` · `Gemma` · `Cognitive` | Cognitive-science speed-reading trainer with 4 specialized modes and an in-browser WebGPU LLM comprehension benchmark scoring effective throughput (`eWPM`). |
| **`SYS-05`** | **[Fabre](https://github.com/toyoshim-i/Fabre)**<br><sub>`Flow-based Agent Engine`</sub> | **[▶ Launch Canvas](https://toyoshim-i.github.io/Fabre/)** | `Vanilla JS` · `MCP` · `Node Canvas` | Serverless, zero-dependency visual workflow editor and runtime harness for building and debugging LLM agents with MCP and tool sandboxes. |
| **`SYS-06`** | **[Argonventure](https://github.com/toyoshim-i/Argonventure)**<br><sub>`ADVs by Argon`</sub> | **[▶ Vol.1 SILENT PULSE](https://toyoshim-i.github.io/Argonventure/)**<br>**[▶ Vol.2 PASTEL VOID](https://toyoshim-i.github.io/Argonventure/pastel.html)** | `Web Audio ECG` · `PWA` · `ADV` | Two-volume psychological interrogation adventure anthology featuring real-time ECG biometric monitors and Web Audio heartbeat synthesis. |
| **`SYS-07`** | **[Karakuri](https://github.com/toyoshim-i/Karakuri)**<br><sub>`Visual Instrument`</sub> | **[▶ Launch WebGPU Demo](https://toyoshim-i.github.io/Karakuri/demo/index.html)** | `WebGPU / WGSL` · `.kir DSL` · `Rust` · `MCP` | GPU-native, AI-native real-time visual performance instrument that dynamically compiles procedural `.kir` shaders to WGSL for human + AI co-performance. |
| **`SYS-08`** | **[TSC-16](https://github.com/toyoshim-i/tsc)**<br><sub>`Famicom / MSX Sound Cartridge`</sub> | **[▶ Launch Wasm Synth](https://toyoshim-i.github.io/tsc/synth/)**<br>**[▶ Cartridge Tools](https://toyoshim-i.github.io/tsc/)** | `RP2350` · `Aun DSP` · `WebUSB` · `Wasm / AudioWorklet` · `Web MIDI` | 16-voice hybrid PCM/FM sound chip on working RP2350B cartridges for the Famicom and MSX. They play songs with an on-screen music player and run game ROMs with expansion audio; browser pages send games and songs over WebUSB. The same `Aun` DSP kernel also runs in VST3/CLAP and browser WebAssembly. |

---

## 📖 `SEC_02` // Documentation & Spec Portals

| ID | Project | Documentation | Overview |
| :--- | :--- | :--- | :--- |
| **`DOC-01`** | **[kinema](https://github.com/toyoshim-i/kinema)** | **[📖 Online Manual](https://toyoshim-i.github.io/kinema/)** | Offline hardware description toolchain for designing PCBs in a strict structural subset of Verilog (`.v`) with KiCad netlist generation and equivalence verification. |
| **`DOC-02`** | **[agent-man](https://github.com/toyoshim-i/agent-man)** | **[📖 Online Manual](https://toyoshim-i.github.io/agent-man/)** | Context-engineering-free, agent-native documentation and MCP engine that turns Markdown into on-demand CLI guides (`guide <topic>`), `SKILL.md`, and `llms.txt`. |
| **`DOC-03`** | **[aun](https://github.com/toyoshim-i/aun)** | **[📖 Online Manual](https://toyoshim-i.github.io/aun/)** | Z80 systems programming language and integrated toolchain for retro game development, centered on first-class state machines, *Uchiguri* static RAM overlay, and an embedded `agent-man` MCP server. |
| **`DOC-04`** | **[kinection](https://github.com/toyoshim-i/kinection)** | **[📖 Online Manual](https://toyoshim-i.github.io/kinection/)** | Headless, agent-native PCB placement and routing engine in Rust paired with `kinema`: direct IR sync, decoupling-aware placement, steerable multi-layer PathFinder routing, pours, SVG/PNG rendering, deterministic `.kicad_pcb` export, and headless `kicad-cli` DRC over CLI and MCP. |

---

## 🧰 `SEC_03` // Experimental Repositories & Tooling

- **[Rhas](https://github.com/toyoshim-i/Rhas)** — Cross-assembler port of the X68000 M68000 macro assembler `HAS060X.X` written in Rust.
- **[Rhlk](https://github.com/toyoshim-i/Rhlk)** — Host-native Rust port of the X68000 high-speed object linker `HLK / HLKX`.
- **[execon](https://github.com/toyoshim-i/execon)** — Native macOS GUI application in Swift for parsing Windows `.exe` (PE) binaries and extracting embedded icons.
- **[vrealone](https://github.com/toyoshim-i/vrealone)** — Apache-2.0-licensed SteamVR (OpenVR direct-display HMD) driver for XREAL One glasses.
- **[agent-man-mg](https://github.com/toyoshim-i/agent-man-mg)** — Motion graphics and VJ craft knowledge packaged as a CLI and MCP server for AI agents.
- **[mdxnt](https://github.com/toyoshim-i/mdxnt)** — *MDX NT is Not Type N* — Clean-room MIT-licensed MDX-compatible YM2203 (OPN: FM 3ch + SSG 3ch) MML compiler (Rust/Python), portable C99/Z80 sound driver, LSP, and VS Code WebAudio+Wasm player.
- **[sim559](https://github.com/toyoshim-i/sim559)** — Cycle-accurate WCH CH559 (E8051 1T) microcontroller simulator in Rust with IEEE 1364 VCD waveform tracing, JSON external stimulus playback, and an embedded `agent-man` MCP server.
- **[fmpack](https://github.com/toyoshim-i/fmpack)** — High-fidelity `no_std` FM, SSG, and ADPCM sound chip emulation library in Rust (`YM2151` OPM, `YM2203` OPN, `YM2149` SSG, `MSM6258V` ADPCM) with board-level analog filters/mixer, clock & resampling utilities, and an S98/VGM player example.
- **[fuseman68k](https://github.com/toyoshim-i/fuseman68k)** — Pure-Rust FUSE filesystem for mounting Sharp X68000 Human68k SCSI/SASI disk images (`.hda`/`.hdf`, 256/512/1024-byte sectors, `X68SCSI1`/`X68K` partitions, FAT12/FAT16, 18.3 filenames, Shift-JIS ↔ UTF-8) read/write on Linux.
- **[vrc-unity-mcp](https://github.com/toyoshim-i/vrc-unity-mcp)** — Unity `2022.3.22f1` & VRChat Worlds SDK / UdonSharp MCP bridge and agent-native CLI built on `agent-man`: a zero-dependency Editor-only UPM package that survives Domain Reloads, with scene/Udon inspection, multimodal screenshots, and in-process Roslyn C# execution.
- **[bsdrv](https://github.com/toyoshim-i/bsdrv)** — Sharp X68000 / Human68k Ethernet driver (`bsdrv.x`) for BlueSCSI v2 (DaynaPORT SCSI/Link emulation) and RFC 2131 DHCP client (`dhcpc.x`), written from scratch in `Aun` for Keisoku Giken's TCPPACKA (`inetd.x`, SxSI & SPC compatible).
