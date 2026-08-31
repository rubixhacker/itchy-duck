# Microduck control and telemetry contract inventory

## Executive finding

Microduck has a substantial, typed public control surface, but it is explicitly a **release-internal contract rather than a compatibility-stable SDK**. At the reviewed snapshot, its canonical contract is JSON-RPC 2.0 over newline-delimited JSON, with API version 16 and typed methods for updates, locomotion, skills, local sound, system and network configuration, gamepads, robot state, and an 8×8 time-of-flight (ToF) stream. The same calls are selectively bridged over authenticated BLE and unauthenticated WebRTC data channels. The source explicitly says that an API-version bump promises no compatibility in either direction, and peers are expected to come from one release. Therefore, the method names, units, state meanings, refusal semantics, and safety boundaries are strong evidence for an Itchy Duck specification, while exact request/result shapes should be treated as a pinned upstream snapshot with runtime capability/version checks rather than an assumed permanent ABI.

Two product-relevant cautions dominate the evidence:

1. WebRTC currently exposes camera viewing and motion control without a robot-side authentication gate; upstream calls this suitable for bench/office use, not homes, and warns against direct internet port-forwarding.
2. `robot.stop` is a velocity stop, not an emergency stop and not torque-off. The 500 ms velocity deadman is the automatic stale-command backstop; `robot.relax` cuts joint power and may make the robot collapse.

## Scope and source status

This report answers issue #2 from primary sources only. Code claims are pinned to `pollen-robotics/microduck` commit [`590b986bd8c0d50ae02cb3ea2f59c463b6828168`](https://github.com/pollen-robotics/microduck/commit/590b986bd8c0d50ae02cb3ea2f59c463b6828168), current `main` when rechecked on 2026-08-31. The generated Rust protocol crate is treated as normative for the wire shape; daemon routing and behavior code confirms what each transport and service actually implements. Design documents are used to explain intent and maturity, not to upgrade planned features into implemented ones.

“Stable enough” below does not mean upstream ABI compatibility—upstream disclaims that. It means a fact is implemented, typed, documented, and sufficiently semantic to inform a specification without pretending that its current serialization will never change.

## Canonical wire contract and capability signals

| Fact | Confirmed contract | Specification relevance |
|---|---|---|
| Framing | JSON-RPC 2.0, one JSON object per line (NDJSON), over Unix sockets. Notifications have no `id`; subscriptions continue as notifications on the same connection. [Protocol header](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L1-L30) | Stable semantic and framing reference for a local client. |
| Protocol version | `API_VERSION = 16`. A bump promises no compatibility in either direction. Version skew is reported, not globally refused; an unknown method fails with `METHOD_NOT_FOUND`, and unknown request fields fail with `INVALID_PARAMS`. [Version rules](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L35-L80) [current value and update silence](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L155-L178) | The incompatibility rule is stable enough to require capability/version awareness. Version 16 itself is snapshot data. |
| Handshake | `hello` is the first call. Its result carries `api_version`, the running daemon's semantic version, and the CI source revision (or `null` for a local build). [Hello result](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L2054-L2064) | Strong capability and provenance signal; do not infer full compatibility from version equality alone. |
| Service identity | Daemons publish `/run/<service>/identity.json`; `system.services` reports systemd state plus published build identity, including what executable release is actually running. [Identity paths](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L207-L227) [service result](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L2862-L2904) | Stable diagnostic distinction between installed and actually running software. |
| Model compatibility | `robot.modelApi` returns the model sensor-input/actuator-output API number. [Model API result](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L2665-L2671) | Stable evidence that policy/model compatibility is distinct from IPC compatibility. |
| Local endpoints | Defaults are `/run/updaterd.sock`, `/run/robotd.sock`, `/run/configd.sock`, `/run/padd/pad.sock`, and `/run/tofd/tof.sock`; these are defaults, not fixed daemon requirements, because services accept overrides. [Socket contract](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L180-L205) | Useful defaults, not stable identities. A specification should name services/capabilities rather than freeze paths. |

Every positional joint vector uses a protocol-defined order of 15 joints: five left-leg joints, neck pitch, three head joints, mouth, and five right-leg joints. [Joint order](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L230-L255)

## Command and behavior inventory

### Robot control and skills

The current typed calls support the following public behavior surface. The canonical method list and its continuous/discrete distinctions are in the [protocol method declarations](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L257-L425); typed request variants independently pin the set in the [`Call` enum](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L578-L683).

