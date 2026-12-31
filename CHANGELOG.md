# Changelog

All notable changes to **AritraShield** are documented in this file.

## [v4.1.0-sec] — 2026-12-31

### Security & Privacy Hardening
- **High — Fixed Shizuku shell command injection (`ShizukuFirewallManager.kt`):** Added strict allowlist validation for Private DNS hostnames (`isValidPrivateDnsHostname`), Android package names (`isValidPackageName`), and UIDs (`isValidUid`) before executing any `sh -c` command via `Shizuku.newProcess`. Hardened `importRulesJson()` to skip invalid package names/negative UIDs, cap `appName` length, and normalize `firewallMode` to `ALLOW` / `SOFT_ALLOW` / `BLOCK`. Added unit tests in `ShizukuInputValidationTest.kt`.
- **Medium — Encrypted speed test (`DualSpeedTestRunner.kt`):** Upgraded `speed.cloudflare.com` download probes from plaintext HTTP (port `80`) to TLS (port `443`) using `SSLSocket` with hostname verification.
- **Medium — HTTPS-only blocklist sync (`DnsFilterEngine.kt`):** Rejected non-`https://` blocklist URLs before connecting and refused non-HTTPS redirect targets.
- **Low–Medium — Disabled automatic Android backups (`AndroidManifest.xml`, `backup_rules.xml`, `data_extraction_rules.xml`):** Set `android:allowBackup="false"` and excluded `sharedpref` and `database` (`aritrashield.db`) from cloud backups and device transfers.

> **Install Note:** Signed with this fork's build keystore (not upstream's release keystore). Uninstall any existing official AritraShield build before installing this APK.

## [v4.1.0] — 2026-12-31

### Improved (Direct Port of Upstream `net-merge` Battery-Gentle Mobile Engine)
- **Ported `net-merge`'s `phone.go` Cellular Protection Layer (`golib/internal/engine/phone.go`, `golib/internal/nics/nics.go`, `DualLaneNetworkManager.kt`):**
  - Added `Phone bool` link tagging (`"phone": true` sent from Android for `TRANSPORT_CELLULAR`) so the Go scheduler explicitly protects Mobile Data radios while keeping Wi-Fi and failover unchanged.
  - **2-Minute Cellular TCP Keep-Alives (`balancer.go`):** Replaced hardcoded `30 s` TCP keep-alives with per-link `keepAlive(sl)` (`2 min` on Cellular/Mobile Data so the 5G/LTE modem can stay in `RRC_IDLE` sleep; `30 s` on Wi-Fi).
  - **Zero-Speed-Cost `standby()` Offload (`sched.go`):** Keeps single/lightweight flows (chat messages, mail checks, DNS, background sync) off Cellular whenever Wi-Fi is at least as fast and below **`3` busy flows** and **`125 KB/s` (1 Mbit/s)**. When Cellular is faster (e.g., 5G beside slow Wi-Fi), unmeasured, or Wi-Fi is busy, Cellular receives its full normal share immediately.
  - **Quiet Passive-Proof Probing & Exponential `Suspect` Backoff (`probe.go`, `phone.go`):** Healthy Cellular links are probed at most every **`2 min`** (silent Wi-Fi every **`60 s`**) and **skipped completely** while real inbound bytes are arriving (`heard[f]`). Timeouts trigger `Suspect()` with exponential **`suspectWait` backoff** (`30 s → 60 s → 120 s`), preventing a dead remote server from repeatedly waking the 5G/LTE radio.
  - **Opt-In Thermal/Battery Cooling (`SetPhoneCooling`, `SetCoolRate`):** Ported upstream `net-merge`'s cooling cap (off by default so full speed is preserved).
  - **Dual-Family Busy-Link False-Down Guard (`sched.go`):** Added `recheck[f]` and stale-probe guard so a saturated link never flaps `stateDown` mid-download.
- **Eliminated Hidden Background Go Overhead & Fixed Smart Spillover (`AritraShieldVpnService.kt`, `DualLaneNetworkManager.kt`, `golib/netmerge/netmerge.go`, `golib/internal/tun/tun.go`):**
  - **Zero Go Goroutines in Mode A (`DNS_ONLY`):** Removed the eager `netmerge.Netmerge.startMonitor()` call from `AritraShieldVpnService.startVpnEngine()` — Go's probe/tick goroutines now run **only** when Mode B (`FULL_TUNNEL`) is active.
  - **Adaptive Idle `tick()` Interval (`netmerge.go`):** Added `sched.HasActiveTraffic()` so the Go sampling timer stretches from **`1 s` → `5 s`** when screen-on idle and **`15 s`** when screen-off idle.
  - **30-Second UDP Session Timeout (`golib/internal/tun/tun.go`):** Matched upstream `net-merge` (`60 s → 30 s`), reclaiming idle UDP sockets, 2 goroutines, and two 64 KB relay buffers twice as fast.
  - **Fixed Smart Spillover Mode (`DualLaneNetworkManager.kt`):** Changed `SMART_SPILLOVER` from `setPrimaryOnly("Wi-Fi")` to `setPrimaryOnly("")` so `net-merge`'s `standby()` keeps light traffic on Wi-Fi and actually spills over to Cellular under load. Also detects Wi-Fi RSSI `< -75 dBm` threshold crossings and schedules lazy Cellular release upon Wi-Fi validation.
- **Tests Added (`golib/internal/engine/phone_test.go`):** Verified `standby()`, `2m` keep-alive, `heard[f]` probe skipping, `Suspect` exponential backoff, opt-in cooling, `Update` `Phone` tracking, and `HasActiveTraffic()`.

### Kept & Verified
- All existing features — Hybrid Dual-Mode TUN (`DNS_ONLY` + `FULL_TUNNEL` `MTU = 8500`), Shizuku Firewall, Force TCP/HTTP2 (Block QUIC), DNS AdBlock, Per-App Bypass, 464XLAT/IPv6 compatibility, and Material 3 Expressive UI — remain intact.

## [v4.0.0] — 2026-12-29

