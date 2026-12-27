<div align="center">
  <a href="https://github.com/droidtomac/droidtomac-mic">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/droidtomac/droidtomac-mic/main/assets/logo-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/droidtomac/droidtomac-mic/main/assets/logo-light.svg" />
      <img alt="DroidToMac Mic" src="https://raw.githubusercontent.com/droidtomac/droidtomac-mic/main/assets/logo-light.svg" width="380" />
    </picture>
  </a>

  <p><strong>Low-latency wireless Android-to-macOS external microphone, powered by Rust.</strong></p>

  <p>
    <a href="https://github.com/droidtomac/droidtomac-mic"><img src="https://img.shields.io/badge/Repository-droidtomac--mic-111827?style=flat-square&logo=github" alt="Repository" /></a>
    <a href="https://github.com/droidtomac/droidtomac-mic/releases"><img src="https://img.shields.io/github/v/release/droidtomac/droidtomac-mic?style=flat-square&color=3B82F6" alt="Release" /></a>
    <a href="https://github.com/droidtomac/droidtomac-mic/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-22C55E?style=flat-square" alt="License: MIT" /></a>
  </p>
</div>

---

### Projects

| Repository | Description | Platforms |
| --- | --- | --- |
| [**droidtomac-mic**](https://github.com/droidtomac/droidtomac-mic) | Wireless Android-to-macOS external microphone with Rust audio core, 4-digit PIN trusted pairing, mDNS discovery, and real-time disconnect recovery. | macOS 13+ (Intel & Apple Silicon Universal) · Android (arm64-v8a, 16 KB page aligned) |

### Key Highlights
- **Rust Audio Core:** Low-latency UDP transport, lock-free jitter/drift buffer, and strict session/IP security gate.
- **Zero-Config Discovery & Trust:** Automatic mDNS discovery with one-time 4-digit PIN pairing and trusted reconnect.
- **Native Everywhere:** Lightweight Swift macOS menu bar app (Intel `x86_64` + Apple Silicon `arm64`) and Kotlin Android Foreground Service app with English & Korean UI.
- **Local-First & Private:** Streams strictly over your local network — no cloud servers, no telemetry, no accounts.
