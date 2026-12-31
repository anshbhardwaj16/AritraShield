<div align="center">

<img src="docs/assets/banner.jpg" alt="AritraShield Banner — No-Root Android Firewall, Dual-Lane Speed Booster & DNS AdBlocker" width="100%" />

<br />

# 🛡️ AritraShield

**Next-generation no-root Android Firewall, Dual-Lane Speed Booster & Hybrid DNS AdBlocker.**

*Built with Kotlin 2.0, Jetpack Compose, Material 3 Expressive, Room, Shizuku, and a native Go `gVisor` + `tun2socks` bonding engine.*

<p>
  <a href="https://github.com/anshbhardwaj16/AritraShield/actions/workflows/release.yml"><img src="https://github.com/anshbhardwaj16/AritraShield/actions/workflows/release.yml/badge.svg" alt="Build & Release APK" /></a>
  <a href="https://github.com/anshbhardwaj16/AritraShield/releases/latest"><img src="https://img.shields.io/github/v/release/anshbhardwaj16/AritraShield?color=0ea5e9&label=Release&style=flat-square" alt="Latest Release" /></a>
  <a href="https://github.com/anshbhardwaj16/AritraShield/releases"><img src="https://img.shields.io/github/downloads/anshbhardwaj16/AritraShield/total?color=10b981&label=Downloads&style=flat-square" alt="Total Downloads" /></a>
  <img src="https://img.shields.io/badge/Android-8.0%E2%80%9315%20(API%2026--35)-10b981?style=flat-square&logo=android&logoColor=white" alt="Android 8.0-15" />
  <img src="https://img.shields.io/badge/UI-Material%203%20Expressive-6366f1?style=flat-square" alt="Material 3 Expressive" />
  <img src="https://img.shields.io/badge/Engine-Go%20%2B%20gVisor-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go gVisor" />
  <a href="https://github.com/Dipti926/AritraShield"><img src="https://img.shields.io/badge/Upstream-Dipti926-38bdf8?style=flat-square&logo=github&logoColor=white" alt="Upstream Dipti926" /></a>
</p>