| Method | Behavior and key contract |
|---|---|
| `robot.move` | Continuous velocity twist notification: forward `vx`, lateral `vy`, and yaw rate `vyaw`, in the trunk frame. |
| `robot.head` | Continuous four-joint head target notification. |
| `robot.look` | Discrete gaze target in trunk-frame metres; robot-side IK returns chosen joints and whether the target was clamped. |
| `robot.pose` | Continuous standing body offsets: height, roll, and pitch. The documented trained range is z −0.025…+0.010 m and roll/pitch ±0.26 rad, but the robot deliberately does not clamp to it; the client must stay in distribution. |
| `robot.mouth` | Continuous mouth opening, clamped by the robot to 0…1. |
| `robot.stop` | Discrete request that zeros velocity. It does not go limp or cut torque. |
| `robot.enable` | Enables/disables policy execution, or atomically toggles robot-owned state. |
| `robot.init` | Powers joints and ramps to the home pose. |
| `robot.relax` | Cuts joint power; the robot can collapse if unsupported. |
| `robot.do` | Runs `ground_pick`, `kick_left`, `kick_right`, `sit_toggle`, or `roulade`; a busy skill is returned as a normal refusal. |
| `robot.sound` | Plays a local voice-bank tag: `alarm`, `greet`, `inquire`, `peck`, `chirp`, `coo`, or held `wheee`. A held `wheee` expires if refresh notifications stop. |
| `robot.theremin` | Starts/stops the ToF theremin if both depth frames and local voice output are available. |
| `robot.chorale` | Opt-in multi-duck singing coordinated through BLE advertisements; disabled by default because it moves the head and mouth. |
| `robot.mode` / `robot.setMode` | Reads or switches between `walk` and `roller`. Switching loads another policy at runtime but does not persist to config. |
| `robot.shutdown` | Sits gracefully and then powers off. |
| `robot.subscribe` | Starts server-decimated `robot.state` notifications; omitted `hz` means every control tick, and bounded publication must not block the loop. |

The coordinate contract is trunk-frame x forward, y left, z up; angles are radians and angular velocities radians/second. The gaze result reports clamping. [Motion and gaze parameters](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L1486-L1549) Sound tags and held behavior are typed in [the sound contract](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L1551-L1597), skills in [the skill enum](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L1669-L1694), and pose/mouth bounds in [their parameter types](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L1696-L1730). Subscription decimation and loaded-policy capability fields are defined in [the subscription contract](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L1751-L1804).

