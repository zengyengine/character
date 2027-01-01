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

## Zig Build integration

The package is a normal Zig dependency; it does not require the Zengy CLI or a package registry. Add a pinned package archive or local checkout with Zig's package manager, then compose its public module in your own `build.zig` using the `createZengyModule` factory and the SDK dependency selected by your project. Register the returned `module()` on your app. This lets the game and package share the same SDK module graph.

For a consumer-owned SDK build, pass `.@"source-only" = true` in the package dependency options before calling `createZengyModule` (or its provider variant). This keeps the package from resolving a second SDK; standalone package tests use the default build mode.

The package's `build.zig.zon` pins the SDK revision used for standalone development and tests. Run `zig build test` with Zig 0.17.1 to validate the package. For headless games, `MockCharacterBackend` provides a deterministic backend; projects that select Physics Jolt can explicitly provide `JoltCharacterAdapter`.

Character 0.2.0 targets Zengy SDK 0.5.0. See the [package API](src/root.zig) and the engine's package integration guide for the exact build composition contract.
