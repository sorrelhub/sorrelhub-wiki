---
title: Products
---

# Products

Projects and product lines across the Sorrel Hub ecosystem (see [History](history.md) for the full timeline).

## WinWare

Roblox/Luau line focused on HvH, visuals, and gameplay modules. Lineup started on `31.12.2025` (`WinWare Pre-Alpha Test`); never released.

Known stages:

- `WinWare Pre-Alpha Test`: opened `31.12.2025` and reopened `01.01.2026`.
- Since `19.04.2026`: under maintenance.

## WinWare:PVE

Separate discontinued project (`23.11.2025`), unrelated to the main `WinWare` line: a farming script for `Build A Boat For Treasure` with `Luna UI` and an old key system (old key: `burbok`). Repo: [`wxnvxa/WinWarePvE`](https://github.com/wxnvxa/WinWarePvE).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/WinWarePvE/refs/heads/main/Source.lua"))()
```

## TargetWare

Stripped-down free version of `WinWare` containing only movement and target visuals, built out of `predict tp` and `target esp`.

Facts:

- officially created and published on `18.04.2026`
- status: partially discontinued

## CarEx

Free (keyless) Roblox vehicle exploit script ([`sorrelhub/CarEx`](https://github.com/sorrelhub/CarEx)), created on `02.07.2026`. Ships both a universal build and a dedicated `Car Crash Simulator V3` build (`Speed`, `Car Fly`, `Air Control`, jump/bounce physics, and noclip).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/sorrelhub/CarEx/refs/heads/main/main.lua"))()
```

## SH:Script

Lineup of game-specific Roblox scripts by Sorrel Hub (mostly PvE and similar scripts targeting individual games); first script (`Power Your City`) released on `11.08.2026`.

## Sorreal / Sorreal Tunnel

Temporary name for an ngrok-style relay tunnel (`04.08.2026`, `sorreal.online`), as well as a Sorrel Hub slogan. Currently for internal/private use (may go public in the future).

## SHProtect AntiCheat

Server-first Roblox anti-cheat project (`03.08.2026`, under `Sorrel Hub Source License 1.0`) for protecting experiences against movement exploits.

Core checks cover speed, teleportation, fly/hover, infinite jump, noclip, fling, and CFrame manipulation. A lightweight client watchdog sends heartbeats and limited state checks, while enforcement stays on the server. The client side is undeveloped.

Source repository: [`sorrelhub/shprotect-ac`](https://github.com/sorrelhub/shprotect-ac).

## Forum

Standalone ecosystem forum on `forum.sorrelhub.xyz`. Discontinued (`08.07.2026`).

## CustomRPCLuau

Universal Luau script for overriding and customizing Discord Rich Presence in Roblox games via `Bloxstrap` ([`sorrelhub/CustomRPCLuau`](https://github.com/sorrelhub/CustomRPCLuau)), released on `23-24.08.2026`.

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/sorrelhub/CustomRPCLuau/main/main.luau"))()
```

## ExploitRPC

Open-source Electron app for displaying Roblox injector activity in Discord Rich Presence (`10.02.2026`; later discontinued). Repo: [`sorrelhub/ExploitRPC`](https://github.com/sorrelhub/ExploitRPC).

## Simple ESP

Winner's first public Roblox script (`03.11.2025`), a universal ESP script. Repo: [`wxnvxa/Simple-ESP`](https://github.com/wxnvxa/Simple-ESP).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/Simple-ESP/refs/heads/main/Script"))()
```

## AnimatronicESP

Open-source Roblox micro-script (`22.11.2025`) for highlighting animatronic models. Repo: [`wxnvxa/AnimatronicESP`](https://github.com/wxnvxa/AnimatronicESP).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/AnimatronicESP/refs/heads/main/Source.lua"))()
```

## SimpleTargetESP

Open-source Target ESP script (`18.11.2025`), predecessor to `Predict TP and Target ESP` and `TargetWare`. Repo: [`wxnvxa/SimpleTargetESP`](https://github.com/wxnvxa/SimpleTargetESP).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/SimpleTargetESP/main/main"))()
```

## Predict TP and Target ESP

Early Roblox project (`19.11.2025`) combining [`wxnvxa/PredictTP`](https://github.com/wxnvxa/PredictTP) and [`wxnvxa/SimpleTargetESP`](https://github.com/wxnvxa/SimpleTargetESP); later evolved into `TargetWare`.

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/PredictTP/refs/heads/main/govnoCODE.lua"))()
```

## Sorrel AI

Small, non-serious experiment (`14.12.2025`): an "unlocked" AI without standard limitations. Later discontinued.

## Note

Closed-source scripts (such as `WinWare`, `TargetWare`, and `SH:Script`) rely on `SHProtect` and the Sorrel Hub backend, so they have no public repository links or standalone `loadstring` URLs.

`LoveyWare` (`Lovey0x`'s project) is not listed here because it is not a Sorrel Hub product.
