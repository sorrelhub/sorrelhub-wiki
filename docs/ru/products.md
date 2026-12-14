---
title: Продукты
---

# Продукты

Проекты и направления экосистемы Sorrel Hub (подробная хронология в [Истории](history.md)).

## WinWare

Направление под Roblox на Luau с акцентом на HvH, визуалы и игровые модули. Старт линейки `31.12.2025` (`WinWare Pre-Alpha Test`); основной продукт так и не вышел.

Основные этапы:

- `WinWare Pre-Alpha Test`: анонсирован `31.12.2025` и повторно открыт `01.01.2026`.
- С `19.04.2026`: переведён на тех. работы.

## WinWare:PVE

Отдельный закрытый проект (`23.11.2025`), не связанный с основным `WinWare`: фарм-скрипт под `Build A Boat For Treasure` на `Luna UI` со старой системой ключей (старый ключ: `burbok`). Репо: [`wxnvxa/WinWarePvE`](https://github.com/wxnvxa/WinWarePvE).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/WinWarePvE/refs/heads/main/Source.lua"))()
```

## TargetWare

Урезанная бесплатная версия `WinWare`, в которой оставлены только мувмент и таргет-визуалы; проект вырос из механик `predict tp` и `target esp`.

Факты:

- официально вышел `18.04.2026`
- статус: частично закрыт

## CarEx

Бесплатный (keyless) Roblox vehicle-скрипт ([`sorrelhub/CarEx`](https://github.com/sorrelhub/CarEx)), созданный `02.07.2026`. Есть универсальный билд и сборка под `Car Crash Simulator V3` (`Speed`, `Car Fly`, `Air Control`, прыжки/отскок и ноклип).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/sorrelhub/CarEx/refs/heads/main/main.lua"))()
```

## SH:Script

Линейка скриптов от Sorrel Hub для Roblox (в основном PvE и похожие) под конкретные плейсы; первый скрипт (`Power Your City`) вышел `11.08.2026`.

## Sorreal / Sorreal Tunnel

Временное название для релей-туннеля по типу ngrok (`04.08.2026`, `sorreal.online`), а также один из лозунгов Sorrel Hub. Проект сделан для своих (в будущем, возможно, выйдет в паблик).

## SHProtect AntiCheat

Серверный Roblox-античит (`03.08.2026`, под лицензией `Sorrel Hub Source License 1.0`) для защиты плейсов от эксплойтов движения.

Проверки охватывают спидхак, телепорты, полёт, бесконечный прыжок, ноклип, флинг и подмену `CFrame`. Клиентский watchdog шлёт только heartbeat и базовые проверки, а все решения принимаются на сервере. Клиентская часть не развита.

Исходники: [`sorrelhub/shprotect-ac`](https://github.com/sorrelhub/shprotect-ac).

## Форум

Отдельный форум экосистемы на `forum.sorrelhub.xyz`. Закрыт (`08.07.2026`).

## CustomRPCLuau

Универсальный Luau-скрипт для кастомного Discord Rich Presence в Roblox через `Bloxstrap` ([`sorrelhub/CustomRPCLuau`](https://github.com/sorrelhub/CustomRPCLuau)), вышедший `23-24.08.2026`.

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/sorrelhub/CustomRPCLuau/main/main.luau"))()
```

## ExploitRPC

Открытое Electron-приложение для отображения активности Roblox-инжекторов в Discord Rich Presence (`10.02.2026`; позже проект закрыт). Репо: [`sorrelhub/ExploitRPC`](https://github.com/sorrelhub/ExploitRPC).

## Simple ESP

Самый первый публичный Roblox-скрипт от Winner (`03.11.2025`), универсальный ESP. Репо: [`wxnvxa/Simple-ESP`](https://github.com/wxnvxa/Simple-ESP).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/Simple-ESP/refs/heads/main/Script"))()
```

## AnimatronicESP

Открытый микро-скрипт для Roblox (`22.11.2025`) для подсветки моделей аниматроников. Репо: [`wxnvxa/AnimatronicESP`](https://github.com/wxnvxa/AnimatronicESP).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/AnimatronicESP/refs/heads/main/Source.lua"))()
```

## SimpleTargetESP

Открытый Target ESP (`18.11.2025`), ставший предшественником `Predict TP and Target ESP` и `TargetWare`. Репо: [`wxnvxa/SimpleTargetESP`](https://github.com/wxnvxa/SimpleTargetESP).

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/SimpleTargetESP/main/main"))()
```

## Predict TP and Target ESP

Ранний Roblox-проект (`19.11.2025`), объединивший [`wxnvxa/PredictTP`](https://github.com/wxnvxa/PredictTP) и [`wxnvxa/SimpleTargetESP`](https://github.com/wxnvxa/SimpleTargetESP); позже перерос в `TargetWare`.

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/wxnvxa/PredictTP/refs/heads/main/govnoCODE.lua"))()
```

## Sorrel AI

Небольшой несерьёзный эксперимент (`14.12.2025`): «разлоченная» AI без стандартных ограничений. Позже закрыт.

## Примечание

Закрытые скрипты (без open-source релиза, включая `WinWare`, `TargetWare` и `SH:Script`) завязаны на защиту `SHProtect` и бэкенд Sorrel Hub, поэтому публичных ссылок и `loadstring` у них нет.

`LoveyWare` (проект `Lovey0x`) сюда не входит, так как не является продуктом Sorrel Hub.