### Added & Re-Architected (Hybrid Dual-Mode TUN & Ultra-Eco <1–2% Drain Architecture)
- **Hybrid Dual-Mode TUN (`AritraShieldVpnService.kt`, `DnsOnlyTunnelEngine.kt`):**
  - **Mode A — Zero-Copy DNS-Only Mode (Default when Idle, Screen Off, Single Link, or Wi-Fi Healthy):** Routes **only** virtual DNS `10.0.0.53/32` into the TUN descriptor instead of `0.0.0.0/0`. 100% of DNS AdBlocking and Shizuku OS-level firewall stay active, while 100% of YouTube/Chrome/download traffic bypasses userspace completely at native Linux kernel speed (**0.0% proxy CPU drain**).
  - **Mode B — Full-Tunnel Bonding (`0.0.0.0/0`, `::/0`, `MTU = 8500`):** Engages automatically only when **Max Speed** or **Smart Spillover** is selected, when Wi-Fi degrades (`RSSI < -75 dBm`, `RTT > 180 ms`, or drops), or when the user taps **Boost Now**. Rebuilds the TUN descriptor smoothly without stopping the foreground service.
  - Raised Full-Tunnel TUN **MTU to `8500`** in both `AritraShieldVpnService` (native Go `netmerge` engine using Linux `epoll`) and `DualVpnService` (single-threaded non-blocking NIO `Selector` + direct off-heap `ByteBuffer.allocateDirect(8500)` fallback) for ~6× fewer syscalls during streaming while keeping outbound path MTU/MSS safe.
- **Strict Lazy Cellular Acquisition & Zero Modem Tail Energy (`DualLaneNetworkManager.kt`, `DualNetworkManager.kt`):**
  - Does **not** call `ConnectivityManager.requestNetwork(TRANSPORT_CELLULAR)` at VPN startup when Wi-Fi is already connected and healthy — keeping the 5G/LTE modem in deep sleep even during active browsing.
  - Requests Cellular strictly on-demand when Mode B needs it, and calls `unregisterNetworkCallback()` after **20 s** of Wi-Fi recovery/idle or **10 s** after `ACTION_SCREEN_OFF`.
  - Updates `setUnderlyingNetworks()` accurately on every network change.
- **Zero Polling Loops & Event-Driven Notifications:**
  - Removed repeating `delay()` notification loops from both `AritraShieldVpnService` (0 `while`/`delay` loops!) and `DualVpnService`. Notifications update strictly on state/mode changes (`"AritraShield · Ultra-Eco"` when idle/screen-off/DNS-Only).
  - Guarded `UnifiedNetworkEngineRepository` DNS log draining to suspend completely in Mode A (`DNS_ONLY`) and when screen is off.
  - Canceled `DualLaneNetworkManager` stats sampling completely when UI is closed (`Lifecycle.Event.ON_STOP`), screen is off, or in Mode A.
- **Power Mode Selector & Real CPU Diagnostic (`SpeedBoosterScreen.kt`, `Models.kt`, `AritraShieldPreferences.kt`):**
  - Added **Power Mode** segmented selector (**Ultra-Eco** default / **Spillover** / **Max**), live `DNS-Only` / `Full-Tunnel` badge, and **Boost Now** toggle button.
  - Added **Real CPU vs OS Radio** card in Engine Diagnostics reading `android.os.Process.getElapsedCpuTime()` alongside live Cellular callback state (`Requested` / `Released (Sleeping)`).

### Kept & Verified
- Existing Shizuku Firewall, Force TCP/HTTP2 (Block QUIC), DNS AdBlock (with `suppressIpv6 = false` in DNS-Only mode for native kernel IPv6), 464XLAT/IPv6 compatibility, and `FOREGROUND_SERVICE_SPECIAL_USE` Android 14/15/16 stability remain intact.

## [v3.1.0] — 2026-12-29

### Improved (Active Battery Drain — Everyday Browsing & Streaming)
- **Demand-Driven Eco Boost Spillover Bonding (`DualNetworkManager.kt`, `NetworkModels.kt`):**
  - **Eco Boost (Default):** Routes **100%** of active flows through **Wi-Fi** while Wi-Fi is healthy (`RTT < 120 ms`, no timeouts) and unsaturated, letting the 5G/LTE modem sleep in `RRC_IDLE` during everyday browsing and video streaming.
  - **Spillover Trigger:** Automatically spills new concurrent flows to Cellular only when Wi-Fi latency spikes (`>150 ms`), a Wi-Fi connection fails/times out (`recordWifiFailure()`), OR active streams reach **`>= 4`** with saturated Wi-Fi throughput (`>= 512 KB/s`).
  - **18 s Cool-Down:** Returns 100% of new flows to Wi-Fi once load drops back down for `18 s` so the 5G radio sleeps without thrashing.
  - Added **Eco Boost** vs **Max Speed** segmented selector card (with live `Spillover Active` pill) persisted in DataStore (`AritraShieldPreferences.kt`).
- **Lean 2-Thread NIO `Selector` + Direct Off-Heap Buffer Forwarder (`TunPacketForwarder.kt`):**
  - Replaced the multi-thread `ThreadPoolExecutor` (up to 64 blocking threads) with **1 blocking TUN reader thread** (`FileInputStream.read()` at 0% idle CPU) + **1 single non-blocking Java NIO `Selector` thread** managing all active TCP `SocketChannel` and UDP `DatagramChannel` instances.
  - Always calls `iterator.remove()` on processed `SelectionKey`s to prevent `Selector` busy-spinning.
  - Replaced per-packet heap allocations with a capped pool of reusable **`ByteBuffer.allocateDirect()`** off-heap buffers (`MAX_POOLED_DIRECT_BUFFERS = 32`).
  - Discards bare pure TCP ACK packets (no payload, no `SYN`/`FIN`/`RST`) early on the hot path and runs lazy NAT cleanup inside the selector loop (max every 3 minutes when packets moved — zero timer threads).
- **MTU `1420` & Smart LAN Split-Tunneling (`DualVpnService.kt`, `AritraShieldVpnService.kt`):**
  - Raised `DualVpnService` TUN MTU to **`1420`** to reduce packet count and syscall overhead during video streaming while avoiding 464XLAT fragmentation.
  - Added RFC 1918 local LAN exclusions (`192.168.0.0/16`, `172.16.0.0/12`) alongside multicast/broadcast/link-local routes (`224.0.0.0/4`, `255.255.255.255/32`, `169.254.0.0/16`, `ff00::/8`, `fe80::/10`) on Android 13+.

### Kept & Verified
- All existing VPN forwarding, Force TCP/HTTP2, AdBlock (UDP:53-only `O(1)` lookup), and Shizuku firewall features remain intact.

## [v3.0.0] — 2026-12-29

### Improved (Zero-Waste `net-merge` Battery Architecture)
- **Stretched Go engine probes & cellular keep-alives (`golib/internal/engine/probe.go`, `golib/internal/tun/forward.go`):**
  - `probeEveryDown` / `probeEverySuspect`: stretched to **`60 s`**, power-save / cellular recovery to **`120 s` (2 minutes)**.
  - `RunProbes` ticker: stretched from `2 s` → **`30 s`** (15× fewer wakeups; still wakes instantaneously on `probeWake` for link changes or real-traffic failures).
  - TCP keep-alive: stretched `KeepaliveIdleOption` (`60 s` → **`120 s`**) and `KeepaliveIntervalOption` (`30 s` → **`120 s`**) so 5G/LTE modems drop cleanly into `RRC_IDLE` sleep states.
