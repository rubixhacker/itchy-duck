# Itchy Duck

Itchy Duck lets Scratch authors program one or more physical Pollen Robotics Microducks through TurboWarp while keeping robot transport and credentials outside Scratch projects.

## Language

**Itchy Duck**:
The independent Scratch and TurboWarp companion project for programming Microduck robots.
_Avoid_: Microduck Scratch, Scratch Duck

**Microduck**:
A physical Pollen Robotics biped robot controlled by an Itchy Duck project.
_Avoid_: device, bot

**Duck connection**:
A live, transport-neutral control relationship between Itchy Duck and one Microduck.
_Avoid_: session, device connection

**Named duck**:
A project-level logical name that identifies a duck connection without embedding hardware identifiers or credentials.
_Avoid_: device ID, Bluetooth address

**Selected duck**:
The named duck used by beginner blocks that do not explicitly name a target.
_Avoid_: default device, active robot

**Core blocks**:
The beginner-oriented capability layer for common movement, behavior, sound, sensing, and safe stopping.
_Avoid_: basic mode, beginner mode

**Advanced blocks**:
The capability layer for supported telemetry, configuration, targeting, and explicit error handling without bypassing Microduck safety boundaries.
_Avoid_: raw mode, expert mode

**Itchy Duck Bridge**:
The local desktop companion that gives the TurboWarp extension authorized access to Bluetooth and Wi-Fi duck connections.
_Avoid_: proxy, daemon

**Transport adapter**:
A bridge capability that realizes duck connections over either Bluetooth or Wi-Fi while preserving the same Scratch-facing behavior.
_Avoid_: connection mode, driver

**Itchy Duck Simulator**:
A deterministic stand-in for physical Microducks used before hardware is available and for repeatable failure and multi-duck scenarios.
_Avoid_: mock robot, fake duck