**[⬇️ Download v4.1.0-sec Release APK (Recommended)](https://github.com/anshbhardwaj16/AritraShield/releases/download/v4.1.0-sec/AritraShield-v4.1.0-sec-release.apk)** · **[🐞 Debug APK](https://github.com/anshbhardwaj16/AritraShield/releases/download/v4.1.0-sec/AritraShield-v4.1.0-sec-debug.apk)** · **[📦 Latest Release](https://github.com/anshbhardwaj16/AritraShield/releases/tag/v4.1.0-sec)** · **[📋 Changelog](CHANGELOG.md)**

> **Security-Hardened Fork:** This fork (`anshbhardwaj16/AritraShield`) patches Shizuku shell command injection, upgrades the speed test probe to TLS (port 443), enforces HTTPS-only blocklist downloads/redirects, and disables Android cloud backups/device transfers for firewall rules and DNS logs.

</div>

---

## 📱 Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <img src="docs/assets/screenshot-booster.jpg" alt="AritraShield Speed Booster UI" width="260" /><br />
        <sub><b>Speed Booster Tab</b> — Live Wi-Fi + Cellular Dual-Lane UI</sub>
      </td>
      <td align="center" width="50%">
        <img src="docs/assets/screenshot-speedtest.jpg" alt="Fast.com 410 Mbps Download Benchmark" width="260" /><br />
        <sub><b>Real Benchmark</b> — 410 Mbps down / 120 Mbps up (IPv6 redacted)</sub>
      </td>
    </tr>
  </table>
</div>

---

## ✨ Key Features

AritraShield brings three flagship networking & privacy tools together on Android **without requiring root access**:

### ⚡ Dual-Lane Speed Booster *(Instant Speed + RTT Allocation)*
- Simultaneously binds **Wi-Fi + Cellular** via a native Go `gVisor` + `tun2socks` engine (`golib/` → `netmerge.aar`) using `android_setsocknetwork()`.
- **Aggressive `Smart Balance` mode:** live TCP handshake RTT probing (`6 s` up / `2 s` down) + fast EWMA weight adaptation (`τ = 0.8 s` up / `8.0 s` down) sends **~85–89%** of traffic down the fastest link automatically.
- **3 Routing Modes:** **Smart Balance** (RTT + speed weighted), **Speed Boost** (parallel stream striping), and **Failover** (instant backup on link drop).
- Live interface cards show Mbps throughput, **measured ping (`ms`)**, local IP, signal strength, and active streams.

### 🛡️ 3-State Per-App Shizuku Firewall *(NetCordon-Inspired)*
- Independent **Wi-Fi** and **Mobile Data** controls for every installed app (with async icons via **Coil**).
- **3 states per app:** **Allow**, **Soft Allow** (foreground only — blocks background leaks), and **Block**.
- Searchable list, filter chips (*All*, *User*, *System*, *Blocked*, *Allowed*), bulk actions (*Block All Background*, *Reset Rules*, *Export/Import JSON*), backed by **Room** & `StateFlow`.
- Runs asynchronously off the main thread via **Shizuku** (`cmd netpolicy` / `cmd connectivity` / `iptables` fallback).

### 🚫 Hybrid System-Wide AdBlocker *(VPN + Shizuku)*
- **Native In-Tunnel Go DNS Filter (`golib/internal/dnsblock/`):** Lock-free, race-tested UDP:53 ad/tracker blocking returning instant `0.0.0.0` / `::` replies with zero slowdown and zero interference with TCP:853 (DoT), HTTPS, or QUIC.
- **Shizuku System Private DNS:** One-tap card applies encrypted DoT adblocking (default `dns.adguard-dns.com`, customizable e.g. NextDNS) globally across Android.
- Preloaded blocklists (**StevenBlack Unified**, **AdGuard DNS**, **EasyList Mobile**), custom entries, one-tap **Sync Lists**, and live color-coded DNS query log viewer with instant Whitelist/Blacklist toggles.

### 🎨 Material 3 Expressive & Signed Updates
- **Dynamic Color**, tonal surfaces, `24dp`–`28dp` rounded cards, spring pill toggles, edge-to-edge layout, and **AMOLED Black** mode.
- **Persistent Signing Keystore:** Both debug and release APKs from `v2.1.1+` share the exact same certificate (`SHA-256: ad936ff6dcd80928cf5b38dff7dcde61d8247de27f199d266877bd5fc62d8f1d`), so new releases always install directly over your current app.

---

## 🏗️ Download & Install

| Build | File | Notes |
| :--- | :--- | :--- |
| **Release** *(Recommended)* | [`AritraShield-v4.1.0-sec-release.apk`](https://github.com/anshbhardwaj16/AritraShield/releases/download/v4.1.0-sec/AritraShield-v4.1.0-sec-release.apk) | Security-hardened `v4.1.0` production build (~22.4 MB) |
| **Debug** | [`AritraShield-v4.1.0-sec-debug.apk`](https://github.com/anshbhardwaj16/AritraShield/releases/download/v4.1.0-sec/AritraShield-v4.1.0-sec-debug.apk) | Security-hardened debuggable build (~29.8 MB) |

> **Install Note:** Signed with this fork's build keystore (not upstream's release keystore). Uninstall any existing official AritraShield build before installing this APK.

> **Tip on Speed Tests:** Multi-connection benchmarks (**Fast.com**, **Ookla Speedtest Multi**) accurately measure bonded dual-lane throughput. Google Search's embedded single-stream speed test widget (`M-Lab`) can error when traffic splits across two different public IPs/families — switch to **Failover** mode if testing specifically with Google's widget.

---

## 🧩 Architecture

```text
AritraShield/
├── app/
│   ├── libs/netmerge.aar                  # Compiled Go gVisor + tun2socks + dnsblock engine
│   └── src/main/java/com/aritrashield/app/
│       ├── data/                          # Room DB (v2), DataStore prefs, models, Repository
│       ├── engine/                        # AritraShieldVpnService, DualLaneNetworkManager, DnsFilterEngine
│       ├── firewall/                      # ShizukuFirewallManager (3-state + Private DNS), Coil icons
│       └── ui/                            # M3 Expressive 4-tab UI (Home, Firewall, Booster, AdBlock)
├── golib/
│   ├── internal/dnsblock/                 # Lock-free atomic UDP:53 adblock filter + tests
│   ├── internal/engine/                   # RTT-aware aggressiveSpeed scheduler & balancer
│   ├── internal/tun/                      # gVisor TUN stack integration
│   └── netmerge/                          # gomobile JNI bridge
├── docs/                                  # GitHub Pages landing page & visual assets
└── scripts/build-go.sh                    # Builds netmerge.aar via gomobile bind
```

---

## 🛠️ Building from Source

### Prerequisites
- **JDK 17+**, **Android SDK 35** (`minSdk = 26`, `targetSdk = 35`)
- **Android NDK `29.0.14206865`** + **Go `1.27+`**
- **Gradle 8.10.2** (via `./gradlew`)

```bash
git clone https://github.com/anshbhardwaj16/AritraShield.git
cd AritraShield

# 1. Build the native Go bonding + DNS filter AAR
export ANDROID_NDK_HOME="$ANDROID_HOME/ndk/29.0.14206865"
./scripts/build-go.sh

# 2. Build Debug & Release APKs
./gradlew assembleDebug assembleRelease
```

---

## 🗺️ Roadmap

- [x] **`v1.0.0`** — Gradle setup, GitHub Actions CI/CD, M3 Expressive 4-tab UI, Room DB, DataStore & Shizuku firewall.
- [x] **`v2.0.0`–`v2.1.1`** — Unified `VpnService` + persistent signing keystore for both debug & release builds.
- [x] **`v2.2.0`** — 3-state NetCordon-style Shizuku firewall (**Allow** / **Soft Allow** / **Block**).
- [x] **`v2.3.0`** — MIT [`net-merge`](https://github.com/net-merge/android) Go bonding engine (`gVisor` + `tun2socks` + `android_setsocknetwork()`).
- [x] **`v2.4.0`** — Instant speed + RTT-aware traffic allocation, live latency readout, native Go UDP:53 DNS AdBlocker & Shizuku System Private DNS.
- [x] **`v2.5.0`** — AdBlock Performance (24h blocked count, block rate %, session timer), Status Bar speed indicator, live notification settings, real-time Network Binding Gain card, and idle-aware battery optimizations.
- [x] **`v2.6.0`** — Core stability overhaul: fixed DNS reader timeout bug, TTL-respecting DNS cache + 1.5s dual-network failover, MTU `1400`, explicit `VpnService.protect(fd)` + `android_setsocknetwork()`, 60s UDP/QUIC + Block QUIC toggle, failure-strike & RTT>250ms penalties, Per-App VPN Bypass, Diagnostics Log, and live `KB/s`/`MB/s` readouts.
- [x] **`v2.7.0`** — Immediate Start VPN crash fix (`LocalAddr()` Go nil-deref panic, Android 14+ `specialUse` FGS, off-main-thread `Dispatchers.IO` service), fixed Per-App VPN Bypass, passive-first TCP RTT monitoring + screen-off power-save mode, and in-app `AppCrashLogger` stack trace viewer with Copy/Clear.
- [x] **`v4.1.0-sec`** *(This Fork)* — Fixed Shizuku shell command injection with strict input allowlisting, upgraded speed test to TLS (port `443`), enforced HTTPS-only blocklist downloads/redirects, and disabled automatic Android cloud backups and device transfers.

---

## 👤 Project Owner & Contact

<div align="center">

<a href="https://github.com/Dipti926">
  <img src="https://avatars.githubusercontent.com/u/251107619?v=4" width="84" style="border-radius: 50%;" alt="Dipti926" />
</a>

### **[Dipti926](https://github.com/Dipti926)**
*Creator & Maintainer of AritraShield*

[![GitHub Profile](https://img.shields.io/badge/GitHub-Dipti926-181717?style=for-the-badge&logo=github)](https://github.com/Dipti926)
[![Open an Issue](https://img.shields.io/badge/Contact-Open%20an%20Issue-0ea5e9?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/Dipti926/AritraShield/issues/new)

</div>

---

## 🤝 Acknowledgements

- [net-merge/android](https://github.com/net-merge/android) (MIT) — Go `gVisor` + `tun2socks` dual-lane bonding foundation (see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).
- [Shizuku](https://github.com/RikkaApps/Shizuku) by RikkaApps — non-root privileged API access.
- Inspired by [NetCordon](https://github.com/sachinmandawi/NetCordon) for the 3-state per-app firewall UX and the public [duolaneapp.com](https://duolaneapp.com/) feature concept (Duolane itself is closed-source).

<div align="center">
  <br />
  <sub>⭐ If AritraShield helps you get faster, cleaner internet on Android, consider giving it a star!</sub>
</div>