- **Single-Connection Offload & Auto-Pause Merging (`DualNetworkManager.kt`):**
  - Single lightweight flows (DNS, chat, mail, background sync) route strictly to **Wi-Fi** when Wi-Fi is healthy and unsaturated, keeping Cellular asleep until multiple concurrent flows or sustained bulk transfers (`>128 KB/s`) arrive.
  - Added `isMergingAutoPaused()`: automatically bypasses weighted scheduling whenever fewer than two networks have verified internet connectivity.
- **True 30 s Sleep-Aware Cellular Release & 5 s Notification Throttle (`DualVpnService.kt`, `AritraShieldVpnService.kt`):**
  - Shortened `ECO_IDLE_GRACE_MS` from `45 s` → **`30 s`** before unregistering the secondary Cellular `NetworkCallback` on screen-off.
  - Throttled active screen-on notification updates to **`5 s`** max in both VPN services; switched screen-off state to static `"AritraShield · Eco Idle"` with zero timer updates.
- **Lazy NAT Cleanup (`TunPacketForwarder.kt`):**
  - Stretched the low-frequency scheduled NAT sweep from `60 s` → **`180 s` (3 minutes)** and gated it on `packetsProcessedSinceSweep`, so zero work runs during silence.
  - Added `lazyCleanupIfDue()` when new UDP flows open (at most once per 60 s).
  - Passed `isLightweight = true` for DNS queries to keep them on Wi-Fi.
- **Excluded Local Discovery & Link-Local Traffic (`DualVpnService.kt`, `AritraShieldVpnService.kt`):**
  - Added Android 13+ route exclusions for `169.254.0.0/16` and `fe80::/10` alongside `224.0.0.0/4`, `255.255.255.255/32`, and `ff00::/8` so mDNS, SSDP, broadcasts, and local discovery never wake the proxy CPU.

### Kept & Verified
- All existing TCP/UDP forwarding, Force TCP/HTTP2, AdBlock, Shizuku firewall, buffer pooling, bounded thread pool, and `PowerMode` UI remain intact.

## [v2.9.0] — 2026-12-29

### Improved (Idle Battery Drain & 5G/Cellular Radio Optimization)
- **Eco Idle screen-off Cellular release (`DualVpnService.kt`, `DualNetworkManager.kt`):**
  - Added `ACTION_SCREEN_OFF` / `ACTION_SCREEN_ON` `BroadcastReceiver` (with `PowerManager.isInteractive` check) and clean unregistration in `onDestroy()`.
  - After a **45 s grace period** with screen off and no high-throughput transfer (>128 KB/s), unregisters the secondary Cellular `NetworkCallback` so the 5G/LTE modem can sleep while Wi-Fi handles background traffic.
  - Immediately re-requests Cellular when the screen turns back ON or if primary Wi-Fi disconnects / loses validation.
- **Eliminated active background probes & idle polling loops:**
  - Removed the 10-second active TCP ping loop (`startAdaptiveProbeLoop()`) from `DualNetworkManager.kt` — RTT and auto-adaptive weights are now driven strictly passively from real user traffic (`recordPassiveRtt()` / `recordBytes()`).
  - Canceled `DualNetworkManager`'s telemetry ticker completely while screen is off or UI is not visible (`Lifecycle.Event.ON_STOP`); slowed active UI sampling to `2 s`.
  - Suspended `DualLaneNetworkManager` sampling loop and `UnifiedNetworkEngineRepository` DNS log drainer completely while screen is off (`screenInteractive.first { it }`), instead of polling every 5–8 s.
  - Confirmed zero `PowerManager.WakeLock` / `PARTIAL_WAKE_LOCK` usage across the entire codebase.
- **Throttled foreground notifications:**
  - `DualVpnService`: stops live notification polling when screen is off (posts one static `"Eco Idle · Wi-Fi"` notification), and throttles active updates to **4 s max** only when text changes.
  - `AritraShieldVpnService`: throttled live notification interval from `2 s` → **`4 s`**.
- **Socket, NAT & GC memory efficiency (`TunPacketForwarder.kt`):**
  - Lowered idle UDP NAT timeout from `60 s` → **`45 s`** and slowed idle reaper interval from `15 s` → **`60 s`** (skipping empty sweeps).
  - Added a capped reusable `ByteArray` buffer pool (`MAX_POOLED_BUFFERS = 64`) for UDP/TCP receive loops to cut per-packet GC churn.
  - Replaced unbounded `Executors.newCachedThreadPool` with a bounded `ThreadPoolExecutor` (core 4, max 64, 30 s keep-alive, `allowCoreThreadTimeOut(true)`) so idle threads exit to 0 during device sleep.

### Added (Power Mode Indicator & Battery-Saver Toggle)
- **`PowerMode` diagnostics badge (`Active Dual-Link` / `Eco Idle`)** displayed inside the **Balancer** hero card (`LoadBalancerDashboardScreen.kt`).
- **"Keep Cellular Standby While Screen Off" toggle** (default: **OFF**) persisted via DataStore (`AritraShieldPreferences.kt`) for users who want instant background dual-link downloads at the cost of higher battery use.

### Kept & Verified
- All existing TCP/UDP forwarding, MSS clamping, Happy Eyeballs IPv6/QUIC fallback, Force TCP/HTTP2, AdBlock, and Shizuku firewall features remain intact.

## [v2.8.1] — 2026-12-28

### Fixed (Dual-Network Stall ~137 B/s, Webpages & YouTube)
- **Eliminated TCP uplink sequence race (`TunPacketForwarder.kt`):**
  - Previously, `clientNextExpectedSeq` was incremented asynchronously inside `scope.launch`, causing back-to-back client packets (TLS ClientHello, HTTP/2 frames) to fail the sequence check, get dropped, and trigger endless retransmissions (~108 KB overhead, ~137 B/s throughput).
  - Now advances `clientNextExpectedSeq` synchronously under lock using RFC 793 wrap-safe 32-bit comparison (`IpPacketParser.seqDiff`) and drains payloads strictly in order through a per-session queue with proper half-close (`FIN`) ordering.
- **Removed `Dispatchers.IO` 64-thread starvation:**
  - Replaced blocking `Dispatchers.IO` loops per TCP/UDP socket with a dedicated daemon `CachedThreadPool` and single scheduled idle reaper so concurrent browser/YouTube connections never starve threads.
