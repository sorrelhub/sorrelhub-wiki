---
title: Products
---

# Products

Projects and product lines across the Sorrel Hub ecosystem (see [History](history.md) for the full timeline).

## WinWare

- **Development**: under maintenance since 19.04.2026
- **Source code**: closed
- **Release**: main version never released

Roblox/Luau line focused on HvH, visuals, and gameplay modules.

Known stages:

- `24.11.2025`: announcement of the first Sorrel Hub website featuring `WinWare`.
- `20.12.2025`: the `WinWare` Telegram channel was created.
- `WinWare Pre-Alpha Test`: announced `31.12.2025` and reopened `01.01.2026`.

<img src="../../assets/products/winware-circles.png" width="96" alt="WinWare icon"> <img src="../../assets/products/winware-circles-bw.png" width="96" alt="WinWare monochrome icon"> <img src="../../assets/products/winware-w.png" width="96" alt="WinWare W icon"> <img src="../../assets/products/winware-ww-lightning.png" width="160" alt="WW logo lightning"> <img src="../../assets/products/winware-ww-glow.jpg" width="160" alt="WW logo glow">

<img src="../../assets/products/winware-banner.png" width="320" alt="WinWare banner">

## WinWare:PVE

- **Development**: discontinued
- **Source code**: closed
- **Release**: 23.11.2025

Created on `23.11.2025` independently of the main `WinWare` line. A farming script for `Build A Boat For Treasure` with `Luna UI` and an old key system (old key: `burbok`). Repo: [`wxnvxa/WinWarePvE`](https://github.com/wxnvxa/WinWarePvE).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/WinWarePvE/refs/heads/main/Source.lua"))()
```

## TargetWare

- **Development**: partially discontinued
- **Source code**: closed
- **Release**: 18.04.2026

Stripped-down free version of `WinWare` containing only movement and target visuals, built out of `predict tp` and `target esp`.

<img src="../../assets/products/targetware-preview.jpg" width="380" alt="TargetWare">

## CarEx

- **Development**: unknown
- **Source code**: published
- **Release**: 02.07.2026

Free (keyless) Roblox vehicle exploit script ([`sorrelhub/CarEx`](https://github.com/sorrelhub/CarEx)), created on `02.07.2026`. Ships both a universal build and a dedicated `Car Crash Simulator V3` build (`Speed`, `Car Fly`, `Air Control`, jump/bounce physics, and noclip).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/sorrelhub/CarEx/refs/heads/main/main.lua"))()
```

<img src="../../assets/products/carex-logo.jpg" width="150" alt="CarEx">

## SH:Script

- **Development**: unknown
- **Source code**: closed
- **Release**: 11.08.2026 (Power Your City)

Lineup of game-specific Roblox scripts by Sorrel Hub (mostly PvE and similar scripts targeting individual games); first script (`Power Your City`) released on `11.08.2026`.

## Sorreal / Sorreal Tunnel

- **Development**: unknown
- **Source code**: unknown
- **Release**: 04.08.2026 (internal use only)

Temporary name for an ngrok-style relay tunnel (`04.08.2026`, `sorreal.online`), as well as a Sorrel Hub slogan. Currently for internal/private use (may go public in the future).

## SHProtect

- **Development**: unknown
- **Source code**: closed
- **Release**: private (for SH and its products only)

Private protection layer for scripts and apps exclusively for Sorrel Hub and its products, along with the VPN line (`SHProtect VPN`, founded `01.09.2026`; its Telegram channel was later repurposed into `SHProtect`) and the standalone server-first `SHProtect AntiCheat`.

<img src="../../assets/products/shprotect-logo.jpg" width="150" alt="SHProtect">

## SHProtect AntiCheat

- **Development**: unknown
- **Source code**: published
- **Release**: 03.08.2026

Server-first Roblox anti-cheat project (`03.08.2026`, under `Sorrel Hub Source License 1.0`) for protecting experiences against movement exploits.

Core checks cover speed, teleportation, fly/hover, infinite jump, noclip, fling, and CFrame manipulation. A lightweight client watchdog sends heartbeats and limited state checks, while enforcement stays on the server. The client side is undeveloped.

Source repository: [`sorrelhub/shprotect-ac`](https://github.com/sorrelhub/shprotect-ac).

## Forum

- **Development**: forum closed on 08.07.2026
- **Source code**: unknown
- **Release**: unknown

Standalone ecosystem forum on `forum.sorrelhub.xyz`. Discontinued (`08.07.2026`).

## CustomRPCLuau

- **Development**: unknown
- **Source code**: published
- **Release**: 23.08.2026 - 24.08.2026

Universal Luau script for overriding and customizing Discord Rich Presence in Roblox games via `Bloxstrap` ([`sorrelhub/CustomRPCLuau`](https://github.com/sorrelhub/CustomRPCLuau)), released on `23.08.2026 - 24.08.2026`.

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/sorrelhub/CustomRPCLuau/main/main.luau"))()
```

## ExploitRPC

- **Development**: discontinued
- **Source code**: published
- **Release**: 10.02.2026

Open-source Electron app for displaying Roblox injector activity in Discord Rich Presence (`10.02.2026`; later discontinued). Repo: [`sorrelhub/ExploitRPC`](https://github.com/sorrelhub/ExploitRPC).

## Simple ESP

- **Development**: unknown
- **Source code**: published
- **Release**: 03.11.2025

Winner's first public Roblox script (`03.11.2025`), a universal ESP script. Repo: [`wxnvxa/Simple-ESP`](https://github.com/wxnvxa/Simple-ESP).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/Simple-ESP/refs/heads/main/Script"))()
```

## AnimatronicESP

- **Development**: unknown
- **Source code**: published
- **Release**: 22.11.2025

Open-source Roblox micro-script (`22.11.2025`) for highlighting animatronic models. Repo: [`wxnvxa/AnimatronicESP`](https://github.com/wxnvxa/AnimatronicESP).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/AnimatronicESP/refs/heads/main/Source.lua"))()
```

## SimpleTargetESP

- **Development**: unknown
- **Source code**: published
- **Release**: 18.11.2025

Open-source Target ESP script (`18.11.2025`), predecessor to `Predict TP and Target ESP` and `TargetWare`. Repo: [`wxnvxa/SimpleTargetESP`](https://github.com/wxnvxa/SimpleTargetESP).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/SimpleTargetESP/main/main"))()
```

## Predict TP and Target ESP

- **Development**: evolved into TargetWare
- **Source code**: published
- **Release**: 19.11.2025 (PredictTP)

Early Roblox project (`19.11.2025`) combining [`wxnvxa/PredictTP`](https://github.com/wxnvxa/PredictTP) and [`wxnvxa/SimpleTargetESP`](https://github.com/wxnvxa/SimpleTargetESP); later evolved into `TargetWare`.

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/PredictTP/refs/heads/main/govnoCODE.lua"))()
```

## Sorrel AI

- **Development**: discontinued
- **Source code**: unknown
- **Release**: 14.12.2025 (beta)

Small, non-serious experiment (`14.12.2025`): an "unlocked" AI without standard limitations. Later discontinued.

## Note

Closed-source scripts (such as `WinWare`, `TargetWare`, and `SH:Script`) rely on `SHProtect` and the Sorrel Hub backend, so they have no public repository links or standalone `loadstring` URLs.

`LoveyWare` (`Lovey0x`'s project) is not listed here because it is not a Sorrel Hub product.
