# Raven OS

**Agent-first, private, self-hosted, Google-free Android for the Huawei P40.** The phone is operated by a local agent that talks to Hermes on a home server over a private tailnet. Nothing leaves your own machines.

## Repo map

| Repo | Role | Language |
|---|---|---|
| [agent-contracts](https://github.com/ravenos-dev/agent-contracts) | AIDL, tool catalogue, permissions, wire format (Maven library) | AIDL, JSON, Kotlin |
| [agent-accel](https://github.com/ravenos-dev/agent-accel) | Accelerator probing and racing (CPU, NNAPI, HiAI, Vulkan) | Kotlin, C++ |
| [agent-bridge](https://github.com/ravenos-dev/agent-bridge) | The only door to phone capabilities: tiers, consent, audit, stop switch | Kotlin |
| [agent-gateway](https://github.com/ravenos-dev/agent-gateway) | Phone connection on the server, exposed to Hermes as MCP | Python, Docker |
| [agent-launcher](https://github.com/ravenos-dev/agent-launcher) | Home screen: mascot, needs-you card, ask bar | Kotlin |
| [agent-voice](https://github.com/ravenos-dev/agent-voice) | Assistant role, push-to-talk, wake word, STT/TTS | Kotlin, sherpa-onnx |
| [agent-llm](https://github.com/ravenos-dev/agent-llm) | Local model service (llama.cpp), tool routing, benchmark app | Kotlin, C++ |
| [homelab-panel](https://github.com/ravenos-dev/homelab-panel) | Server health, services, tailnet, backup state | Kotlin |
| [phone-backup](https://github.com/ravenos-dev/phone-backup) | Nightly photo, WhatsApp, SMS backup with checksums | Kotlin |
| [os-updater](https://github.com/ravenos-dev/os-updater) | Silent app updates, verified system image fetch | Kotlin |
| [degoogler](https://github.com/ravenos-dev/degoogler) | App patcher, microG runtime and install hook | Kotlin |
| [material-mascot](https://github.com/ravenos-dev/material-mascot) | Mascot library | Kotlin, Rust |
| [device-template](https://github.com/ravenos-dev/device-template) | Template for per-phone device repos | XML, YAML, shell |
| [device-huawei-ana](https://github.com/ravenos-dev/device-huawei-ana) | Huawei P40 (ANA) device repo | XML, YAML, shell |
| [device-huawei-mao](https://github.com/ravenos-dev/device-huawei-mao) | Huawei MAO device repo | XML, YAML, shell |
| [os-assembler](https://github.com/ravenos-dev/os-assembler) | Base image + manifest + device repo → signed flashable image | Python, Docker |
| [os-manifest](https://github.com/ravenos-dev/os-manifest) | Release pins; a tag starts the assembler. Also hosts the roadmap issues | YAML |
| [os-ci](https://github.com/ravenos-dev/os-ci) | Builder images, shared workflows, Gradle convention plugin | Docker, YAML |

Shared logic lives in library repos, linked as git submodules under `libs/`.

## Roadmap

Tracked as milestones and issues in [os-manifest](https://github.com/ravenos-dev/os-manifest/milestones).

| Phase | Deliverable |
|---|---|
| A Foundations | Builder image, runners, Maven registry, agent-contracts 0.1, keys |
| B Apps on stock EMUI | bridge, gateway, launcher, panel, backup (tiers T0, T1) |
| C Voice and model | Benchmark, agent-llm, agent-voice, wake word, TTS engine |
| C2 NPU milestone | agent-accel; reach, convert, measure, adopt or drop (N0 to N3) |
| D Assembler and updater | os-assembler, os-manifest, os-updater, device-template, emulator rehearsal (T3) |
| E nova 11i flash (optional) | Only if unlock is vetted; return-to-stock runbook (T4) |
| F P40 | Gates G1 to G4, boot matrix, assembled image, NPU step N4 |
| G Own keys | Full build on rented builder with our own key set |