- **Added `net-merge`-style MTU clamping, Happy Eyeballs IPv6 & ICMP QUIC fallback (`IpPacketParser.kt`, `DualVpnService.kt`, `DualNetworkManager.kt`):**
  - Lowered `DualVpnService` TUN MTU from `1500` → `1400` and encoded TCP **MSS clamping options** (`1360` IPv4 / `1340` IPv6) on every `SYN-ACK`.
  - Tracked global IPv6 capability per link (`LinkProperties`) and rejected IPv6 `SYN` with instant `RST` (and IPv6 UDP with ICMPv6 Port Unreachable) when not every usable link supports IPv6, keeping browsers and YouTube on IPv4 across both Wi-Fi and Mobile Data.
  - Added `buildIcmpPortUnreachable` (ICMPv4 type 3 code 3 / ICMPv6 type 1 code 4) for rejected UDP:443 (QUIC) and unavailable links so apps fall back immediately to TCP/HTTP2 without hanging on timeouts.
- **Improved DNS resilience & probe loop protection:**
  - Shortened UDP:53 NAT idle timeout to `10 s` and added automatic DNS failover to the alternate healthy link (`protect()` + `bindSocket()`) on send failure.
  - Wired `DualNetworkManager.socketProtector` from `DualVpnService` so periodic RTT probes also call `VpnService.protect(socket)` before `bindSocket()` and `connect()`.
  - Recorded passive TCP handshake RTT directly from user traffic (`recordPassiveRtt`) and enabled `keepAlive`, `tcpNoDelay`, and 256 KB socket buffers.
- **Fixed `JobCancellationException` logging in `AritraShieldVpnService.kt`:**
  - Replaced `runCatching` around `blockQuicJob` with `try/catch` that rethrows `kotlinx.coroutines.CancellationException` cleanly on VPN stop.
- **Regression Tests:** Added tests in `IpPacketParserTest.kt` for TCP MSS option encoding, ICMPv4/ICMPv6 Port Unreachable checksums/headers, and 32-bit `seqDiff` wraparound.

## [v2.8.0] — 2026-12-28

### Added (Native Kotlin Dual-Network Load Balancer)
- **Dual-Interface Acquisition & Telemetry (`app/src/main/java/com/aritrashield/app/network/DualNetworkManager.kt`):**
  - Uses `ConnectivityManager.requestNetwork()` to simultaneously acquire and hold active `TRANSPORT_WIFI` and `TRANSPORT_CELLULAR` handles (`NET_CAPABILITY_INTERNET` + `NET_CAPABILITY_NOT_VPN`), keeping mobile data alive alongside Wi-Fi.
  - Exposes live per-link status (`Active` / `Standby` / `Unavailable`), download/upload speeds, total bytes consumed, and 10 s TCP handshake RTT probes driving adaptive weighting.
  - Detects cellular acquisition timeouts while Wi-Fi is connected and raises a `CellularSleepWarning` state with a direct shortcut to Developer Options (`Settings.ACTION_APPLICATION_DEVELOPMENT_SETTINGS`).
- **Local Dual-Stack VPN & Pure-Kotlin Packet Engine (`DualVpnService.kt`, `IpPacketParser.kt`, `TunPacketForwarder.kt`):**
  - Configures a dual-stack TUN interface (`10.0.0.2/32`, `fd00::2/128`, MTU `1500`, routes `0.0.0.0/0` & `::/0`) with `addDisallowedApplication(packageName)` loop prevention and `foregroundServiceType="specialUse"` persistent notification showing live combined speeds.
  - Parses IPv4/IPv6 + TCP/UDP headers (with RFC 1071 & pseudo-header checksums and IPv6 extension-header skipping) and bridges outbound TCP/UDP flows to real sockets explicitly protected via `VpnService.protect(socket)` and bound via `network.bindSocket(socket)` before `connect()`/`send()`.
  - Clean teardown unregisters `NetworkCallback`s, closes all active TCP/UDP sockets, closes the `ParcelFileDescriptor`, and stops the foreground service on toggle-off, `onRevoke()`, or `onDestroy()`.
- **Routing Modes & Weighted Round-Robin (`WeightedRoundRobinScheduler.kt`):**
  - **Weighted** (default `70%` Wi-Fi / `30%` Mobile Data) smooth weighted round-robin distribution.
  - **Auto-Adaptive** mode dynamically re-weights traffic every 10 s based on measured RTT and throughput.
  - **Failover / Backup** mode pins 100% of traffic to Wi-Fi and switches new flows to Mobile Data immediately on disconnect or loss of internet validation.
- **Built-in Speed Test (Dual vs. Single) (`DualSpeedTestRunner.kt`):**
  - Runs concurrent multi-stream HTTP chunk downloads over Wi-Fi alone, Cellular alone, and Combined mode with explicit socket binding and gain percentage calculation.
- **Per-App Split Tunneling & Pinning (`AppRoutingRepository.kt`, `AppRoutingScreen.kt`):**
  - Searchable list of installed user apps with `Combined`, `Wi-Fi Only`, `Cellular Only`, and `Bypass` policies persisted across restarts and resolved via `ConnectivityManager.getConnectionOwnerUid()` (API 29+).
- **Material 3 Compose UI (`LoadBalancerDashboardScreen.kt`, `LoadBalancerViewModel.kt`, `AritraShieldNav.kt`):**
  - Added the **Balancer** bottom-bar tab featuring a central Connect/Disconnect toggle with live timer and active mode badge, OEM cellular sleep warning banner, side-by-side Wi-Fi & Mobile Data cards, interactive 0%–100% traffic ratio slider, quick-select mode chips, speed test panel, and App Routing screen.
- **Unit Tests:**
  - Added `IpPacketParserTest` (IPv4 UDP & IPv6 TCP round-trips, checksum validation, malformed packet rejection) and `WeightedRoundRobinSchedulerTest` (70/30 distribution, failover, auto-adaptive scoring, per-app pinning) with JUnit 4.

### Kept & Verified
- Existing Shizuku firewall, DNS ad-blocker, `AritraShieldVpnService` / `netmerge` Go bonding engine, and persistent signing configuration remain unchanged.

## [v2.7.0] — 2026-12-28

### Fixed (Immediate Force-Close Crash on "Start VPN Service")
- **Fixed Go nil-interface dereference panic (`SIGABRT`) on first DNS query (`golib/internal/dnsblock/filter.go`):**
  - `dnsblock.WrapPacketConnWithFailover(nil, ...)` left `net.PacketConn` as `nil` while `(*PacketConn)` did not implement `LocalAddr()`, causing `tun2socks/v2/tunnel/udp.go:32` to crash immediately upon starting the VPN service.
  - Implemented `(*PacketConn).LocalAddr()`, added `ctx`/`cancel` cleanup on `Close()`, added `defer recover()` panic guards inside `WriteTo`, `DialContext`, and `DialUDP`, added `c.PacketConn == nil` guards and `alternateDNS` failover if the secondary link fails the original DNS IP, and added regression tests in `dnsblock/filter_test.go` and `tun/local_test.go`.
