# Implementation stack options for the Itchy Duck Bridge

**Research snapshot:** 2026-08-30

**Decision ticket:** [Compare implementation stacks for the cross-platform Itchy Duck Bridge](https://github.com/rubixhacker/itchy-duck/issues/5)

## Executive summary

Three stacks are credible enough to carry into architecture selection:

1. **Tauri 2 with a Rust core and system WebView UI** is the strongest small-runtime option. Tray UI, installers, signed updates, networking, and logging have first-party support. Its material risk is Bluetooth: Tauri has no first-party BLE plugin, so the bridge would depend on a community Rust library such as `btleplug` or on platform-specific adapters.
2. **Electron with a Node main process and bundled Chromium UI** is the strongest web-team/productivity option. Tray UI, Chromium Web Bluetooth, networking, accessibility, crash capture, packaging, and Windows/macOS updates are mature. Its costs are shipping Chromium and Node, maintaining their fast security cadence, carefully containing privileged IPC, and supplying a Linux update policy.
3. **Qt 6 with C++ and Widgets or QML** is the strongest integrated native option. Qt itself supplies tray UI, BLE central support on all three target operating systems, IP networking, local IPC, accessibility, deployment tooling, and a cross-platform installer/update framework. Its costs are C++/Qt expertise, deployment and licensing discipline, and a required MSVC build on Windows for Bluetooth.

No stack removes the need for platform release engineering. Apple requires Developer ID signing, Hardened Runtime, notarization, and a secure timestamp for direct distribution; Windows requires a trusted signing identity for a good first-run experience, and even a newly signed build may initially have limited SmartScreen reputation ([Apple notarization requirements](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution), [Microsoft SmartScreen guidance](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)). Linux packaging, trust, tray behavior, and update integration vary by distribution and desktop environment.

This report does **not** select a stack. It identifies decision-driving trade-offs and the validation needed before an ADR can do so.

## Scope and assumptions

The bridge is assumed to be a background desktop application with a tray/menu-bar surface and an optional accessible diagnostics window. It owns BLE and IP connections to Microducks, while a TurboWarp extension talks to it through an authenticated loopback protocol.

“Wi-Fi adapter” here means a transport adapter that reaches a Microduck over an existing IP network. TCP, UDP, HTTP, and WebSocket APIs are sufficient for that scope. Joining networks, provisioning SSIDs, or managing OS Wi-Fi radios is a different requirement and would need platform-specific APIs in every candidate.

The comparison intentionally avoids fixed package-size or memory numbers. Those numbers depend on enabled modules, UI content, symbols, target architecture, installer compression, and process activity; they should come from comparable release prototypes, not framework marketing.

## Credible shortlist

| Decision dimension | Tauri 2 / Rust | Electron / Node | Qt 6 / C++ |
| --- | --- | --- | --- |
| Windows, macOS, Linux | Yes; system WebView and native Rust core | Yes; bundled Chromium and Node | Yes; supported native desktop configurations |
| Tray/menu bar | First-party | First-party | First-party |
| BLE central/GATT | Community Rust library or custom native adapter | Chromium Web Bluetooth, native add-on, or helper | First-party Qt Bluetooth |
| Wi-Fi/IP transport | Rust networking ecosystem | Node/Electron networking | First-party Qt Network/WebSockets |
| Loopback service | Rust HTTP/WebSocket server | Node HTTP/WebSocket server | Qt TCP/WebSocket server; local sockets for internal IPC |
| Offline installers | Native bundles; Windows offline WebView strategy must be explicit | Packaging-tool output contains bundled runtime | Qt Installer Framework explicitly supports offline installers |
| Built-in update story | Signed updater artifacts on all three desktop OSes | Built-in updater on Windows/macOS; no built-in Linux updater | Maintenance Tool and repositories on all three; more release engineering |
| Accessibility basis | Web UI through the target system WebView; verify per OS | Chromium accessibility tree | Native Qt accessibility bridge |
| Runtime footprint model | Reuses OS WebView; native Rust binary and selected assets | Ships Chromium, Node, and app assets | Ships selected Qt libraries/plugins, or a statically linked build subject to licensing |
| Principal integration risk | Non-first-party BLE | BLE semantics plus bundled-runtime/security cadence | C++/Qt expertise, deployment, licensing, Windows toolchain constraint |

## Option 1: Tauri 2 with Rust

### What is first-party

Tauri 2 has a first-party tray API with menus and click events. Its own reference also records Linux differences: left-click menu control and tooltips are unsupported, and an icon may not appear until a menu exists ([Tauri tray API](https://v2.tauri.app/reference/javascript/api/namespacetray/)). The official distribution tooling emits platform bundles including AppImage, Debian, RPM, App Bundle/DMG, and Windows MSI/NSIS formats ([Tauri distribution overview](https://v2.tauri.app/distribute/), [Windows installer guide](https://v2.tauri.app/distribute/windows-installer/)).

The first-party updater can produce and verify signed update artifacts for Linux AppImage, macOS app bundles, and Windows MSI/NSIS installers. Update signatures are mandatory and distinct from operating-system code signing ([Tauri updater](https://v2.tauri.app/plugin/updater/)). Tauri also has maintained logging, HTTP, and WebSocket plugins ([official plugin catalog](https://v2.tauri.app/plugin/), [logging plugin](https://v2.tauri.app/plugin/logging/)). Fine-grained capabilities can deny a webview access to privileged commands unless it matches an explicit capability, which is useful for keeping a diagnostics UI narrower than the transport core ([Tauri capability configuration](https://v2.tauri.app/reference/config/#capability)).

Tauri uses the platform WebView rather than bundling one uniform browser runtime. On Windows that is WebView2; the prerequisites state it is already installed on supported Windows 10 versions and later, but an offline installer plan must still account for machines where the required runtime is missing ([Tauri prerequisites](https://v2.tauri.app/start/prerequisites/), [Tauri architecture](https://v2.tauri.app/concept/architecture/)). This model can reduce what the application itself ships, but creates a WebView-version test matrix.

### Bluetooth and network fit

The official Tauri plugin catalog does not contain BLE. A plausible Rust dependency is [`btleplug`](https://github.com/deviceplug/btleplug), whose project documentation supports central/GATT operations on Windows, macOS 10.15+, and Linux and identifies its native backends and caveats. It supports discovery, connect/disconnect, reads, writes, notifications, and RSSI across the three target systems. It does not support Bluetooth Classic. Linux discovery filters are merged by BlueZ across D-Bus clients, so application-level post-filtering is required; macOS packaging needs `NSBluetoothAlwaysUsageDescription`. The project explicitly says it does not itself support Tauri, so a Tauri integration remains bridge-owned.

IP transport and the loopback server fit Rust well through ordinary async TCP/HTTP/WebSocket libraries. This is technically straightforward, but the architecture should isolate all network and BLE behavior behind transport-neutral core interfaces rather than expose Rust-library types to the webview.

### Decision-relevant trade-offs

- **Advantages:** smallest shipped runtime model of the three; Rust memory-safety benefits in a long-running hardware process; first-party signed updater on all targets; explicit UI-to-core capability boundary; no Node runtime in production.
- **Risks:** BLE quality and maintenance sit outside Tauri; system WebViews introduce rendering/accessibility variance; Windows truly-offline installation needs an explicit WebView2 payload or supported-runtime policy; Rust plus frontend tooling creates a two-language application unless the UI remains minimal.
- **Accessibility:** standard semantic HTML can use the platform WebView accessibility bridge, but Tauri does not publish one cross-platform accessibility contract. Keyboard, screen-reader, high-contrast, and scaling behavior must be verified on the actual Windows, macOS, GNOME, and KDE targets.

## Option 2: Electron with Node

### What is first-party

Electron embeds Chromium and Node into the application binary to provide one JavaScript/HTML/CSS codebase on Windows, macOS, and Linux ([Electron introduction](https://www.electronjs.org/docs/latest/)). Its first-party `Tray` API covers all three targets and documents Linux StatusNotifierItem/GtkStatusIcon differences ([Electron Tray](https://www.electronjs.org/docs/latest/api/tray/)). Its renderer accessibility follows web accessibility, and Electron exposes Chromium’s accessibility tree when assistive technology is present ([Electron accessibility](https://www.electronjs.org/docs/latest/tutorial/accessibility)).

Electron’s `autoUpdater` supports macOS and Windows only; the project recommends the distribution package manager on Linux ([Electron autoUpdater](https://www.electronjs.org/docs/latest/api/auto-updater/)). Official distribution guidance delegates packaging to tools such as Electron Forge, followed by OS code signing ([distribution overview](https://www.electronjs.org/docs/latest/tutorial/distribution-overview)). Because Chromium and Node ship with the app, an offline installer does not depend on a separately downloaded browser runtime, but the installer is structurally heavier than a system-WebView application.

Electron has unusually strong built-in diagnostics: Crashpad-backed crash reporting, Chromium network logging, and performance tracing ([`crashReporter`](https://www.electronjs.org/docs/latest/api/crash-reporter), [`netLog`](https://www.electronjs.org/docs/latest/api/net-log/), [`contentTracing`](https://www.electronjs.org/docs/latest/api/content-tracing/)). Node also provides stable diagnostics channels for application instrumentation ([Node diagnostics channel](https://nodejs.org/api/diagnostics_channel.html)).

### Bluetooth and network fit

Electron exposes Chromium Web Bluetooth. A `navigator.bluetooth.requestDevice()` request produces a main-process `select-bluetooth-device` event; without an application listener, requests are cancelled ([Electron device-access guide](https://www.electronjs.org/docs/latest/tutorial/devices), [`select-bluetooth-device`](https://www.electronjs.org/docs/latest/api/web-contents/#event-select-bluetooth-device)). This is a credible GATT path without a native Node add-on, but the exact Microduck discovery, reconnect, notification, adapter-state, and multi-adapter behavior needs hardware tests on all three OSes. If the Web Bluetooth surface is insufficient, a native Node add-on or separate native BLE helper adds ABI, packaging, and signing burden.

Node and Electron provide TCP, HTTP(S), WebSocket-compatible, IPC, and network APIs. A loopback server is therefore routine. The privileged main process should own transports and expose a narrow internal API to any renderer.

### Decision-relevant trade-offs

- **Advantages:** fastest route for a web-skilled team; consistent bundled rendering engine; first-party tray and accessible web UI; built-in crash/network/performance diagnostics; mature packaging ecosystem; Web Bluetooth avoids a native add-on if its capabilities prove sufficient.
- **Risks:** every release ships Chromium and Node, increasing installer/disk footprint and the number of security-sensitive components; the latest three stable Electron majors are supported, creating an ongoing upgrade cadence ([Electron release policy](https://www.electronjs.org/docs/latest/tutorial/electron-timelines)); Linux needs a separate update channel; a native BLE fallback compounds the maintenance surface.
- **Security boundary:** Electron warns that its code can access the filesystem and shell, and requires current versions, sandboxing, context isolation, restrictive content policy, sender validation, and narrow API exposure ([Electron security checklist](https://www.electronjs.org/docs/latest/tutorial/security)). The TurboWarp-facing loopback API must never be a pass-through to `ipcMain`, Node, or renderer APIs.

## Option 3: Qt 6 with C++ and Widgets or QML

### What is first-party

Qt provides the most complete first-party hardware/application surface in the shortlist. `QSystemTrayIcon` supports all current Windows and macOS targets plus Linux desktops implementing StatusNotifierItem or XEmbed; GNOME Shell may omit some activation behaviors without extensions ([Qt system tray](https://doc.qt.io/qt-6/qsystemtrayicon.html)). Qt Bluetooth supports BLE central on Windows, macOS, and Linux BlueZ 5.x ([Qt Bluetooth platform table](https://doc.qt.io/qt-6/qtbluetooth-index.html)). A critical Windows constraint is that Qt 6 removed the Win32 Bluetooth backend, so a MinGW build has no working Bluetooth backend; the bridge must use the MSVC Qt build ([Qt 6 Bluetooth changes](https://doc.qt.io/qt-6/qtbluetooth-changes-qt6.html)).

Qt Network supplies TCP/UDP, HTTP(S), proxies, authentication, and TLS; Qt WebSockets covers persistent full-duplex application traffic ([Qt networking overview](https://doc.qt.io/qt-6/topics-network-connectivity.html), [Qt network programming](https://doc.qt.io/qt-6/qtnetwork-programming.html)). `QNetworkInformation` reports reachability, captive portal, metering, and active medium through Windows, Apple, and NetworkManager backends, but its own documentation warns not to use reachability as a precondition for attempting a connection ([QNetworkInformation](https://doc.qt.io/qt-6/qnetworkinformation.html)). `QLocalServer` supplies named-pipe or Unix-domain-socket IPC for helper processes, while TCP/WebSocket remains the appropriate browser-facing loopback mechanism ([QLocalServer](https://doc.qt.io/qt-6/qlocalserver.html)).

Qt exposes UI semantics through platform accessibility APIs; standard controls supply metadata and custom controls can extend it ([Qt accessibility](https://doc.qt.io/qt-6/accessible.html)). Qt logging categories and custom message handlers support structured support bundles, although hosted crash collection is not a core equivalent to Electron Crashpad ([QLoggingCategory](https://doc.qt.io/qt-6/qloggingcategory.html), [Qt logging](https://doc.qt.io/qt-6/qtlogging.html)).

### Packaging, updates, and runtime

Qt Installer Framework creates native-looking installers on Windows, macOS, and Linux. Offline installers contain all components and need no network during installation; hybrid installers can later receive repository updates. The installed Maintenance Tool handles add, update, remove, and uninstall workflows ([Installer Framework overview](https://doc.qt.io/qtinstallerframework/ifw-overview.html), [offline installers](https://doc.qt.io/qtinstallerframework/ifw-offline-installers.html)). This is cross-platform, but it is a configurable component repository system rather than a one-call app updater, so release metadata, signing, rollback, and UI policy remain application responsibilities.

Qt applications must ship the Qt libraries and plugins they use unless statically linked; accessibility and platform plugins are part of that dependency set. Static linking reduces file count but produces a larger executable and changes licensing/deployment considerations ([Qt deployment](https://doc.qt.io/qt-6/deployment.html)). `macdeployqt` can assemble frameworks/plugins, create a DMG, enable Hardened Runtime, sign, and prepare for notarization ([Qt macOS deployment](https://doc.qt.io/qt-6/macos-deployment.html)).

Qt is available commercially or under GPL/LGPL terms, and some modules are GPL-only. The architecture must decide and review its license/compliance path before choosing dynamic versus static deployment ([Qt licensing](https://doc.qt.io/qt-6/licensing.html)).

### Decision-relevant trade-offs

- **Advantages:** only candidate with first-party cross-platform BLE central support; one framework for tray, native accessibility, networking, internal IPC, deployment, and offline installers; no embedded browser is needed for a small native diagnostics UI.
- **Risks:** C++ ownership and concurrency demand discipline; QML adds another language/runtime if selected; framework libraries/plugins must be packaged correctly; installer/update infrastructure is more configurable but less turnkey; LGPL/commercial and static-link choices need deliberate compliance; Windows BLE fixes the toolchain to MSVC.
- **Support baseline:** Qt publishes explicit supported configurations and tests them. Current Qt 6.10 documentation lists Windows 10 1809+/Windows 11, Windows ARM64, macOS 13+, and named Linux reference distributions; official Linux binaries built on newer glibc may require source builds for older distributions ([Qt supported platforms](https://doc.qt.io/qt-6.10/supported-platforms.html)).

## Cross-cutting architecture requirements

These requirements should be fixed before the stack decision because they dominate security and release behavior more than UI technology does:

1. **Keep the transport core UI-independent.** BLE and Wi-Fi adapters should implement one bridge-owned interface with normalized connection states, cancellation, retry/backoff, telemetry, and safe-stop behavior. Framework or library handles must not leak into the Scratch-facing protocol.
2. **Treat loopback as an untrusted network boundary.** Bind only to loopback addresses, authenticate every client with an unguessable per-install or per-launch capability, validate `Origin` where present, constrain message schemas and sizes, rate-limit expensive operations, and never expose arbitrary filesystem, shell, or framework IPC calls. A local web page or unrelated process must not be able to command a Microduck merely because it can reach the port.
3. **Separate update authenticity from OS signing.** Tauri updater signatures, Electron/Forge update metadata, or Qt repository metadata do not replace Apple notarization or Windows Authenticode. CI needs protected keys, reproducible version metadata, signature verification before replacement, rollback/recovery, and independent release tests on each OS.
4. **Make offline installation a tested product promise.** Test on clean VMs with networking disabled. Include every runtime, framework/plugin, VC runtime, WebView dependency, permission description, and uninstaller required by that candidate.
5. **Design diagnostics for consent and redaction.** A support bundle should contain version/build/signing identity, OS and architecture, adapter availability, permission state, state transitions, bounded logs, and recent categorized errors. It must exclude Microduck credentials, update keys, authentication capabilities, and unrelated network identifiers by default.
6. **Test actual Linux desktop targets.** Tray support is conditional across Tauri, Electron, and Qt. Release gates should cover at least GNOME and KDE on Wayland, plus the chosen package formats and an environment without optional tray extensions.
7. **Make accessibility a release gate.** The tray menu and diagnostics window need keyboard-only use, logical names, focus order, scalable text, high-contrast behavior, and screen-reader verification with Narrator, VoiceOver, and Orca. A framework accessibility API is capability, not proof.

## Architecture-decision trade-offs

The ADR should explicitly weight the following:

- **BLE risk versus language/runtime preference.** Qt minimizes BLE integration risk; Tauri minimizes shipped runtime but accepts a community BLE dependency; Electron may be simple if Web Bluetooth passes all hardware scenarios, but expensive if it later needs a native helper.
- **Update ownership.** Tauri has the most uniform built-in signed updater story. Electron is mature on Windows/macOS but deliberately leaves Linux to package management. Qt offers the most flexible cross-platform installer repository, with correspondingly more policy and tooling to own.
- **Security patch cadence and attack surface.** Electron vendors Chromium and Node and must regularly rebase. Tauri relies partly on OS WebView servicing and ships a privileged Rust core. Qt ships selected native modules/plugins and follows a versioned framework maintenance policy. All require dependency monitoring.
- **UI ambition.** A tiny tray plus diagnostics window favors Tauri or Qt’s lower runtime model. A rich web-authored troubleshooting experience favors Electron. UI ambition should not drive the transport core.
- **Team capability and bus factor.** Rust/front-end, TypeScript/Electron, and C++/Qt require materially different hiring, review, debugging, and release skills.
- **Distribution audience.** Direct consumer downloads emphasize Windows reputation and Apple notarization; managed schools may value MSI/pkg deployment, offline installation, predictable ports, no admin requirement, and controllable updates; Linux users may prefer distro-native packages over self-update.
- **Licensing and supply chain.** Qt’s LGPL/commercial choice is architectural. Electron’s npm/native-add-on graph and Tauri’s Cargo/frontend graph need SBOM, advisory, and update processes. A BLE dependency deserves greater scrutiny than a replaceable UI package.

## Validation required before an ADR chooses

Build the same narrow spike in each serious finalist, not a polished application:

- signed tray application on Windows, macOS, GNOME Wayland, and KDE Wayland;
- scan, identify by service UUID, connect, read/write, subscribe, disconnect, reconnect, permission denial/recovery, radio-off recovery, and two simultaneous Microducks;
- IP discovery or configured-address connection over Wi-Fi, network transition, and reconnect;
- authenticated TurboWarp-to-loopback command plus an attempted unauthorized origin/process connection;
- completely offline install and uninstall on clean machines;
- signed update, interrupted update recovery, rollback or known-safe failure behavior;
- redacted support bundle and screen-reader/keyboard pass;
- comparable release artifact size, idle/active memory, startup time, and steady-state CPU measurements.

The spike should decide whether Electron Web Bluetooth is sufficient, whether `btleplug` meets the Tauri reliability bar, and whether the Qt/MSVC/licensing path is acceptable. Until those three uncertainties are measured, selecting a final stack would be premature.
