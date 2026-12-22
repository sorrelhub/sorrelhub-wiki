---
title: Продукты
---

# Продукты

Проекты и направления экосистемы Sorrel Hub (подробная хронология в [Истории](history.md)).

## WinWare

- **Разработка**: технические работы с 19.04.2026
- **Исходники**: закрытые
- **Релиз**: основная версия не вышла

Направление под Roblox на Luau с акцентом на HvH, визуалы и игровые модули.

Основные этапы:

- `24.11.2025`: анонс первого сайта Sorrel Hub с упоминанием `WinWare`.
- `20.12.2025`: создан Telegram-канал `WinWare`.
- `WinWare Pre-Alpha Test`: анонсирован `31.12.2025` и повторно открыт `01.01.2026`.

<img src="../../assets/products/winware-circles.png" width="96" alt="WinWare icon"> <img src="../../assets/products/winware-circles-bw.png" width="96" alt="WinWare monochrome icon"> <img src="../../assets/products/winware-w.png" width="96" alt="WinWare W icon"> <img src="../../assets/products/winware-ww-lightning.png" width="160" alt="WW logo lightning"> <img src="../../assets/products/winware-ww-glow.jpg" width="160" alt="WW logo glow">

<img src="../../assets/products/winware-banner.png" width="320" alt="WinWare banner">

## WinWare:PVE

- **Разработка**: проект закрыт
- **Исходники**: закрытые
- **Релиз**: 23.11.2025