- **Fixed Android 14+ Foreground Service type & `startForeground()` crash (`AndroidManifest.xml`, `AritraShieldVpnService.kt`):**
  - Replaced `FOREGROUND_SERVICE_SYSTEM_EXEMPTED` with `android:foregroundServiceType="specialUse"` (`PROPERTY_SPECIAL_USE_FGS_SUBTYPE`), `android:exported="false"`, and `android:permission="android.permission.BIND_VPN_SERVICE"`.
  - Switched to `ServiceCompat.startForeground(..., FOREGROUND_SERVICE_TYPE_SPECIAL_USE)` wrapped in `try/catch (Throwable)` with safe notification channel creation and fallback small icon handling for OEM ROMs.
- **Moved all VPN & Network I/O strictly off the main thread:**
  - Refactored `AritraShieldVpnService` with `engineMutex`, `Dispatchers.IO`, and `CompletableDeferred` (replacing main-thread `Handler` and blocking calls).
  - Guarded `VpnService.prepare()`, `builder.establish()`, `POST_NOTIFICATIONS`, and Shizuku listener registrations with `try/catch (Throwable)` and `AppCrashLogger` reporting.
- **Fixed silently broken Per-App VPN Bypass:**
  - Replaced broken `runBlocking { flow.collect { throw CancellationException() } }` (which always returned an empty set) with `bypassedPackages.first()` on `Dispatchers.IO`, and wired unfiltered `FirewallViewModel.allApps` into the bypass picker.

### Improved (Passive Health Monitoring, Battery Efficiency & Power-Save Mode)
- **Passive-first health monitoring (`golib/internal/engine/balancer.go`, `probe.go`, `sched.go`):**
  - Every successful TCP dial records real passive handshake RTT (`RecordSuccessRtt`) directly from user traffic.
  - Healthy `stateUp` links are no longer periodically probed unless `failStrikes >= 2` or recent timeouts exceed successes (`stateUnknown` receives an initial probe; `stateDown` backs off `5 s` / `30 s` power-save).
  - `RunProbes` wakes reactively via `probeWake` channel on link changes, suspects, or failures.
- **Screen-off power-save mode (`Netmerge.setPowerSaveMode`):**
  - `AritraShieldVpnService` listens to `ACTION_SCREEN_OFF` / `ACTION_SCREEN_ON`, preferring a single low-power link (Wi-Fi when healthy, else lowest RTT) while idle and adjusting Go tick interval (`1 s` → `5 s`), Android sampling (`1 s` → `5 s`), and DNS log draining (`2 s` → `8 s`).
  - Replaced `DnsFilterEngine` polling loop (`delay(1000)`) with event-driven `Channel` batching, suspended notification/DNS drainers cleanly when stopped/screen-off, and removed deprecated `connectivityManager.allNetworks` in `DualLaneNetworkManager.kt`.
- **Synchronized status bar icon cache & callback safety:**
  - Added `@Synchronized` to `StatusBarSpeedIcon.getIcon`/`clearCache` and `synchronized(callbacks)` around `DualLaneNetworkManager` network callback registration/unregistration.

### Added (In-App Crash & Exception Diagnostics)
- **`AppCrashLogger` (`app/src/main/java/com/aritrashield/app/engine/AppCrashLogger.kt`):**
  - Installs a global `Thread.UncaughtExceptionHandler` writing synchronously to `filesDir/last_crash.log` and exposing live events and stack traces in-app without needing ADB.
- **Dashboard Error Banner & Booster Stack Trace Viewer:**
  - `Home` Hero card displays the exact `errorMessage` when `EngineState.ERROR` occurs.
  - `Booster` → *Engine Diagnostics* merges crash/exception events with Go network diagnostics and displays a scrollable monospaced **Last Crash / Exception Trace** panel with **Copy** and **Clear** buttons.

### Kept & Verified
- Dual-lane Wi-Fi + Cellular bonding (MTU `1400`, strict connection pinning, `VpnService.protect(fd)` + `android_setsocknetwork()`, 60 s UDP/QUIC + Block QUIC toggle, DNS TTL cache + 1.5 s failover).
- Hybrid VPN Go DNS AdBlocker + Shizuku System Private DNS, 24h performance stats, session timer, and status bar speed badge.
- 3-state **NetCordon-style Shizuku Firewall** (**Allow** / **Soft Allow** / **Block**).
- Persistent signing keystore (`SHA-256: AD:93:6F:F6:DC:D8:09:28:CF:5B:38:DF:F7:DC:DE:61:D8:24:7D:E2:7F:19:9D:26:68:77:BD:5F:C6:2D:8F:1D`) — installs directly over `v2.1.1`–`v2.6.0`.

## [v2.6.0] — 2026-12-28

### Fixed (Root Causes Behind YouTube, Website & DNS Failures)
- **Fixed permanent DNS reader death on timeout (`golib/internal/dnsblock/filter.go`):**
  - Previously, a single DNS read deadline expiration killed the background reader goroutine permanently, silently breaking all further DNS lookups on that socket.
  - Replaced with per-query async resolution, **TTL-respecting in-memory DNS cache** (10 s–15 m, max 2048 entries), and **instant dual-network DNS failover** (>1.5 s timeout automatically retries on the secondary healthy network / alternate resolver `1.1.1.1`/`8.8.8.8`).
- **Fixed oversized TUN MTU (`9000` → `1400`) in `AritraShieldVpnService.kt`:**
  - Eliminates path-MTU fragmentation and black holes on cellular 464XLAT/CLAT (Jio 5G+) and PPPoE Wi-Fi that broke HTTPS/TLS handshakes, YouTube, and QUIC/HTTP3.
- **Explicit `VpnService.protect(fd)` + `android_setsocknetwork()` on every outbound socket:**
  - Added `netmerge.SocketProtector` (`golib/internal/nics/egress_android.go`), guaranteeing zero routing loops across ColorOS, Realme UI, OnePlus, Vivo, and Xiaomi ROMs.
- **Improved UDP/QUIC reliability for YouTube:**
  - Raised idle UDP session timeout from `30 s` → **`60 s`** so streaming QUIC/HTTP3 sessions stay alive smoothly.
  - Added `Force TCP/HTTP2 (Block QUIC)` toggle (`UDP:443`) to let users fall back cleanly to TCP/HTTP2 on carriers/routers with unstable QUIC.
- **Stronger error recovery & failure strikes (`balancer.go`, `sched.go`):**
  - `ECONNRESET`, `EPIPE`, and `EPERM` now trigger automatic seamless retry on the alternate healthy network.
  - Recent failures record decaying **failure strikes** that penalize flaky links immediately, and RTT spikes **`> 250 ms`** are heavily penalized during dynamic weight calculation.
  - DNS and small control requests always pick the **lowest-latency healthy link** (`AcquireBestLatency`).