The official operator guide corroborates the high-impact distinctions: `init` moves all joints, `relax` cuts torque and can collapse the robot, while stop only zeros commanded velocity. [Robot control guide](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/robot/cheatsheet.md#L179-L208) The shipped gamepad mapping exercises drive, gaze, pose, enable, skills, mouth/sound, mode switching, and shutdown. [Gamepad behavior map](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/robot/cheatsheet.md#L233-L261)

### Configuration, gamepad, and update commands

The public contract also includes:

- Network: `net.status`, `net.scan`, `net.connect`, and `net.forget`.
- System: `system.info`, `system.services`, `system.setName`, `system.reboot`, pairing-PIN read/write, and transport-owned `system.authenticate`.
- Gamepad: `pad.status`, `pad.pair`, `pad.forget`, and the `pad.input` raw-report subscription.
- Update: check, apply, rollback, golden reset, select, pin, status, installed-list, log, per-run transcript (`show`), and progress subscription.

These methods and their event names are pinned in [the config, pad, and ToF declarations](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L426-L521). Network status distinguishes connected, connecting, disconnected, and unavailable, and reports SSID, signal percentage, addresses, MAC, and interface when known; scans report security and whether a profile is saved. Enterprise and WEP networks can be reported even where the current connect flow cannot support them. [Network result types](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L2681-L2778)

## Telemetry and sensor inventory

### Robot state stream

Each `robot.state` notification contains:

- monotonic seconds since daemon start;
- requested and applied velocity plus `limited_by` safety reasons;
- four head joint values and the policy that drove this tick;
- safety state: fallen, limp, trunk-frame gravity, and actual servo gain;
- achieved control-loop rate and cumulative overruns;
- measured and target values for the 15 protocol-ordered joints;
- relative contact odometry: trunk xyz and yaw;
- optional live theremin and chorale state.

The source explicitly requires state to report refusals/clamps as well as outcomes, so a consumer can distinguish a safety limit from a broken command path. [Robot state and movement fields](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L2553-L2663)

Odometry fuses foot contacts and IMU orientation but has no magnetometer or absolute reference; it is relative to the boot frame and expected to drift. It is suitable for relative motion, not global localization. [Odometry operator note](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/robot/cheatsheet.md#L78-L87)

### Health and hardware telemetry

`robot.health` returns a verdict plus enough measurements to diagnose it:

- `healthy`, optional `degraded`, and displayable reason;
- battery volts and percentage, when known;
- hottest servo name, maximum servo temperature, and mean servo temperature;
- hottest SoC thermal-zone temperature;
- target/achieved loop rate, tick count, missed ticks, and age of the last tick;
- consecutive motor-bus errors and startup failures;
- IMU readiness, cumulative stale blocks, and current consecutive stale run.

Battery and temperature values are explicitly **reported but not judged** by the release health gate; rolling back software cannot charge a battery or cool hardware. Missing measurements remain absent rather than becoming false zeros. [Health contract](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L2335-L2405) [Loop, bus, IMU, motor, and battery fields](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L2407-L2523)

### ToF depth stream and gamepad cadence

`tof.stream` replies with sensor metadata or an unavailable reason, then emits `tof.frame` notifications containing sequence, monotonic microseconds, row-major millimetre distances, and raw per-zone sensor status. The contract preserves the distinction among a valid range, no object in range, and measurement failure. [ToF stream types](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L3180-L3224) The official guide identifies the current sensor as a VL53L5CX or VL53L8CX 8×8 matrix at 15 Hz and says robot control does not depend on `tofd`; monitoring can continue when it is stopped. [ToF guide](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/robot/cheatsheet.md#L456-L496)

`pad.input` emits raw `pad.report` events specifically to reveal cadence gaps that processed 50 Hz intents cannot reveal: `padd` otherwise repeats the last known stick state, which can look fresh after the radio stops delivering. [Pad event rationale](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L476-L491)

The public product page also lists two IMUs, NFC, microphones, speaker, camera, and 8×8 ToF hardware, but labels multiple hardware details provisional. The public wire contract currently exposes body/control IMU health and gravity; it has no head-IMU or NFC call. These hardware bullets are therefore not evidence of a corresponding public software capability. [First-party press kit](https://pollen-robotics.com/microduck/press-kit/)

## Media capabilities and maturity

### Confirmed now

- `mediad` serves the camera through WebRTC and carries a reliable, ordered `control` data channel containing the same JSON-RPC calls as local clients.
- Current hardware evidence is a head camera delivering about 29.3 fps with hardware H.264 constrained-baseline and an established WebRTC video/control session. The remote bridge/rendezvous path is documented as untested. [Current media proof and maturity](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/remote-webrtc.md#L11-L87)
- The configured camera quality ladder is 1080p30, 720p30, 720p15, and 360p30; 720p30 is the only rung the guide marks as measured. A test-camera pattern exists, and bitrate is configurable/adaptive. [Camera guide](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/robot/cheatsheet.md#L133-L155)
- The robot serves its browser console at `http://<robot>:8080/`; that page derives the signalling host from the serving robot and receives the daemon's signalling port and API version. [Console server](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/mediad/src/web.rs#L1-L32) [single HTTP route](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/mediad/src/web.rs#L64-L92)
- Camera runtime statistics—fps, target, geometry, format, frames, driver drops, and WebRTC consumers—are published to `/run/mediad/camera.json`, not exposed as a JSON-RPC call. [Camera status contract](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L3613-L3667)
- Local audio output is implemented through a rendered per-robot WAV voice bank and `aplay`; held `wheee`, synthesized theremin, and chorale share exclusive PCM ownership. [Sound implementation](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/robotd/src/sound.rs#L1-L28) [playback path](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/robotd/src/sound.rs#L87-L104)
- The microphone is optionally used locally for a petting classifier; missing microphone/audio support degrades quietly and is not a control-loop dependency. [Petting/audio startup](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/robotd/src/main.rs#L1256-L1289)

### Inference, not a confirmed current capability

Remote audio should **not** be specified as implemented. The design target names video, audio, control, and teleoperation, but says the first version opens only the `control` channel; current hardware proof names video and control, and the implemented media pipeline is camera/test video plus raw-frame and `control` branches. [Design target versus first slice](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/remote-webrtc.md#L155-L170) [Current pipeline scope](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/mediad/src/pipeline.rs#L1-L16)

Likewise, the architecture's proposed JPEG `get_frame` agent surface is not present in the current typed `Call` set. It remains design intent, not an implemented public contract.

## Events, results, and errors

The server-to-client event set is small and explicit:

- `update.progress`: component, update phase, optional percentage and detail; phases cover preflight, checking, downloading, verification, extraction, pre/post hooks, swap/apply, health gate, commit, and rollback. [Progress contract](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L2066-L2105)
- `robot.state`: the live robot telemetry frame described above.
- `pad.report`: raw input reports after a pad subscription.
- `tof.frame`: depth frames after a ToF subscription.
- `chorale.beacon` and `chorale.heard`: daemon-to-daemon BLE coordination, not general client events.

Application errors use JSON-RPC's `{code, message, data?}` shape; the message is deliberately displayable/diagnostic. [Error object](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L1403-L1428)

| Code | Meaning |
|---:|---|
| −32700…−32603 | Standard JSON-RPC parse, invalid-request, missing-method, invalid-params, and internal errors. |
| 1 | Busy; retry may be appropriate. |
| 2 | Unknown component. |
| 3 | Retired protocol-mismatch code, retained for older boards. |
| 4…9 | Preflight, network, verification, incompatibility, hook, or health-gate failure. |
| 10 | Update failure plus rollback failure. |
| 11…14 | Not installed, would downgrade, archive too large, or permission denied. |

The authoritative constants and distinctions are in [the error-code contract](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L524-L566). Expected behavior refusals are generally **not** protocol errors: discrete robot intents return `{accepted: false, reason}` so safety refusal is distinguishable from a broken service. [Intent result](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L2525-L2551)

Update clients must tolerate up to 600 seconds without a progress event while a pre-install hook runs. The constant is shared by server and clients. [Update silence contract](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-ipc-proto/src/lib.rs#L166-L178)

## Transport and authorization matrix

### Local Unix sockets

The complete API is divided among the five local daemon sockets. Methods are routed directly to the service that owns the answer rather than through a broker. This is the full-fidelity control surface and includes destructive/privileged operations unavailable to network transports.

### BLE (`btd` / `duckctl`)

BLE uses an application-layer six-digit PIN. Before authentication, only `hello` and `system.authenticate` are served; three wrong attempts close the session. [BLE authentication boundary](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/btd/src/session.rs#L22-L44) [attempt handling](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/btd/src/session.rs#L163-L185)

BLE permits update check/apply/status/progress/log/show/list/rollback/select; robot health; Wi-Fi provisioning/status; system identity/services/reboot; and gamepad status/pair/forget. [BLE allowlist](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/btd/src/route.rs#L72-L172)

BLE refuses pairing-PIN read/write, update pin and golden reset, updater-internal robot queries, all motion/audio/power/shutdown/mode calls, and robot/pad/ToF streams. `robot.stop` is deliberately absent because an unbonded, high-latency, sometimes-absent BLE button would misleadingly resemble an emergency stop. [BLE refusal boundary](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/btd/src/route.rs#L174-L272) Refusals use permission-denied code 14 and direct the operator to local `robotctl`. [BLE refusal response](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/btd/src/route.rs#L306-L319)

### WebRTC (`mediad`)

The reliable ordered data channel permits motion, head/gaze, pose, mouth, skills, sound, theremin, health/mode/state, init/relax/enable/stop/shutdown, pad and ToF streams, read-only update/system/network/pad data, rename, reboot, and pad forget. [WebRTC allowlist](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/mediad/src/route.rs#L47-L132)

It refuses chorale, runtime drive-mode switching, pairing-PIN access, update apply/rollback/select, Wi-Fi mutation, gamepad pairing, golden reset, update pin, internal update queries, and `system.authenticate`. [WebRTC refusal boundary](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/mediad/src/route.rs#L134-L190) Refused calls return method-not-found with “not available over WebRTC.” [WebRTC refusal response](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/mediad/src/route.rs#L193-L213)

Most importantly, there is **no robot-side WebRTC authorization gate**. A LAN peer that reaches signalling may view the camera and drive; a bridged peer is assumed to have authenticated to the rendezvous service before reaching the robot. Upstream explicitly marks this acceptable for a controlled bench/office, not a home, and warns against exposing signalling directly to the internet. [Current WebRTC trust boundary](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/remote-webrtc.md#L217-L257)

## Safety boundaries confirmed in source

- Actuator targets are clamped to ±π radians by default; non-finite targets are refused instead of clamped.
- The default fall detector declares a fall when projected gravity z is above −0.5 for 200 ms.
- Velocity commands expire after 500 ms; stale velocity becomes zero.
- The raw fallen verdict is telemetry. Higher-level `limp_fall` policy determines the motor response; the shipped config enables it and describes predictive soft landing/recovery.
- `stop` zeros velocity but leaves servo torque on. It is not a physical emergency stop.
- `relax` is the torque-off operation and can cause collapse.
- Standing pose inputs are not robot-clamped to the training distribution; staying within the documented range is currently a client/operator boundary.

The first three mechanisms and their defaults are implemented and tested in [the safety layer](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-control/src/safety.rs#L1-L19) [configuration and finite-value checks](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-control/src/safety.rs#L42-L76) [deadman and clamping behavior](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/duck-control/src/safety.rs#L214-L268). The shipped fall/limp behavior is documented in [the production robot configuration](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/deploy/robotd.toml#L164-L205).

The browser documentation makes the UI boundary explicit: its stop action only zeros that page's intents, no browser control cuts servo power, and it must not be presented as an emergency stop. [Browser stop warning](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/robot/duckctl.md#L123-L140)

## What is stable enough to inform an Itchy Duck specification

### Strong specification inputs

- The semantic split between continuous expiring notifications and acknowledged discrete intents.
- Coordinate frames, units, the 15-joint order, requested-versus-applied movement, and explicit limit/refusal reasons.
- Runtime discovery through `hello`, daemon/source identity, model API, loaded-policy fields, and method-level refusal.
- The robot state, health, ToF, update-progress, and raw-pad event categories and their unknown-versus-zero distinctions.
- The safety truths: finite-only targets, actuator clamp, fall/deadman behavior, velocity stop versus torque-off, and pose training bounds.
- Transport-specific least-authority boundaries, especially PIN isolation, no BLE motion control, and the current WebRTC trust limitation.
- Current capability classifications: local voice output, video plus reliable control over WebRTC, local microphone classification, and no confirmed remote audio.

### Snapshot facts that should not be treated as permanent upstream ABI

- API version 16, exact method/result JSON shapes, socket paths, camera quality rungs, policy filenames, and exact allowlists.
- Any assumption that a higher API version is backward compatible; upstream explicitly promises neither direction.
- Provisional hardware specifications from the product page.
- Proposed but absent surfaces such as JPEG `get_frame`, remote audio, head-IMU telemetry, NFC events, or detection sightings.

## Open questions left by upstream evidence

These are gaps in the public Microduck contract, not recommendations or product design decisions:

1. Will upstream provide a compatibility policy beyond “bump means built differently,” or should every external client discover functionality method by method?
2. What authentication mechanism will make WebRTC suitable for a home network before general deployment?
3. Is remote audio an intended near-term capability, or is the supported remote media contract intentionally video plus control only?
4. Will head-IMU, NFC, camera snapshots, or perception events receive typed public calls, or remain hardware/internal implementation details?
5. What authority and preemption rules govern simultaneous gamepad, browser, and autonomous writers? The architecture still calls arbitration unfinished. [Authority gap](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/architecture.md#L454-L470) [open arbitration work](https://github.com/pollen-robotics/microduck/blob/590b986bd8c0d50ae02cb3ea2f59c463b6828168/docs/design/architecture.md#L580-L588)
6. Should trained pose bounds eventually be enforced robot-side, or remain solely a client/operator responsibility?

## Bottom line

Microduck's current public source is sufficient to ground an Itchy Duck specification in real behavior: a typed intent model, rich observable state, explicit transport permissions, version/provenance signals, and concrete safety semantics. It is not sufficient to justify freezing Microduck v16 as a durable external ABI. The evidence supports specifying semantic capabilities and safety invariants while recording exact v16 wire details as a SHA-pinned integration profile. Remote audio, broader hardware telemetry, cross-controller authority, and home-safe WebRTC authentication remain unconfirmed or unresolved and must not be represented as supported facts.
