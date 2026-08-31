# Extension-to-bridge threat model

Research date: 2026-08-30 to 2026-08-31

Decision ticket: [Threat-model the extension-to-bridge trust boundary](https://github.com/rubixhacker/itchy-duck/issues/6)

## Scope and conclusion

This note asks what must protect a physical Microduck when an **unsandboxed** TurboWarp extension talks to the local Itchy Duck Bridge. It does not select the bridge protocol, packaging system, or complete architecture.

The standing rules—explicit origin approval, a local token, pairing confirmation, and a loopback-only listener—are necessary but not sufficient. In particular:

- TurboWarp runs an unsandboxed extension as a `<script>` in the editor's main window, with access to Scratch internals and the full project. TurboWarp's `Scratch.canFetch` convention is not technically enforced for unsandboxed code. A second malicious unsandboxed extension in that page therefore shares the first extension's JavaScript trust domain and can use or steal any reusable token exposed there. ([TurboWarp unsandboxed-extension documentation](https://docs.turbowarp.org/development/extensions/unsandboxed))
- A loopback address limits network routing; it does not identify the web origin or the local process using the service. The emerging Local Network Access model explicitly describes malicious sites attacking localhost as a remaining concern, but it is a draft and cannot be treated as a portable bridge control. ([W3C Local Network Access draft, introduction and address spaces](https://wicg.github.io/local-network-access/))
- OS controls change the reachable surface but do not create one portable browser-to-process identity. Windows packaged apps block loopback IPC by default unless package capabilities/rules or a development exemption are configured, while host firewalls filter by app/address/port rather than web origin. ([Microsoft packaged-app loopback guidance](https://learn.microsoft.com/en-us/windows/uwp/communication/interprocess-communication#loopback), [Windows Firewall overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/), [Apple firewall security](https://support.apple.com/guide/security/firewall-security-seca0e83763f/web))
- Pairing proves or confirms a Microduck relationship; it does not constrain what an already authorized Scratch project can command, how fast it can command it, or how long authority lasts.
- The robot's own safety boundary must remain authoritative. Pollen Robotics specifies intent-level remote commands, a deadman/heartbeat, and local preemption; current design notes also say per-joint limits and rate limits remain incomplete/deferred. ([Microduck architecture at `590b986`](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/architecture.md#6-safety-and-authority), [current `robotd` open/deferred work](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/robotd-design.md#8-deferred-deliberately))

Accordingly, the bridge needs layered request-origin checks, narrowly scoped and revocable capabilities, hostile-client protocol limits, explicit media controls, an authenticated update path, privacy-preserving logs, and end-to-end motion safety. Browser CORS/LNA behavior and a single long-lived bearer token must not be the primary authorization boundary.

## Assets, actors, and trust boundaries

### Assets

1. People, pets, property, and the Microduck's motors/mechanics.
2. Authority to discover, pair, connect, move, stop, configure, update, or select a Microduck.
3. Bridge authentication material, pairing material, Wi-Fi credentials, and transport/session keys.
4. Robot camera, microphone, sensor data, and any derived recordings.
5. Project content, named-duck mappings, hardware identifiers, command history, and diagnostic logs.
6. Integrity and availability of the extension, bridge, transport adapters, updater, and robot software.

### Actors

- the person operating TurboWarp and physically supervising the Microduck;
- the Scratch project (untrusted program input even when its author is known);
- the Itchy Duck extension (privileged, unsandboxed web code);
- other extensions/scripts in the same TurboWarp page (potentially malicious or compromised);
- arbitrary remote web origins visited in the browser;
- other processes and users on the same computer;
- the Itchy Duck Bridge and its updater;
- transport peers and nearby Bluetooth/Wi-Fi attackers;
- the intended Microduck and its safety/update services;
- release infrastructure and maintainers.

### Trust boundaries

```text
remote web / project author
        | browser origin and TurboWarp extension loading
        v
TurboWarp page + all unsandboxed extensions + Scratch project
        | HTTP/WebSocket over loopback; Origin/Host/token/capability boundary
        v
Itchy Duck Bridge (desktop user context)
        | Bluetooth or Wi-Fi authentication, pairing, encryption
        v
Microduck transport service
        | robot API authorization and safety arbitration
        v
robotd safety layer -> motors

release publisher -> extension/bridge updater -> installed executable/code
camera/mic -> robot media service -> bridge/page -> user-visible output or storage
```

The Scratch project and the unsandboxed extension are not separate browser security principals. Likewise, TCP loopback and the local OS user are different boundaries: loopback excludes remote interfaces, but by itself does not distinguish local callers.

## Required threats and controls

Each subsection separates **Platform/source facts**, **Inferred risk**, **Required mitigation**, and **Open decisions**. “Required” is a threat-model conclusion for Itchy Duck, not a claim that a cited specification mandates this particular product design.

### 1. Malicious web origins and localhost request forgery

**Platform/source facts.** The web origin is the scheme/host/port security principal; an `Origin` request header identifies the origin that caused a browser request when the API includes it. The same-origin policy restricts reading across origins, but web content is still allowed to send some cross-origin requests in constrained formats. ([RFC 6454 §§3.1, 3.4.2, 7](https://www.rfc-editor.org/rfc/rfc6454.html)) Fetch defines CORS as an opt-in response-sharing protocol and preflights requests more involved than an HTML form can issue; that means CORS is not a general guarantee that a cross-origin request was never sent. ([WHATWG Fetch, CORS protocol](https://fetch.spec.whatwg.org/#http-cors-protocol)) Fetch Metadata adds browser-controlled `Sec-Fetch-*` context, including `Sec-Fetch-Site`, but only for potentially trustworthy URLs and with user-agent behavior defined by that specification. ([W3C Fetch Metadata §§2–4](https://www.w3.org/TR/fetch-metadata/))

**Inferred risk.** Any visited site can probe or trigger a permissive localhost endpoint. CORS alone is not authorization: it governs whether script can read a response, while a state-changing “simple” request may already have reached the bridge. An origin approval stored in the extension but not enforced by the bridge can be bypassed by calling the bridge directly.

**Required mitigation.** The bridge must:

- default-deny browser requests unless the exact serialized `Origin` is currently approved; do not use suffix, substring, wildcard, reflected-origin, or broad `null` matching;
- reject absent or `null` origins on browser-facing state-changing routes unless a separately authenticated non-browser client mode is explicitly designed;
- make all state changes non-simple, authenticated requests (for example, a custom authorization header and JSON content type), answer preflight only for exact approved origins/methods/headers, and expose no state-changing `GET` routes;
- check `Sec-Fetch-Site`/mode as defense in depth where present, but not fail open merely because a browser omits them;
- never authorize from `Referer`, CORS response headers, or the ability to reach loopback;
- bind authorization to operation class and named/selected duck, not just to “the origin may use the bridge”; and
- bound request body size, JSON depth, rate, concurrency, queues, and operation duration before invoking a transport.

**Open decisions.** Enumerate the exact TurboWarp web, desktop, packaged-project, and development origins. Current TurboWarp Desktop source registers `tw-editor` as a standard, secure, fetch-capable scheme and loads the editor at `tw-editor://./gui/gui.html`; the exact `Origin` header emitted by every supported packaged build still needs a runtime test. ([TurboWarp Desktop protocol registration at `62817d5`](https://github.com/TurboWarp/desktop/blob/62817d5431c0e25ccdcd2ce2c1345d2691482bab/src-main/protocols.js#L25-L31), [editor URL at `62817d5`](https://github.com/TurboWarp/desktop/blob/62817d5431c0e25ccdcd2ce2c1345d2691482bab/src-main/windows/editor.js#L575)) If a supported desktop mode produces an opaque/`null` origin, it needs a distinct authenticated bootstrap—not a global `Origin: null` exception. Decide whether direct non-browser clients are in v1; their lack of browser `Origin` must not weaken the browser path.

### 2. DNS rebinding and authority confusion

**Platform/source facts.** An HTTP request's `Host`/`:authority` carries the target host and port and is security-critical routing data. ([RFC 9110 §7.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-7.2)) Secure Contexts treats literal `127.0.0.0/8` and `::1` as potentially trustworthy, while `localhost` is trustworthy only when the user agent follows special localhost resolution rules. ([W3C Secure Contexts §§3.1, 5.2](https://www.w3.org/TR/secure-contexts/#is-origin-trustworthy)) RFC 8252's loopback pattern, while written for OAuth native-app redirects rather than bridge APIs, deliberately uses loopback IP literals and notes that another local app can intercept loopback traffic. ([RFC 8252 §§7.3, 8.1, 8.3](https://www.rfc-editor.org/rfc/rfc8252.html))

**Inferred risk.** An attacker-controlled hostname can resolve to a loopback address after the browser has assigned the attacker's origin. A bridge that trusts the destination IP, `localhost`, or a loose Host suffix can then mistake an attacker-origin request for its own UI. Dual-stack or wildcard binding can also expose an interface that the implementation did not intend.

**Required mitigation.** Bind explicitly to loopback on each supported address family, never `0.0.0.0`/`::`; reject any accepted socket whose local or peer address is not loopback; have the extension connect to an IP-literal or otherwise fixed bridge authority; and enforce an exact Host/authority allowlist including the actual port. Apply the exact Origin check independently—Host and Origin answer different questions. Do not follow bridge-side redirects to caller-supplied hosts or let request data select an outbound URL.

**Open decisions.** Fixed versus OS-assigned port; IPv4-only versus independently bound IPv4 and IPv6; and how a discovered ephemeral port is authenticated. Random port selection reduces accidental collision and probing but is not a substitute for authorization.

### 3. Cross-site WebSocket abuse

**Platform/source facts.** Browser WebSocket handshakes include `Origin` specifically so servers can reject unauthorized cross-origin use; non-browser clients can send a misleading Origin, so Origin is not client authentication. ([RFC 6455 §§4.1, 10.2](https://www.rfc-editor.org/rfc/rfc6455.html)) The browser WebSocket constructor accepts a URL and optional subprotocols, not general application-defined request headers; RFC 6455 does provide application subprotocol negotiation, but does not turn a subprotocol value into a secret channel. ([WHATWG WebSockets, `WebSocket` interface](https://websockets.spec.whatwg.org/#the-websocket-interface))

**Inferred risk.** A malicious page can open a localhost WebSocket if the bridge accepts every Origin. Once connected, it can flood queues, hold scarce transport resources, or issue commands if authentication is absent or delayed. Putting the local token in the WebSocket URL exposes it to URL handling and logs. Merely checking the first message after allocating a fully privileged connection leaves an avoidable denial-of-service surface.

**Required mitigation.** Validate exact Origin and Host during the opening handshake, authenticate before accepting any command or subscribing to telemetry, never put a bearer token in the URL, negotiate only a fixed protocol version, and close on unexpected message type/size/order. Give each connection bounded queues, subscriptions, rate, and lifetime; commands need sequence/deadline semantics so stale movement is discarded, and disconnect must revoke the connection's capabilities and trigger the safe-stop path.

**Open decisions.** Whether v1 needs WebSockets at all; if it does, how the browser obtains a short-lived, single-use, origin-scoped connection capability without placing it in a URL. An authenticated HTTP exchange that mints such a capability is one option, not a selected architecture.

### 4. Token theft, replay, and confused authority

**Platform/source facts.** A bearer token can be used by anyone possessing it; RFC 6750 recommends short lifetimes and audience/scope restriction and says bearer tokens should not be passed in page URLs because histories, servers, and other software may log them. ([RFC 6750 §§1.2, 5.1–5.3](https://www.rfc-editor.org/rfc/rfc6750.html)) TurboWarp states that unsandboxed extensions share the main page and that its permissioned network APIs are a convention without runtime enforcement. ([TurboWarp unsandboxed-extension documentation](https://docs.turbowarp.org/development/extensions/unsandboxed))

**Inferred risk.** A reusable master token in extension source, project data, `localStorage`, command-line arguments, URL/query strings, or a page-global object is available to same-page malicious code and may persist after approval. Token possession could silently outlive the approved project, origin, pairing, or selected duck. Pairing confirmation does not prevent replay against an already paired Microduck.

**Required mitigation.** Never embed the bridge master secret in extension code/project files or put a token in URLs. Store any persistent secret in bridge-owned OS-protected storage, redact it everywhere, rotate it on reset/re-pair/compromise, and make revocation immediate. What reaches the page should be short-lived, least-privilege capability material bound to the approved exact origin, bridge instance, operation set, named duck(s), and expiry; dangerous/configuration operations require distinct authority. Compare secrets without timing-sensitive early exit, throttle failures, and invalidate capabilities on bridge restart, approval revocation, or disconnect. Commands that can remain queued need nonce/sequence/deadline handling.

**Open decisions.** Whether same-page malicious unsandboxed extensions are accepted as equivalent to compromise of the approved extension or must be isolated. If isolation is required, a reusable JS-visible token cannot provide it; the product needs a brokered/user-mediated capability mechanism or a sandboxed split. Also decide capability lifetime and whether each loaded project receives fresh authority; TurboWarp project identity must not be assumed trustworthy without a source-backed identity mechanism.

### 5. Compromised Scratch projects or extensions

**Platform/source facts.** Unsandboxed extensions can inspect the VM, variables, targets, and project state. ([TurboWarp sandbox comparison](https://docs.turbowarp.org/development/extensions/sandbox), [unsandboxed block utility](https://docs.turbowarp.org/development/extensions/unsandboxed#the-block-utility-object)) TurboWarp has previously fixed a desktop vulnerability where merely opening a malicious project or custom extension could read and upload files; that advisory is historical and patched in Desktop 1.8.0, but it demonstrates that projects/extensions are adversarial inputs rather than passive documents. ([TurboWarp advisory GHSA-wg4p-vj7h-q82q](https://github.com/TurboWarp/desktop/security/advisories/GHSA-wg4p-vj7h-q82q))

**Inferred risk.** A project can call every exposed block with hostile values, tight loops, unexpected ordering, and multiple targets. A compromised extension can bypass its own UI/approval code, steal page-visible credentials, call undocumented bridge routes, and exfiltrate telemetry. A friendly block palette is not a security boundary.

**Required mitigation.** Treat every bridge message as hostile even after token validation. Publish a small, versioned, schema-validated capability API—not raw Bluetooth packets, shell/file operations, arbitrary URLs, arbitrary robot JSON-RPC, raw joint writes, configuration, or updater control. Enforce numeric ranges, finite values, enum allowlists, target authorization, idempotency where appropriate, and explicit separation between read, ordinary motion, advanced motion, media, configuration, pairing, and update capabilities. Do not persist authority in an `.sb3`. Provide visible bridge-side current-origin/project activity and one-action revocation/stop independent of the Scratch stage.

**Open decisions.** Which advanced blocks are safe enough for v1; whether a new project/load requires re-approval; and whether extension distribution is gallery-reviewed, bundled, or custom-loaded. No trustworthy project identity or signing scheme has yet been established in this repository.

### 6. Local-process and local-user boundaries

**Platform/source facts.** Loopback identifies traffic local to the host, not a user or executable. RFC 8252 explicitly observes that a different native app on the same device may intercept a loopback listener. ([RFC 8252 §§7.3, 8.1](https://www.rfc-editor.org/rfc/rfc8252.html)) Windows packaged applications block loopback IPC by default and require explicit package capabilities/rules; connecting a packaged app to an unpackaged local service may require a development/sideload exemption, so Windows distribution identity affects whether the path works at all. ([Microsoft packaged-app loopback guidance](https://learn.microsoft.com/en-us/windows/uwp/communication/interprocess-communication#loopback)) Host firewalls can constrain apps, addresses, and ports, but their documented controls do not authenticate a requesting web origin. ([Windows Firewall overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/), [Apple firewall security](https://support.apple.com/guide/security/firewall-security-seca0e83763f/web)) The Microduck design separately uses filesystem socket permissions and mutating-call authorization because “who may connect” and “who may change state” are different layers. ([Microduck app-path authorization design at `590b986`](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/app-path-design.md#4-authorisation-two-layers-kept-apart))

**Inferred risk.** Any local process able to reach the port can probe it; any process that obtains the token can exercise its authority. Another OS account may be able to connect even if it cannot read a user-private token. Malware in the same user account can usually read that user's files/process environment and should be treated as a much stronger compromise than a remote website.

**Required mitigation.** Run unprivileged and per-user, keep secrets/config/logs user-private, do not accept administrator/root requirements for routine control, do not inherit secrets through broadly visible arguments or environment, and ensure only one bridge instance owns a user's authorization state. Store persistent bridge secrets in the platform credential facility—macOS Keychain, Windows Credential Locker, or a Linux Secret Service implementation—with a user-private, least-privilege file fallback only when no facility is available. ([Apple Keychain Services](https://developer.apple.com/documentation/security/keychain-services), [Microsoft Credential Locker](https://learn.microsoft.com/en-us/windows/apps/develop/security/credential-locker), [freedesktop.org Secret Service API](https://specifications.freedesktop.org/secret-service/latest-single/)) Continue to authenticate every TCP request. Do not disable the host firewall or create a network-wide inbound exception; any packaging-specific exception must be limited to the bridge application and loopback path. If cross-user isolation is a requirement, use OS-authenticated IPC/access controls for the native side or an equivalent platform mechanism; loopback TCP plus a shared file token alone is not proof of user identity. Explicitly document the same-user-malware assumption.

**Open decisions.** Whether the threat model promises protection from (a) other OS users, (b) sandboxed applications, or (c) malware running as the same user; whether platform-specific IPC is worth the portability cost; and which Windows packaging identity and loopback rules are supported. These choices change the required secret-storage, firewall installation, and process-isolation design.

### 7. Camera, microphone, and telemetry privacy

**Platform/source facts.** Browser camera and microphone capture are powerful features requiring express user authorization, may remain granted, and must expose capture/access indicators; ending all tracks stops their source. ([W3C Permissions introduction](https://www.w3.org/TR/permissions/#intro), [Media Capture and Streams §§9, 13–16](https://www.w3.org/TR/mediacapture-streams/)) Permissions Policy notes that same/top-level origin components may not receive an additional prompt after the user has trusted that origin. ([W3C Permissions Policy camera/microphone example](https://www.w3.org/TR/permissions-policy/#examples)) Microduck's `mediad` owns the robot camera/audio pipeline and is a remote API front door. ([Microduck architecture at `590b986`](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/architecture.md#1-services))

**Inferred risk.** Because an unsandboxed extension runs in the main page, browser permission is attached to the page/origin rather than to the Itchy Duck extension alone. Co-loaded code may exploit an existing grant. Robot video/audio or rich telemetry can reveal people, speech, interiors, routines, and persistent identifiers even if motor control is safe. Background subscriptions can outlive the Scratch behavior that requested them.

**Required mitigation.** Media must be a separate, default-off capability with explicit user action and a persistent bridge/extension indicator while live. Stop capture/subscriptions on project stop, disconnect, revocation, timeout, or page unload; never auto-resume after reconnect. Do not record, transcribe, upload, or include raw media in logs/support bundles by default. Minimize resolution/rate and expose only the sensor data needed by the block. Browser camera/microphone access on the computer must not be requested merely to consume the robot's remote stream.

**Open decisions.** Whether v1 exposes camera, microphone, speaker, derived perception, or none; where consent and indicators live in web versus desktop modes; retention/export policy; and whether media ever traverses the bridge or terminates through the robot's WebRTC path.

### 8. Extension, bridge, and robot update supply chain

**Platform/source facts.** TurboWarp only allows URL-loaded unsandboxed code from its extension origin or `http://localhost:8000/`, while manually loaded files/source require the user to opt out of the sandbox. ([TurboWarp unsandboxed URL restrictions](https://docs.turbowarp.org/development/extensions/unsandboxed#url-restrictions)) TUF's specification models repository/key compromise and requires defenses against rollback, freeze, mix-and-match, and arbitrary-package attacks; a valid artifact signature alone does not establish freshness. ([The Update Framework specification, threat model](https://theupdateframework.github.io/specification/latest/#threat-model)) Microduck's own updater verifies signed manifests/artifacts, swaps releases, health-gates, and rolls back; its design separately calls out replay/freeze and downgrade handling. ([Microduck updater design at `590b986`](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/updater-design.md), [Microduck architecture update flow](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/architecture.md#3-state-ownership))

**Inferred risk.** Compromise of the hosted extension, bridge build/release account, dependency pipeline, or updater key yields code with physical-control authority. A correctly signed but old vulnerable build can be replayed. Auto-update during movement can remove control or change protocol semantics. Letting the extension trigger/install updates combines untrusted project authority with code-install authority.

**Required mitigation.** Define separate trust roots and versioned compatibility for extension, bridge, and robot software. Bridge installers/updates need authenticated signed metadata and artifact hashes, version/freshness/rollback protection, atomic replacement, recovery to a known-good build, and a test/health gate before commitment. Pin dependencies and preserve provenance/reproducibility evidence. Never let a Scratch project or ordinary motion capability install, select, or downgrade any component. Do not begin an update while the robot is moving; first reach a safe state, and preserve emergency stop/recovery independently of the component being replaced. The bridge must reject incompatible protocol versions clearly rather than guessing.

**Open decisions.** Gallery-reviewed versus bundled/pinned extension delivery; update framework and key custody; automatic versus user-mediated bridge updates; freshness policy when offline; supported rollback window; platform signing/notarization; and whether the bridge ever brokers robot updates. This note does not choose TUF or the Microduck updater design wholesale; their threat properties are requirements/evidence, not an architecture decision.

### 9. Log and diagnostic privacy

**Platform/source facts.** NIST warns that logs can unintentionally capture sensitive information and therefore require confidentiality and integrity protection. ([NIST SP 800-92 §2.3.2](https://doi.org/10.6028/NIST.SP.800-92)) RFC 6750 warns that URL-carried bearer tokens commonly leak through histories and logs. ([RFC 6750 §5.3](https://www.rfc-editor.org/rfc/rfc6750.html#section-5.3))

**Inferred risk.** Debug logs can become a second credential/telemetry database containing tokens, approved origins, project names/content, named-to-physical duck mappings, network addresses, Bluetooth identifiers, commands, locations, speech, images, sensor streams, and failures. A support bundle may silently export it outside the machine.

**Required mitigation.** Use an allowlist log schema. Never log tokens, authorization headers, pairing secrets, Wi-Fi credentials, raw media, project contents, or full sensor payloads. Prefer event class, coarse outcome/reason, bridge/protocol version, and pseudonymous per-install duck reference; redact request bodies by default. Protect logs as user-private, bound size and retention, make verbose tracing temporary and visibly enabled, and let the user preview/redact an explicitly created support export. Record enough safety events to diagnose stop/deadman/limit behavior without recording the sensitive payload itself.

**Open decisions.** Default retention, whether command parameters are ever needed for incident analysis, stable versus rotating duck pseudonyms, crash-report upload policy, and the precise support-bundle schema.

### 10. Physical safety, availability, and hostile timing

**Platform/source facts.** Pollen Robotics assigns final safety authority to `robotd`, requires intent-level rather than raw-motor commands, a deadman/heartbeat, and explicit priority/handoff with local/physical preemption. ([Microduck architecture §6 at `590b986`](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/architecture.md#6-safety-and-authority)) The current implementation/design reports joint clamps, fall-to-limp, and an intent deadman, but also identifies per-joint limits and rate limits as unfinished. ([Microduck roadmap at `590b986`](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/project/roadmap.md#m3-robotd-for-real--done), [`robotd` deferred/open items](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/robotd-design.md#8-deferred-deliberately))

**Inferred risk.** A malicious or buggy project can command maximum values, oscillate rapidly, monopolize authority, queue stale movement during a stall, reconnect and resume unexpectedly, target the wrong named duck, or prevent stop messages from reaching the robot. Editor freezes are specifically more damaging with unsandboxed extensions because infinite loops can freeze the main window. ([TurboWarp unsandboxed responsibilities](https://docs.turbowarp.org/development/extensions/unsandboxed#increased-power-brings-increased-responsibility)) Consequences include falls, pinches/impacts, overheating/wear, property damage, privacy loss, and loss of user control.

**Required mitigation.** Preserve the robot safety layer as final authority and expose only high-level supported intents. Enforce bridge-side finite/range/rate/acceleration/duration limits as additional containment, without claiming they replace robot limits. Every motion command needs a short deadline; late/queued commands are dropped, not replayed. Require heartbeat/deadman across extension–bridge and bridge–robot legs; loss, overload, version mismatch, transport change, page freeze, or auth revocation transitions to a defined safe stop. Stop must have priority over ordinary queues and remain available without the Scratch runtime; local/physical control preempts remote. Reconnection starts stopped and requires renewed control authority. Multi-duck commands must identify authorized named ducks explicitly and fail closed on ambiguity. Fuzz malformed values (`NaN`, infinities, extremes), flood/concurrency, disconnect/reconnect, frozen-client, and wrong-duck scenarios against the simulator before hardware, then verify the real hardware safety journey.

**Open decisions.** Safe-stop posture for each robot state; concrete velocity/acceleration/rate/deadman budgets; physical emergency-stop UX; arbitration among Scratch, gamepad, app, and autonomous behavior; multi-duck atomicity; and which unfinished robot-side limits must land before Itchy Duck may control hardware.

## Attack-to-consequence summary

| Attack | Primary consequence | Required control layers |
|---|---|---|
| Malicious site sends localhost HTTP requests | unauthorized pairing/control/configuration | exact Origin + Host, non-simple authenticated mutations, narrow capability |
| DNS-rebound attacker hostname resolves to loopback | origin/authority confusion | literal/fixed loopback authority, exact Host and Origin, loopback peer checks |
| Cross-site WebSocket opens/floods bridge | unauthorized commands or denial of service | handshake Origin/Host, auth before commands, bounded connections/queues |
| Token leaks from URL, logs, project, storage, or co-extension | replay of all token authority | no URL/project token, short-lived scoped capabilities, rotation/revocation/redaction |
| Malicious project calls blocks in loops/extremes | unsafe motion, wrong target, resource exhaustion | hostile-input validation, capability API, ranges/rates/deadlines, visible revoke/stop |
| Same-host process/user probes bridge | cross-user or malware control | per-user unprivileged service, protected secrets, auth on every call, optional OS IPC |
| Media permission or stream is reused silently | surveillance and sensitive-data disclosure | separate opt-in capability, indicators, auto-stop, no default recording/logging |
| Release account/repository/key is compromised or frozen | persistent privileged code or old vulnerable build | signed fresh metadata, rollback/freeze defense, atomic health-gated recovery, separated update authority |
| Logs/support bundle retain secrets or media | offline credential/privacy breach | allowlist schema, redaction, protected bounded retention, explicit preview/export |
| Client stalls, floods, replays, or disconnects while moving | loss of control, impact/wear | intent-only API, deadlines, heartbeat/deadman, priority stop, local preemption, robot safety |

## Minimum security acceptance gates before physical control

These gates are protocol/behavior requirements, not a complete architecture:

1. A hostile-origin browser test proves HTTP, preflight, WebSocket, `null` Origin, missing Origin, wrong Host, DNS-rebound hostname, and non-loopback-interface attempts cannot mutate or subscribe.
2. A stolen/expired/revoked capability test proves scope, duck, origin, expiry, restart, and replay boundaries; no secret appears in project files, URLs, process arguments, normal logs, crash output, or support bundles.
3. A malicious-project/extension suite proves schema, numeric, rate, concurrency, queue, cancellation, and incompatible-version failures are bounded and fail safe.
4. A local-boundary test proves the listener binds only intended loopback addresses, runs unprivileged per user, protects persistent state, and enforces the documented other-user/same-user threat assumption.
5. A media test proves explicit enablement, visible live indication, stop/revocation/unload behavior, minimal data, and zero default recording/logging.
6. An update test proves signature/hash/freshness/downgrade checks, atomic install, failed-health recovery, safe-state gating, and that project/motion authority cannot invoke installation.
7. Simulator fault scenarios prove wrong-duck, stale/duplicated/reordered commands, flood, frozen page, bridge crash/restart, transport loss, reconnect, and competing-controller behavior; the same deadman, stop, limits, and local-preemption journey is then verified on a physical Microduck.

## Decisions this research intentionally leaves open

- HTTP polling versus WebSocket versus another browser-to-bridge protocol.
- Capability/bootstrap mechanism and lifetime, especially whether same-page malicious extensions are in scope.
- Supported TurboWarp web/desktop/package origins and treatment of opaque origins.
- Fixed/ephemeral port and dual-stack binding/discovery.
- Cross-user isolation and native IPC/platform sandboxing.
- Exact block capability surface, especially media, configuration, advanced motion, and update operations.
- Distribution/update mechanism, trust roots, signing keys, release cadence, and offline freshness behavior.
- Log retention/support export and media retention policy.
- Motion/deadman/rate budgets, arbitration, emergency-stop UX, and robot-side safety prerequisites.

## Primary sources

- TurboWarp: [sandbox model](https://docs.turbowarp.org/development/extensions/sandbox), [unsandboxed extensions and permission conventions](https://docs.turbowarp.org/development/extensions/unsandboxed), and [patched Desktop malicious-project advisory](https://github.com/TurboWarp/desktop/security/advisories/GHSA-wg4p-vj7h-q82q).
- IETF: [RFC 6454, Web Origin](https://www.rfc-editor.org/rfc/rfc6454.html); [RFC 6455, WebSocket](https://www.rfc-editor.org/rfc/rfc6455.html); [RFC 6750, bearer-token use](https://www.rfc-editor.org/rfc/rfc6750.html); [RFC 8252, loopback native-app considerations](https://www.rfc-editor.org/rfc/rfc8252.html); [RFC 9110, HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html).
- W3C/WHATWG community and standards work: [Secure Contexts](https://www.w3.org/TR/secure-contexts/), [Fetch Metadata](https://www.w3.org/TR/fetch-metadata/), [Local Network Access draft](https://wicg.github.io/local-network-access/), [Permissions](https://www.w3.org/TR/permissions/), [Permissions Policy](https://www.w3.org/TR/permissions-policy/), and [Media Capture and Streams](https://www.w3.org/TR/mediacapture-streams/). LNA is explicitly treated above as a draft/defense in depth, not a portable guarantee.
- Browser/platform implementation sources: [WHATWG Fetch](https://fetch.spec.whatwg.org/) and [WHATWG WebSockets](https://websockets.spec.whatwg.org/); TurboWarp Desktop's pinned [`tw-editor` protocol registration](https://github.com/TurboWarp/desktop/blob/62817d5431c0e25ccdcd2ce2c1345d2691482bab/src-main/protocols.js#L25-L31) and [editor URL](https://github.com/TurboWarp/desktop/blob/62817d5431c0e25ccdcd2ce2c1345d2691482bab/src-main/windows/editor.js#L575); [Microsoft packaged-app loopback](https://learn.microsoft.com/en-us/windows/uwp/communication/interprocess-communication#loopback) and [Windows Firewall](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/); [Apple firewall security](https://support.apple.com/guide/security/firewall-security-seca0e83763f/web); [Apple Keychain Services](https://developer.apple.com/documentation/security/keychain-services); [Microsoft Credential Locker](https://learn.microsoft.com/en-us/windows/apps/develop/security/credential-locker); and the [freedesktop.org Secret Service API](https://specifications.freedesktop.org/secret-service/latest-single/).
- Pollen Robotics Microduck source at commit [`590b986`](https://github.com/pollen-robotics/microduck/tree/590b986bd8c0d50ae02cb3ea2f59c463b6828168): [architecture](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/architecture.md), [`robotd` design](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/robotd-design.md), [app-path authorization](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/app-path-design.md), [updater design](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/updater-design.md), and [roadmap/implemented safety summary](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/project/roadmap.md).
- Software update and logging guidance: [The Update Framework specification](https://theupdateframework.github.io/specification/latest/) and [NIST SP 800-92](https://doi.org/10.6028/NIST.SP.800-92).
