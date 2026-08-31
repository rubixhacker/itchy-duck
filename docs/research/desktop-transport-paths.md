# Desktop Bluetooth and Wi-Fi transport paths

- Research ticket: [Determine viable Bluetooth and Wi-Fi control paths on every desktop OS](https://github.com/rubixhacker/itchy-duck/issues/3)
- Research date: 2026-08-31
- Itchy Duck source: [`bd40f675db5b1b59a648597eda80e2976fb8059d`](https://github.com/rubixhacker/itchy-duck/tree/bd40f675db5b1b59a648597eda80e2976fb8059d)
- Microduck source: [`590b986bd8c0d50ae02cb3ea2f59c463b6828168`](https://github.com/pollen-robotics/microduck/tree/590b986bd8c0d50ae02cb3ea2f59c463b6828168)

## Question and decision boundary

What supported end-to-end paths can the Itchy Duck Bridge use to discover, pair with, connect to, and control Microducks over Bluetooth and Wi-Fi on Windows, macOS, and Linux, including platform permissions and limitations?

This report inventories what the Microduck actually implements, maps that onto supported desktop APIs, and separates working capabilities from constraints and unknowns. It does **not** select the Bridge architecture or implement a transport.

## Executive answer

Two complementary paths exist, not two interchangeable control transports:

1. **BLE bootstrap and maintenance:** discover the Microduck's custom BLE advertisement; connect as a GATT client; discover one custom service and one duplex characteristic; read the API version; subscribe; send an application-layer PIN; then exchange newline-delimited JSON-RPC 2.0. This path provisions Wi-Fi and exposes status, update, and limited configuration. It deliberately refuses motor control and high-rate telemetry. The client code is written against `btleplug` for CoreBluetooth, BlueZ, and WinRT, so all three desktop OS families have an API path. However, Microduck's secure pairing configuration currently hangs on macOS, and released/default `btd` therefore leaves pairing and link encryption **off**. BLE is implemented and hardware-proven on a Mac, but it is explicitly not safe to ship in its current default configuration. [Microduck GATT contract](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/btd/src/gatt.rs#L1-L39), [desktop client contract](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duckctl/src/main.rs#L1-L30), [current pairing blocker](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/btd/src/main.rs#L33-L48)
2. **Wi-Fi/LAN control:** obtain the Microduck's IPv4 address from its BLE advertisement, fetch its console on `http://<address>:8080`, connect to its in-process signalling WebSocket on `ws://<address>:8443`, establish a WebRTC PeerConnection, and exchange the same JSON-RPC/NDJSON API on the reliable, ordered `control` data channel. This is the path that permits movement, posture, sound, and telemetry. The LAN WebRTC path works on Microduck hardware and in a browser. It is reachable from Windows, macOS, and Linux through standard networking/WebRTC implementations, but the repository has no native Itchy Duck desktop client yet. The current robot-side LAN endpoint has no authorization: anyone who can reach it can drive the robot and view its camera. [working hardware status](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/remote-webrtc.md#L1-L40), [console and ports](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/webrtc-console.md#L36-L51), [LAN authorization state](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/remote-webrtc.md#L217-L229)

Therefore, the only implemented full journey is **BLE discovery/provisioning → advertised IPv4 address → LAN WebRTC control**. BLE alone cannot control a Microduck, and Wi-Fi alone has no reliable first-contact discovery or provisioning mechanism in the Microduck source.

## What protocol is actually present

| Candidate | Repository finding | Status for the Bridge |
|---|---|---|
| Bluetooth Low Energy | Yes. Custom GATT service `6f5d2a10-3b47-4c8e-9a1f-2d7e8c4b6019`; one read/write/notify characteristic `6f5d2a11-3b47-4c8e-9a1f-2d7e8c4b6019`. | Implemented bootstrap/maintenance path. |
| Bluetooth Classic / RFCOMM | No application-control service or RFCOMM protocol appears in the Microduck transport design. The robot-side control service is explicitly BLE GATT; gamepad Bluetooth is a separate input path. | Not a supported Bridge path. |
| Application protocol | JSON-RPC 2.0, one JSON object per line (NDJSON), shared across Unix sockets, BLE, and WebRTC. | The stable semantic layer above transport. |
| BLE framing | Requests and notifications are newline-delimited and chunked. `duckctl` uses acknowledged writes and conservative 20-byte chunks because `btleplug` does not expose negotiated MTU. | Required by a BLE adapter. |
| Network discovery | No independent Wi-Fi discovery protocol is shipped. The implemented handoff is the four-byte IPv4 address in BLE manufacturer data under company ID `0xFFFF`; the source calls mDNS on the image unreliable. | First contact still depends on BLE or a manually supplied address. |
| HTTP | `mediad` serves the browser console on TCP 8080. | UI/bootstrap for LAN control, not the robot RPC itself. |
| WebSocket | TCP 8443 carries `webrtcsink`'s JSON signalling protocol. | Required to negotiate the WebRTC session; not a direct robot-control WebSocket. |
| WebRTC | One PeerConnection; the implemented reliable ordered `control` data channel carries JSON-RPC. Video is bundled alongside it. | Implemented full-control path on a LAN. |
| Direct control WebSocket | Described for server-side agents but explicitly deferred. | Not shipping. |
| SSH | The architecture documents a human/developer SSH path to on-robot `robotctl`, which then talks to Unix sockets. It is not a discoverable remote API adapter, and no Bridge credential/session contract exists for it. | Operational/admin fallback, not a supported Bridge transport today. |
| Internet relay | Designed as an outbound robot relay that proxies the same signalling protocol through an authenticated rendezvous service with STUN/TURN as needed. No relay is implemented in this source snapshot. | Hypothesis/future path, not shipping. |

Sources: [service topology and transports](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/architecture.md#L22-L46), [shared JSON-RPC control plane](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/architecture.md#L185-L197), [BLE UUIDs](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/btd/src/gatt.rs#L25-L39), [BLE framing](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duckctl/src/main.rs#L1449-L1469), [address advertisement](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/btd/src/adv.rs#L1-L64), [WebRTC control protocol](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/remote-webrtc.md#L272-L322), [direct WebSocket deferred](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/remote-webrtc.md#L493-L507).

## Path A: BLE bootstrap and maintenance

### End-to-end sequence

1. Start an unfiltered LE scan. Prefer candidates advertising the Microduck service UUID; names or a stored platform peripheral identifier are weaker hints. The only authoritative identity check is discovering the expected characteristic after connecting. Microduck's own Mac measurements found that a service-UUID scan filter can miss a bonded peripheral whose advertisement temporarily contains no service list. [measured discovery behavior](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/app-path-design.md#L277-L299)
2. Read the advertisement's four-byte manufacturer payload to learn the current IPv4 address without connecting. `0.0.0.0` means the field exists but no address is assigned; absence means an older release or a non-Microduck candidate. `0xFFFF` is a testing identifier and is not unique, so it cannot establish identity by itself. [advertisement wire contract](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/btd/src/adv.rs#L26-L75), [Bluetooth SIG assigned numbers](https://www.bluetooth.com/specifications/assigned-numbers/)
3. Connect, perform service discovery, and find the custom RPC characteristic. [reference client sequence](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duckctl/src/main.rs#L1173-L1196)
4. Read the characteristic's API-version byte. In the intended secure configuration, this acknowledged read requires encryption and triggers OS pairing/bonding. The robot advertises continuously rather than opening a physical pairing window. Pairing is Bluetooth LE “Just Works” (`NoInputNoOutput`), so the bond is encrypted but not authenticated. [pairing design](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/btd/src/pairing.rs#L1-L64)
5. Subscribe to notifications before writing. Send `system.authenticate` with the six-digit application PIN, then exchange chunked JSON-RPC lines. Three bad PIN attempts close the session. The factory PIN is public `000000`; it proves only physical presence until manufacturing provisions a per-robot secret. [authentication sequence](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duckctl/src/main.rs#L1198-L1269), [PIN threat model](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/btd/src/pairing.rs#L19-L38)
6. Use the BLE-permitted subset: Wi-Fi status/scan/connect/forget; robot health; system identity/name/services/reboot; gamepad status/pair/forget; and update check/status/log/apply/rollback/select. Motor commands, sound, high-rate state, depth/pad streams, factory reset, PIN read/write, shutdown, and raw/internal operations are refused. [exhaustive BLE permission table](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/btd/src/route.rs#L72-L256)

### Current security blocker

The intended steps 4–5 do not describe the default executable today. `--require-pairing` is off by default because, on the tested Mac, CoreBluetooth sends the protected read, BlueZ rejects it for insufficient encryption, and the operation hangs without a pairing prompt or error. With pairing disabled, the PIN and Wi-Fi passphrase cross the BLE link unencrypted and any nearby peer can invoke any BLE-permitted method. The Microduck source calls encryption the blocker before hardware can be handed to users. [measured failure and insecure default](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/app-path-design.md#L462-L495), [remaining blocker](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/app-path-design.md#L608-L617)

This means:

- **Shipping capability:** none yet for secrets over BLE.
- **Development capability:** discovery, connection, GATT, application PIN, Wi-Fi provisioning, and the restricted RPC surface work end to end on Microduck hardware with a Mac client, with the explicit confidentiality failure above. [hardware proof](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/app-path-design.md#L530-L547)
- **Unknown:** whether the secure-path failure is a missing bond, a BlueZ/CoreBluetooth interaction, or another pairing-state issue; Windows and Linux physical-client runs are not recorded in the repository.

## Path B: LAN WebRTC control over Wi-Fi

### End-to-end sequence

1. Ensure the Microduck has joined Wi-Fi through BLE `net.connect`. `configd` asks NetworkManager to scan/join and lets NetworkManager persist and auto-reconnect the profile. Hidden SSIDs and 802.1X networks are unsupported by the current API. [provisioning behavior and limitations](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/app-path-design.md#L75-L133)
2. Learn the IPv4 address from the BLE advertisement. This is the implemented discovery mechanism; `duckctl ip/open` uses advertisement-first and a connected `net.status` fallback because mDNS is unreliable and cloned board hostnames can collide. [implemented handoff](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/webrtc-console.md#L118-L199)
3. Connect directly to the address. The console is HTTP on 8080 and the `webrtcsink` signalling WebSocket is on 8443, both bound for LAN access. [server layout](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/webrtc-console.md#L82-L106)
4. Speak `gst-plugins-rs`'s JSON signalling protocol (`list`, `startSession`, `peer` SDP/ICE messages) to establish the PeerConnection and receive the `control` data channel. [signalling wire messages](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/remote-webrtc.md#L390-L404)
5. Send one JSON-RPC object per data-channel message/line. The implemented channel is reliable and ordered. WebRTC data channels standardize SCTP over DTLS over ICE/UDP, providing confidentiality, integrity, source authentication of the transport, and reliable or partially reliable ordered/unordered modes. [IETF RFC 8831](https://www.rfc-editor.org/rfc/rfc8831.html)
6. Use the WebRTC-permitted subset. It includes movement, head/look/pose/mouth, behaviors and sounds, health/mode/state subscription, joint enable/init/relax/stop/shutdown, depth and pad streams, read-only update data, system status/name/reboot, and read-only Wi-Fi data. It refuses Wi-Fi connect/forget, update mutations, pairing-PIN operations, mode changes, gamepad pairing, pin/reset-to-golden, and internal updater queries. [exhaustive WebRTC permission table](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/mediad/src/route.rs#L47-L190)

### Current security and operational limits

- The local signalling endpoint has **no robot-side authorization**. Any peer that reaches it may control the robot and see its camera. The factory PIN is not checked on WebRTC. This is documented as acceptable for a bench, not a home. [Microduck authorization decision](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/remote-webrtc.md#L217-L257)
- HTTP 8080 and WebSocket 8443 are plaintext signalling/UI transports. The WebRTC media and data transport itself is DTLS/SRTP protected after negotiation, but a native Bridge must still treat unauthenticated signalling and peer selection as a security boundary.
- The Microduck currently implements only one `control` channel. The planned unreliable/unordered `teleop` channel is deferred, so high-rate driving shares reliable ordered delivery and can suffer head-of-line blocking on loss. [implemented/deferred channels](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/remote-webrtc.md#L155-L170), [control-channel trade-off](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/remote-webrtc.md#L324-L359)
- LAN clients require IP reachability to TCP 8080/8443 and the negotiated ICE/UDP path. Guest Wi-Fi/client isolation, host firewalls, VLAN policy, or routing can break an otherwise correct implementation.
- Internet reachability is not inherited from Wi-Fi. A remote path needs authenticated rendezvous/signalling, STUN, and TURN relay fallback; WebRTC standards require ICE and TURN support for relevant NAT/firewall cases. The Microduck relay/rendezvous design and TURN service are not implemented here. [Microduck infrastructure boundary](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/architecture.md#L430-L441), [IETF WebRTC transports](https://www.rfc-editor.org/rfc/rfc8835.html)

## Desktop OS support matrix

“Supported” below means the OS exposes the necessary public APIs. It does not mean the Microduck repository records a physical end-to-end run on that OS.

| OS | BLE discovery, pair, GATT | LAN WebRTC/network | Permissions and packaging constraints | Microduck evidence |
|---|---|---|---|---|
| **Windows 10/11** | WinRT exposes BLE advertisement and peripheral watchers, `BluetoothLEDevice`, GATT service/characteristic discovery, read/write, and notifications. `FromIdAsync` must run on a UI thread because it may prompt for consent; creating the Windows object is not itself a guaranteed connection, and GATT operations can take a variable, non-cancellable time. Pairing can be initiated through Windows enumeration pairing APIs or by a protected GATT access. | Standard Windows networking/WebRTC implementations can reach HTTP/WS and ICE/UDP. An ordinary unpackaged desktop process uses Winsock without AppContainer network isolation. | A packaged Windows app using WinRT GATT declares `DeviceCapability Name="bluetooth"`. An AppContainer/package that accesses a home/work LAN declares `privateNetworkClientServer`; Microsoft documents that it grants inbound and outbound home/work-network access but not Internet access. Windows Defender Firewall permits outbound traffic by default unless policy blocks it; inbound/listening Bridge surfaces require their own firewall treatment. | Client backend is named WinRT in `duckctl`; no Windows hardware run is recorded. Secure BLE remains unproven independently of the OS API. |
| **macOS** | CoreBluetooth's central role scans, discovers, connects, discovers services/characteristics, reads/writes, and subscribes. The OS owns pairing UI/state; Microduck deliberately uses an encrypted characteristic access to trigger bonding rather than a custom passkey UI. Do not depend only on a service-filtered scan for this Microduck release; use an unfiltered scan and post-connect UUID validation. | Core networking and WebRTC implementations can reach the LAN path. Since macOS 15, local-network privacy blocks local operations until the user allows them. | Include `NSBluetoothAlwaysUsageDescription`. A sandboxed app needs `com.apple.security.device.bluetooth`; a sandboxed LAN client needs `com.apple.security.network.client`, and a listening Bridge helper also needs `com.apple.security.network.server`. Include `NSLocalNetworkUsageDescription` for direct unicast or multicast local access. Apple recommends Apple-issued code signing so local-network permission tracks the app reliably. | The unencrypted BLE development path and LAN WebRTC browser path were hardware-proven from a Mac. The secure BLE read currently hangs and is the release blocker. |
| **Linux** | BlueZ's system D-Bus API provides LE discovery/filtering, `Device1.Connect`/`Pair`, service-resolution state, manufacturer data, and GATT `ReadValue`, `WriteValue`, and notifications. Pairing normally uses the desktop's default BlueZ agent; an application-specific agent is generally only needed for a pairing wizard. | Native Linux sockets/WebRTC implementations can reach HTTP/WS and ICE/UDP with ordinary user networking rights. | A native process needs access to the system BlueZ D-Bus service and whatever authorization policy the distribution applies; BlueZ methods can return `NotAuthorized`. A Flatpak has neither network nor system-D-Bus access by default, so it needs `--share=network` plus narrowly scoped BlueZ bus permission; there is no Bluetooth portal documented by Flatpak that substitutes for BlueZ GATT access. | Client backend is named BlueZ in `duckctl`; no Linux desktop-to-Microduck hardware run is recorded. Adapter/agent/distribution policy remains hardware and packaging dependent. |

Primary platform sources:

- Windows: [Microsoft GATT client guide](https://learn.microsoft.com/en-us/windows/apps/develop/devices-sensors/gatt-client), [Bluetooth developer FAQ](https://learn.microsoft.com/en-us/windows/uwp/devices-sensors/bluetooth-dev-faq), [Win32 Bluetooth guidance](https://learn.microsoft.com/en-us/windows/win32/bluetooth/about-bluetooth), [app capabilities](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/app-capability-declarations), [Windows Firewall default outbound policy](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure).
- Apple: [Core Bluetooth](https://developer.apple.com/documentation/corebluetooth), [transferring data as a central](https://developer.apple.com/documentation/corebluetooth/transferring-data-between-bluetooth-low-energy-devices), [`NSBluetoothAlwaysUsageDescription`](https://developer.apple.com/documentation/bundleresources/information-property-list/nsbluetoothalwaysusagedescription), [Bluetooth sandbox entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.device.bluetooth), [macOS local-network privacy](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy), [macOS App Sandbox](https://developer.apple.com/documentation/security/app-sandbox).
- Linux: [BlueZ Adapter API](https://bluez.readthedocs.io/en/latest/adapter-api/), [BlueZ Device API](https://bluez.readthedocs.io/en/latest/device-api/), [BlueZ GATT API](https://bluez.readthedocs.io/en/latest/gatt-api/), [BlueZ Agent API](https://bluez.readthedocs.io/en/latest/agent-api/), [Flatpak sandbox permissions](https://docs.flatpak.org/en/latest/sandbox-permissions.html).

## Shipping capabilities, hypotheses, and unknowns

### Implemented and hardware-proven upstream

- Mac discovers and connects to a Microduck over BLE, exchanges chunked JSON-RPC, authenticates at the application layer, reads status, scans/provisions Wi-Fi, and receives the advertised IPv4 address.
- Microduck serves a LAN browser console and `gst-plugins-rs` signalling; a browser receives hardware-encoded video plus the `control` data channel; movement/control RPCs are routed to robot services.
- The intended user journey is sequential: BLE provisions and finds; WebRTC controls.

### Implemented but not safe to ship

- BLE is unencrypted and unpaired by default. Until secure bonding works and becomes the default, Wi-Fi credentials and the PIN are exposed to nearby observers/peers.
- LAN WebRTC is unauthenticated at the robot. Network reachability currently equals authority to control and view the camera.

### Feasible from supported OS APIs but not proven on Microduck hardware

- Windows WinRT and Linux BlueZ can implement the same BLE central/GATT sequence.
- Native Windows, macOS, and Linux clients can implement the documented WebSocket signalling plus WebRTC data-channel sequence.
- A native Bridge can preserve one transport-neutral JSON-RPC capability layer while using distinct BLE and WebRTC permission tables; exact library/runtime choices remain open.

### Not shipping or not established

- Bluetooth Classic/RFCOMM control.
- Wi-Fi-only first-contact discovery; Bonjour/mDNS/DNS-SD is not the implemented path.
- A direct JSON-RPC WebSocket control endpoint.
- Internet rendezvous/relay, account binding, OAuth, STUN/TURN deployment, and remote authorization.
- Secure BLE behavior on macOS, or any physical BLE run from Windows or Linux.
- Behavior across specific Bluetooth chipsets, corporate Bluetooth policy, Linux distribution D-Bus/polkit policy, Windows AppContainer/MSIX choice, macOS sandbox/helper layout, VLANs, guest-network isolation, and host firewalls.

## Decision-relevant conclusions

1. Treat BLE and Wi-Fi as a **handoff**, not equivalent adapters: BLE supplies first contact, Wi-Fi provisioning, address discovery, status, and maintenance; WebRTC supplies actual robot control.
2. The Bridge can target public desktop APIs on every OS, but only macOS has upstream Microduck hardware evidence, and that evidence exposes a secure-pairing blocker rather than proving a shippable BLE path.
3. The common application protocol is JSON-RPC/NDJSON, but transport permissions differ by design. A Bridge must not assume that a method accepted on WebRTC is accepted on BLE or vice versa.
4. Do not treat the BLE manufacturer field, robot name, hostname, or bare IPv4 address as identity. `0xFFFF` is non-unique, names can collide, addresses change, and the current LAN endpoint has no authentication.
5. No OS-specific workaround removes the two upstream security gaps: secure BLE bonding must work, and LAN/remote authorization must be defined, before an end-user Bridge can safely rely on these paths.