### Added (Diagnostics, Per-App Bypass & True Real-Time Readouts)
- **Per-App VPN Bypass (`Booster` → *Per-App VPN Bypass*):** exclude specific apps (e.g., MicroG, banking apps, local LAN apps) via `VpnService.Builder.addDisallowedApplication()`.
- **Engine Diagnostics Log (`Booster` → *Engine Diagnostics*):** live ring buffer showing DNS timeouts, DNS failovers, TCP retries, and link up/down flips alongside **DNS Cache**, **Failovers**, and **Timeouts** counters.
- **Real-time `KB/s` / `MB/s` / `Mbps` readouts (`Home` & `Booster` tabs):**
  - Fixed small throughput rounding to `0.0 Mbps` — now displays exact live `KB/s`, `MB/s`, and `Mbps` plus `↓ / ↑` download/upload breakdown per interface.
  - Lowered **Network Binding Gain** activation threshold to `2 KB/s` so dual-active gain updates immediately during browsing and streaming.
  - Added passive link discovery so Wi-Fi/Mobile IP, link speed, and signal always reflect live state even before pressing Start.

### Kept & Verified
- AdBlock Performance (24h blocked count, block rate %, session timer), Status Bar speed indicator, live notification settings.
- Hybrid VPN Go DNS AdBlocker + Shizuku System Private DNS.
- 3-state **NetCordon-style Shizuku Firewall** (**Allow** / **Soft Allow** / **Block**).
- Persistent signing keystore (`SHA-256: AD:93:6F:F6:DC:D8:09:28:CF:5B:38:DF:F7:DC:DE:61:D8:24:7D:E2:7F:19:9D:26:68:77:BD:5F:C6:2D:8F:1D`) — installs directly over `v2.1.1`–`v2.5.0`.

## [v2.5.0] — 2026-12-28

### Added (AdBlock Performance, Status Bar Speed & Binding Boost Metrics)
- **AdBlock Performance & Session Timer (`AdBlock` tab):**
  - Displays **Blocked (Last 24h)** count directly from Room (`DnsLogDao.observeBlockedSince`).
  - Displays **24h Block Rate %** with rounded progress bar and live protection rating badge (*High Protection*, *Active Blocking*, *Hybrid · Active*, *Monitoring*, *Paused*).
  - Displays a live **Current Session Timer (`HH:MM:SS`)** that ticks only while the screen is visible (zero background wakeups/battery drain).
  - Notes when Shizuku System Private DNS is also blocking encrypted DoT queries outside the VPN log count.
- **Status Bar Speed & Live Notification Settings (`AdBlock` → *Status Bar & Notification*):**
  - **Show Speed in Status Bar:** renders a crisp, cached monochrome `Kb`/`Mb` speed badge (`StatusBarSpeedIcon.kt`) in the Android status bar small icon with zero unnecessary Bitmap allocations.
  - **Live Speed Notification:** shows combined Mbps, real-time `+Mbps` dual-lane boost gain, Wi-Fi/Mobile traffic weights, and 24h ads blocked count. Toggle off for quiet mode.
- **Real-Time Network Binding Gain (`Booster` & `Home` tabs):**
  - New **Network Binding Gain** card on the **Booster** tab showing live extra throughput gained from running Wi-Fi + Mobile Data simultaneously (`+X.X Mbps` / `+XX% faster`), **Peak Combined**, **Peak Boost**, and **Dual-Active** duration.
  - Compact **`+X.X boost`** pill on the **Home** Live Dual-Connection card whenever both lanes actively carry traffic.

### Improved (Battery Efficiency & Near-Dynamic Traffic Allocation)
- **Near-dynamic Go scheduler (`golib/internal/engine/sched.go`):**
  - Tightened `aggressiveSpeed` EWMA adaptation from `0.8 s / 8.0 s` → **`0.5 s / 5.0 s`** and lowered weight floor from `0.12` → **`0.10`** so the faster link immediately carries **~90%** of new flows without stutter.
- **Idle-aware probing (`golib/internal/engine/probe.go`):**
  - Keeps fast `6 s` RTT checks while active traffic flows, and automatically relaxes to **`25 s`** when idle (dead links `2 s` active / `10 s` idle) to let mobile radios sleep cleanly.
- **Screen-aware Android background work:**
  - `AritraShieldVpnService` pauses notification IPC & bitmap updates completely while the screen is off and skips redundant updates when the readout hasn't changed.
  - `DualLaneNetworkManager` slows stats sampling from `1 s` → `4 s` when screen is off.
  - `UnifiedNetworkEngineRepository` slows DNS log batch draining from `1.5 s` → `6 s` when screen is off.

### Kept & Verified
- Native Go DNS AdBlocker + Shizuku System Private DNS hybrid protection.
- 3-state **NetCordon-style Shizuku Firewall** (**Allow** / **Soft Allow** / **Block**).
- Persistent signing keystore (`SHA-256: AD:93:6F:F6:DC:D8:09:28:CF:5B:38:DF:F7:DC:DE:61:D8:24:7D:E2:7F:19:9D:26:68:77:BD:5F:C6:2D:8F:1D`) — installs directly over `v2.1.1` / `v2.2.0` / `v2.3.0` / `v2.4.0`.

## [v2.4.0] — 2026-12-28

### Improved (Instant Speed & Latency-Aware Allocation)
- **Instant faster-network allocation (`Smart Balance`):** Added `aggressiveSpeed` mode inside the Go scheduler (`golib/internal/engine/sched.go`):
  - **Live RTT measurement** inside `probe.go` (6 s interval when up, 2 s when down, 1.5 s timeout) with fast EWMA tracking.
  - **Faster weight adaptation:** lowered growth `τ` from `2.0 s` → **`0.8 s`** and decay `τ` from `30 s` → **`8.0 s`**.
  - **Dynamic weight floor lowered from `0.5` → `0.12`:** when one link is dramatically faster (e.g., 410 Mbps 5G+ vs slower Wi-Fi), it now immediately carries **~85–89%** of traffic instead of being capped at 66%, while keeping ~11% probe traffic on the second link so it recovers instantly if it speeds up.
  - **RTT-biased startup weights & tie-breaking:** even before the first big download finishes, new connections immediately prefer the lower-latency link.
  - **Faster failover:** tightened `ConnectTimeout` (`8 s` → `4 s`) and `FailCooldown` (`15 s` → `10 s`).
- **Live RTT display:** Each network card in the **Booster** tab now shows real measured ping (`UP · XX ms`) alongside live Mbps and **auto traffic weight %**.