Проект создан `23.11.2025` отдельно от основного `WinWare`. Это фарм-скрипт под `Build A Boat For Treasure` на `Luna UI` со старой системой ключей (старый ключ: `burbok`). Репо: [`wxnvxa/WinWarePvE`](https://github.com/wxnvxa/WinWarePvE).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/WinWarePvE/refs/heads/main/Source.lua"))()
```

## TargetWare

- **Разработка**: проект частично закрыт
- **Исходники**: закрытые
- **Релиз**: 18.04.2026

Урезанная бесплатная версия `WinWare`, в которой оставлены только мувмент и таргет-визуалы; проект вырос из механик `predict tp` и `target esp`.

<img src="../../assets/products/targetware-preview.jpg" width="380" alt="TargetWare">

## CarEx

- **Разработка**: нет данных
- **Исходники**: опубликованы
- **Релиз**: 02.07.2026

Бесплатный (keyless) Roblox vehicle-скрипт ([`sorrelhub/CarEx`](https://github.com/sorrelhub/CarEx)), созданный `02.07.2026`. Есть универсальный билд и сборка под `Car Crash Simulator V3` (`Speed`, `Car Fly`, `Air Control`, прыжки/отскок и ноклип).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/sorrelhub/CarEx/refs/heads/main/main.lua"))()
```

<img src="../../assets/products/carex-logo.jpg" width="150" alt="CarEx">

## SH:Script

- **Разработка**: нет данных
- **Исходники**: закрытые
- **Релиз**: 11.08.2026 (Power Your City)

Линейка скриптов от Sorrel Hub для Roblox (в основном PvE и похожие) под конкретные плейсы; первый скрипт (`Power Your City`) вышел `11.08.2026`.

## Sorreal / Sorreal Tunnel

- **Разработка**: нет данных
- **Исходники**: нет данных
- **Релиз**: 04.08.2026 (для внутреннего использования)

Временное название для релей-туннеля по типу ngrok (`04.08.2026`, `sorreal.online`), а также один из лозунгов Sorrel Hub. Проект сделан для своих (в будущем, возможно, выйдет в паблик).

## SHProtect

- **Разработка**: нет данных
- **Исходники**: закрытые
- **Релиз**: приватный (только для СХ и его продуктов)

Приватный слой защиты скриптов и программ исключительно для Sorrel Hub и его продуктов, а также VPN-направление (`SHProtect VPN`, основан `01.09.2026`; его Telegram-канал позже переделан в `SHProtect`) и отдельный серверный античит `SHProtect AntiCheat`.

<img src="../../assets/products/shprotect-logo.jpg" width="150" alt="SHProtect">

## SHProtect AntiCheat

- **Разработка**: нет данных
- **Исходники**: опубликованы
- **Релиз**: 03.08.2026

Серверный Roblox-античит (`03.08.2026`, под лицензией `Sorrel Hub Source License 1.0`) для защиты плейсов от эксплойтов движения.

Проверки охватывают спидхак, телепорты, полёт, бесконечный прыжок, ноклип, флинг и подмену `CFrame`. Клиентский watchdog шлёт только heartbeat и базовые проверки, а все решения принимаются на сервере. Клиентская часть не развита.

Исходники: [`sorrelhub/shprotect-ac`](https://github.com/sorrelhub/shprotect-ac).

## Форум

- **Разработка**: форум закрыт 08.07.2026
- **Исходники**: нет данных
- **Релиз**: нет данных

Отдельный форум экосистемы на `forum.sorrelhub.xyz`. Закрыт (`08.07.2026`).

## CustomRPCLuau

- **Разработка**: нет данных
- **Исходники**: опубликованы
- **Релиз**: 23.08.2026 - 24.08.2026

Универсальный Luau-скрипт для кастомного Discord Rich Presence в Roblox через `Bloxstrap` ([`sorrelhub/CustomRPCLuau`](https://github.com/sorrelhub/CustomRPCLuau)), вышедший `23.08.2026 - 24.08.2026`.

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/sorrelhub/CustomRPCLuau/main/main.luau"))()
```

## ExploitRPC

- **Разработка**: проект закрыт
- **Исходники**: опубликованы
- **Релиз**: 10.02.2026

Открытое Electron-приложение для отображения активности Roblox-инжекторов в Discord Rich Presence (`10.02.2026`; позже проект закрыт). Репо: [`sorrelhub/ExploitRPC`](https://github.com/sorrelhub/ExploitRPC).

## Simple ESP

- **Разработка**: нет данных
- **Исходники**: опубликованы
- **Релиз**: 03.11.2025

Самый первый публичный Roblox-скрипт от Winner (`03.11.2025`), универсальный ESP. Репо: [`wxnvxa/Simple-ESP`](https://github.com/wxnvxa/Simple-ESP).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/Simple-ESP/refs/heads/main/Script"))()
```

## AnimatronicESP

- **Разработка**: нет данных
- **Исходники**: опубликованы
- **Релиз**: 22.11.2025

Открытый микро-скрипт для Roblox (`22.11.2025`) для подсветки моделей аниматроников. Репо: [`wxnvxa/AnimatronicESP`](https://github.com/wxnvxa/AnimatronicESP).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/AnimatronicESP/refs/heads/main/Source.lua"))()
```

## SimpleTargetESP

- **Разработка**: нет данных
- **Исходники**: опубликованы
- **Релиз**: 18.11.2025

Открытый Target ESP (`18.11.2025`), ставший предшественником `Predict TP and Target ESP` и `TargetWare`. Репо: [`wxnvxa/SimpleTargetESP`](https://github.com/wxnvxa/SimpleTargetESP).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/SimpleTargetESP/main/main"))()
```

## Predict TP and Target ESP

- **Разработка**: перерос в TargetWare
- **Исходники**: опубликованы
- **Релиз**: 19.11.2025 (PredictTP)

Ранний Roblox-проект (`19.11.2025`), объединивший [`wxnvxa/PredictTP`](https://github.com/wxnvxa/PredictTP) и [`wxnvxa/SimpleTargetESP`](https://github.com/wxnvxa/SimpleTargetESP); позже перерос в `TargetWare`.

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/PredictTP/refs/heads/main/govnoCODE.lua"))()
```

## Sorrel AI

- **Разработка**: проект закрыт
- **Исходники**: нет данных
- **Релиз**: 14.12.2025 (бета)

Небольшой несерьёзный эксперимент (`14.12.2025`): «разлоченная» AI без стандартных ограничений. Позже закрыт.

## Примечание

Закрытые скрипты (без open-source релиза, включая `WinWare`, `TargetWare` и `SH:Script`) завязаны на защиту `SHProtect` и бэкенд Sorrel Hub, поэтому публичных ссылок и `loadstring` у них нет.

`LoveyWare` (проект `Lovey0x`) сюда не входит, так как не является продуктом Sorrel Hub.
