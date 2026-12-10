# `official.character`

Backend-neutral 3D character controller package for `zengy`.

## Overview

This independent package provides a headless-first, deterministic character controller pipeline decoupled from any specific physics engine:

- **`src/components.zig`** — ECS components (`CharacterProfile`, `CharacterController`, `MovementIntent`, `CharacterMovementState`, `CharacterTeleportRequest`), enums (`CharacterStance`, `GroundState`, `LocomotionState`), and edge-triggered `CharacterEvent`s.
- **`src/movement.zig`** — Pure deterministic movement math (finite-vector sanitization, horizontal acceleration/braking, walk/run clamping, facing rotation, gravity/jump integration, steep-slope slide, crouch center offset, root-motion delta integration).
- **`src/grounding.zig`** — Edge-triggered transition detection (`landed`, `left_ground`, `blocked`, `stance_changed`) and moving-platform velocity compensation.
- **`src/controller_service.zig`** — `CharacterBackendVTable`, deterministic `MockCharacterBackend` for headless tests, and `CharacterService` resource managing runtime handles and events.
- **`src/backends/jolt.zig`** — Comptime-generic `JoltCharacterAdapter(JoltMod)` bridging Jolt's `CharacterExtension` to `CharacterBackendVTable` without hard-requiring Jolt at compile time.
- **`src/systems.zig` & `src/plugin.zig`** — Fixed-update ECS systems (`SetIntent`, `SetSimulate`, `SetSync`, `SetInterpolate`) and `module()` registration.

## Usage

For a custom unmanaged SDK application, register the package module on your `engine.App`, attach a backend to `CharacterService` (either `MockCharacterBackend` for headless simulation/tests or `JoltCharacterAdapter(@import("physics_jolt"))`), and spawn entities with `LocalTransform3D`, `CharacterController`, `MovementIntent`, and `CharacterMovementState`.

## Published releases and installation

[v0.1.0](https://github.com/zengyengine/character/releases/tag/v0.1.0) supports Zengy SDK v0.3.0. From a compatible managed game, run:

```sh
zengy add character
zengy run
```

The CLI resolves compatible package pins and generates runtime composition. Custom unmanaged applications explicitly integrate the public package API. Use the [registry](https://github.com/zengyengine/registry) for compatible published versions. For development, inspect `build.zig.zon` and run standalone package tests with the pinned Zig toolchain. Main may contain post-release changes; published tags remain immutable.

## 0.2.0 release candidate

The unreleased `0.2.0` candidate targets the Zengy 0.4 relationship-based scene graph API. Its SDK dependency is pinned to an exact candidate commit for reproducible validation; retarget this pin to the finalized SDK 0.4 commit before publishing.