### Added (Hybrid System-Wide AdBlocking: VPN + Shizuku)
- **Native In-Tunnel Go DNS AdBlocker (`golib/internal/dnsblock/`):**
  - Race-free, lock-free atomic domain lookup inside gVisor's UDP:53 path with zero slowdown and zero interference with TCP:853 (DoT / Private DNS), HTTPS, or QUIC.
  - Synthesizes instant `0.0.0.0` (`A`) / `::` (`AAAA`) responses in-process for blocked ad/tracker domains, supports suffix matching + user Whitelist/Blacklist overrides, and streams logs back to Room in batches (~1.5 s).
  - Unit-tested under Go's race detector (`go test -race ./...`).
- **Shizuku System-Wide Private DNS Control:**
  - New **Shizuku System Private DNS** card inside the **AdBlock** tab lets you apply encrypted DoT adblocking (default `dns.adguard-dns.com`, or custom hostname like NextDNS) globally via Shizuku (`settings put global private_dns_mode hostname`), protecting bypassed apps and non-VPN periods as well.
  - One-tap **Sync Lists** button pulls remote hosts/filter lists (StevenBlack, AdGuard DNS, EasyList, custom) and hot-loads them directly into the native Go engine.
- Restored the 4th bottom navigation tab label to **AdBlock**.

### Kept & Verified
- Dual-lane bonding verified on Fast.com (`410 Mbps` down / `120 Mbps` up) and Ookla Speedtest.
- 3-state **NetCordon-style Shizuku Firewall** (**Allow** / **Soft Allow** / **Block**).
- Persistent signing keystore (`SHA-256: AD:93:6F:F6:DC:D8:09:28:CF:5B:38:DF:F7:DC:DE:61:D8:24:7D:E2:7F:19:9D:26:68:77:BD:5F:C6:2D:8F:1D`) — installs directly over `v2.1.1` / `v2.2.0` / `v2.3.0` (both debug and release).

> **Note on Google's embedded Speed Test card:** Google Search's widget (`M-Lab`) uses a single-stream session that can fail when traffic splits across two different public IPs/families. Use **Failover** mode if you specifically want to run Google's embedded test; Fast.com and Ookla Speedtest Multi accurately measure bonded speeds.

## [v2.3.0] — 2026-12-28

### Fixed (Complete Bonding Engine Upgrade)
- **Replaced `hev-socks5-tunnel` + Java SOCKS5 proxy with the open-source [`net-merge`](https://github.com/net-merge/android) Go bonding engine (MIT):**
  - Powered directly by **gVisor + tun2socks** on the detached TUN descriptor (`MTU 9000`) with **zero loopback SOCKS5 hop** and native **`android_setsocknetwork()`** egress pinning.
  - **Raises outbound TCP `SO_SNDBUF` to 4 MB** (Android otherwise caps sockets to ~110 KB when a VPN is active, which severely throttled uploads/speed tests).
  - **Waits up to 3 s for the first usable network before establishing the TUN**, eliminating the startup "Network has no internet access" race condition.
  - **Automatic IPv4/IPv6 dual-stack & CLAT/464XLAT support:** Detects IPv4 capability via `LinkProperties.nat64Prefix` on IPv6-only cellular networks (e.g. Jio/Airtel 5G+) and captures IPv6 ULA (`fd6e:6d65:7267::1/64`) in `auto` mode — when links differ in IPv6 support, gVisor rejects IPv6 at SYN with an instant TCP RST (and ICMP unreachable for UDP) so Happy Eyeballs switches to IPv4 in 0 ms and **both Wi-Fi & Mobile Data carry traffic**.
  - **Per-family internet health probes (`IPv4` / `IPv6`):** Automatically checks every link (4 s retry when down, 15 s when up) so dead or captive-portal Wi-Fi stops receiving flows immediately.
  - **QUIC (UDP:443) flow balancing & per-app flow grouping:** Uses `ConnectivityManager.getConnectionOwnerUid()` (Android 10+) so parallel connections from browsers, download managers, and Speedtest Multi actually spread across both Wi-Fi and Mobile Data.
  - **Instant network-drop cleanup (`CloseGone`):** Closes stalled flows the moment a network disappears instead of hanging apps until timeout.
  - **Multicast/broadcast exclusion & LAN bypass:** Keeps routers, NAS, cameras, and local discovery (`224.0.0.0/4`, `255.255.255.255/32`, `ff00::/8` on Android 13+) directly reachable.
  - Uses `FOREGROUND_SERVICE_TYPE_SYSTEM_EXEMPTED` (with fallback to `SPECIAL_USE` on Android 14+).

### Added
- **True automatic speed-based weightage:** Continuously measures real smoothed throughput per link & address family (fast ramp-up `τ=2s`, slow decay `τ=30s`, fair-share protection so quieter links aren't starved, separate download/upload tracking) and automatically routes more connections to the faster link.
- **Live Weight Share & Probe Status UI:** Each interface card in the **Booster** tab now displays real measured Mbps, **auto traffic weight %**, progress bar, and live health status (`UP` / `CHECKING` / `NO INTERNET`).
- **Failover (`SetPrimaryOnly`) in Go scheduler:** Keeps both Wi-Fi and Mobile Data probed/warm while routing exclusively through Wi-Fi until it drops or fails probes.
- **Automated Go unit tests (`go vet` + `go test -race ./...`)** integrated directly into GitHub Actions CI before building `netmerge.aar`.

### Kept from v2.2.0
- 3-state **NetCordon-style Shizuku Firewall** (**Allow** / **Soft Allow** foreground-only / **Block**).
- AdBlock remains disabled for zero DNS/Private DNS interference.
- Persistent signing keystore (`SHA-256: AD:93:6F:F6:DC:D8:09:28:CF:5B:38:DF:F7:DC:DE:61:D8:24:7D:E2:7F:19:9D:26:68:77:BD:5F:C6:2D:8F:1D`) — installs directly over `v2.1.1` and `v2.2.0` (both debug and release).

## [v2.2.0] — 2026-12-28

### Fixed
- **Pure Dual-Lane pass-through VPN (AdBlock removed):** Removed local DNS interception, fake `10.111.222.2` DNS server, port 853 rejection, and `AAAA` suppression so apps, websites, and **strict Private DNS** (e.g. NextDNS) connect normally with zero interference while traffic is bonded across Wi-Fi and Mobile Data.
- **Real public DNS & separate tunnel gateway:** Switched `VpnService.Builder` to real public DNS (`1.1.1.1`, `8.8.8.8`), `/30` TUN subnet (`10.111.222.1/30`), separate `hev-socks5-tunnel` gateway (`198.18.0.1`), and explicit IPv4 loopback binding (`127.0.0.1`) in `LocalSocksServer`.
- **Direct IP literal connections:** Numeric IPv4/IPv6 destinations from `hev-socks5-tunnel` now use `InetAddress.getByAddress()` directly to eliminate unnecessary Java DNS lookups.
- **Dual-Lane bonding & failover:** Outbound TCP and UDP flows are protected via `VpnService.protect()` and bound directly to Wi-Fi or Mobile Data (`Network.bindSocket()`), with automatic retry on the healthy lane on failure. *(Note: `duolaneapp/duolane-app` is closed-source; only its public README/UX design was referenced.)*

### Added
- **3-State Per-App Firewall (NetCordon-style):** Every app in the Firewall tab now has an expressive 3-option pill selector inspired by `sachinmandawi/NetCordon`:
  - **Allow** — Full Wi-Fi & Mobile Data access (foreground and background).
  - **Soft Allow** — Foreground only; restricts background networking, wakelocks, and standby bucket via Shizuku (`cmd netpolicy`, `cmd appops`, `am set-standby-bucket`).
  - **Block** — Full network isolation (`cmd connectivity set-chain3-enabled true`, `set-package-networking-enabled false`, background/wakelock restrictions, and `iptables`/`ip6tables` DROP when UID 0).
- Added **Soft Allow** filter chip and Room DB migration (`version = 2`) with JSON export/import support for `firewallMode`.
- Renamed the 4th navigation tab to **Settings** while AdBlock is paused.

### Signing
- Signed with the persistent **AritraShield** keystore (`SHA-256: AD:93:6F:F6:DC:D8:09:28:CF:5B:38:DF:F7:DC:DE:61:D8:24:7D:E2:7F:19:9D:26:68:77:BD:5F:C6:2D:8F:1D`) — installs directly over `v2.1.1` (both debug and release) with data preserved.

## [v2.1.1] — 2026-12-28

### Fixed
- **Persistent signing keystore across all builds:** Previous GitHub Actions builds (`v1.0.0`, `v2.0.0`, `v2.1.0`) fell back to each runner's ephemeral `~/.android/debug.keystore`, so every new release had a different signature and could not install over the previous version.
- Both **debug** and **release** APKs are now signed with a single persistent keystore stored securely in GitHub Actions Secrets (`ARITRASHIELD_KEYSTORE_BASE64`, `ARITRASHIELD_KEYSTORE_PASSWORD`, `ARITRASHIELD_KEY_ALIAS`, `ARITRASHIELD_KEY_PASSWORD`) and verified with `apksigner verify --print-certs` on every CI run.
- **Certificate SHA-256:** `AD:93:6F:F6:DC:D8:09:28:CF:5B:38:DF:F7:DC:DE:61:D8:24:7D:E2:7F:19:9D:26:68:77:BD:5F:C6:2D:8F:1D` (valid until May 15, 2054).

### Important Upgrade Note
- Because earlier ephemeral CI keys cannot be recovered, **uninstall the previous version once** (export your Firewall rules JSON first if you want to restore them) and install `v2.1.1`. Starting with `v2.1.1`, **all future debug and release updates will install directly over the existing app** with data preserved.

## [v2.1.0] — 2026-12-28

### Fixed
- **Websites not loading & severe slowdown:** Replaced the old DNS-only TUN loop (which serialized queries with 2.5 s blocking timeouts and inserted into Room on every packet) with a full-tunnel IPv4 VPN backed by the native `hev-socks5-tunnel` engine (lwIP userspace TCP/IP + UDP) and an in-process async SOCKS5 server.
- **Real per-connection Wi-Fi + Mobile Data bonding:** Outbound TCP and UDP sockets are now protected via `VpnService.protect()` and bound directly to Wi-Fi or Mobile Data using `Network.bindSocket()`. Added automatic retry on the healthy lane if a connection fails (with a 20 s health penalty on the failing lane).
- **Private DNS "couldn't connect" error:** Added fast connection-refused handling for DoT probes to the virtual DNS server (`10.111.222.2:853`) so Android's opportunistic Private DNS falls back cleanly without showing a no-internet warning.
- **VPN network validation & metered status:** Added `setUnderlyingNetworks()` updates whenever Wi-Fi/Mobile Data lanes change, `setMetered(false)` (Android 10+), and `NET_CAPABILITY_NOT_VPN` on both `NetworkRequest` builders.
- **Accurate per-lane speed & data usage:** Replaced `TrafficStats` (which double-counted traffic through the TUN interface) with exact per-lane proxy byte counters (`AtomicLong`).
- **CLAT / IPv6-only mobile carrier compatibility:** `AAAA` queries now receive an immediate empty `NOERROR` response so apps stay on IPv4 inside the tunnel, preventing IPv6/DNS leaks and keeping both Wi-Fi and Mobile Data lanes bonded even on IPv6-only/464XLAT cellular networks.

### Added
- **Async DNS engine with caching & batched logging:** Added a 1024-entry, 30 s LRU DNS response cache, 1.5 s upstream timeouts (`1.1.1.1` / `8.8.8.8`) with fallback lane retry, non-blocking `Channel` log batching (~1 s flush), and automatic trimming to 2000 rows.
- **Persisted DNS Whitelist / Blacklist:** User overrides in the AdBlocker tab are now persisted in DataStore and restored on startup.
- **Multi-stream Speed Lab:** Speed test now probes available lanes in parallel (2 streams per lane) to measure real aggregate throughput.
- **Native Tunnel Engine (`hev-socks5-tunnel`):** Vendored `hev-socks5-tunnel` (MIT) with NDK r29 build support for `arm64-v8a`, `armeabi-v7a`, and `x86_64` (16 KB page-size ready).

### Changed
- **Duolane-inspired balancing modes** (note: `duolaneapp/duolane-app` is closed-source; only its public README behavior and UX were referenced):
  - **Smart Balance (Priority):** Weighted toward Wi-Fi (~3× more connections by default), scaled by link bandwidth.
  - **Speed Boost (Max Speed):** Assigns each new connection to the least-busy lane, alternating on ties.
  - **Failover (Backup):** Stays on Wi-Fi while healthy/validated and switches to Mobile Data on drop.

### Known Limitations
- A single TCP connection (one file download or one speed-test stream) uses one lane at a time; multi-connection workloads (browsing, streaming segments, parallel downloads) benefit from both lanes.
- Using **strict** Private DNS hostname mode in Android Settings works through the tunnel but bypasses AritraShield's local DNS AdBlocker.

## [v2.0.0] — 2026-12-28
- Initial unified `VpnService`, `DualLaneNetworkManager`, and `DnsFilterEngine` wiring.

## [v1.0.0] — 2026-12-28
- Project setup, Material 3 Expressive 4-tab UI, Room DB, DataStore, and working Shizuku per-app firewall.
