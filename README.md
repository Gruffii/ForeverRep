# ForeverRep

**Reputation tracker, farming planner and turn-in assistant for World of Warcraft: Forever.**

Current development version: **2.4.1** · Client: **WoW Forever** · Interface: **16001**

[English](#features) · [Screenshots](#screenshots) · [Deutsch](#funktionen) · [Changelog](CHANGELOG.md)

## Features

- Reputation progress and farming route planning
- Turn-in item counts from bags and bank, reputation limits and buffs
- NPC turn-in helper, reward database and HUD overlay
- Classic Blizzard-style resizable UI with faction search, favorites and progress bars
- Extended rewards and recipes database with grouped reputation standings, search, native item icons, quality colors, tooltips and chat links
- Compact HUD, graphical reputation progress in chat and integration with Blizzard's reputation panel
- Performance diagnostics; optional TomTom integration

## Installation

1. Download an installable ZIP from [Releases](https://github.com/Gruffii/ForeverRep/releases) once available, or obtain the packaged addon from the author.
2. Exit the game and extract the `ForeverRep` folder into your client's `Interface/AddOns/` directory.
3. Enable the addon in the character selection screen.
4. When updating, preserve your `WTF` folder and back it up first.

## Performance diagnostics

Use `/frep perf` for the report, `/frep perf start` to start a measurement, `/frep perf stop` to stop it, and `/frep perf reset` to reset counters. Native CPU profiling depends on client support and settings.

## Screenshots

Real in-game views from ForeverRep **v2.4.1**. The classic Blizzard-style interface is retained throughout.

### Rewards & Recipes

Browse faction rewards by reputation standing. Search by item name or ID, see native item quality colors and quickly identify locked rewards.

*Hauptfenster mit Fraktionsliste und nach Rufstufe gruppierten Belohnungen.*

<!-- Screenshot: screenshots/rewards.webp -->

### Quests & Farming

Review repeatable reputation quests, turn-in requirements and item counts in your bags and bank, with recommendations for when to hand them in.

*Quest- und Farming-Ansicht mit Abgabehilfe und Bankauswertung.*

<!-- Screenshot: screenshots/quests-farming.webp -->

### Compact HUD

Track your active faction, reputation progress, session gains and estimated time to the next standing without opening the main window.

*Kompaktes HUD mit Live-Ruffortschritt und Sitzungsstatistik.*

<!-- Screenshot: screenshots/hud.webp -->

*Screenshot files are being prepared for upload.*

## Funktionen

Ruf-Tracker, Farmplaner und NPC-Abgabehelfer für World of Warcraft: Forever.

- Ruffortschritt und Planung des Ruf-Farmens
- Abgabeitems aus Taschen und Bank, Rufgrenzen und Buffs
- NPC-Abgabehelfer, Belohnungsdatenbank und HUD
- Klassische Blizzard-Oberfläche mit veränderbarer Fenstergröße, Fraktionssuche, Favoriten und Rufbalken
- Erweiterte Belohnungs- und Rezeptdatenbank mit Rufstufen-Gruppierung, Suche, Original-Icons, Qualitätsfarben, Tooltips und Chatlinks
- Kompaktes HUD, grafischer Rufbalken im Chat und Verknüpfung mit dem Blizzard-Ruffenster
- Performance-Diagnose; optionale TomTom-Integration

## Installation (Deutsch)

1. Installations-ZIP unter [Releases](https://github.com/Gruffii/ForeverRep/releases) herunterladen, sobald verfügbar, oder das Paket vom Autor beziehen.
2. Spiel beenden und den Ordner `ForeverRep` nach `Interface/AddOns/` entpacken.
3. Addon in der Charakterauswahl aktivieren.
4. Bei Updates den `WTF`-Ordner behalten und vorher sichern.

Diagnose: `/frep perf`, `/frep perf start`, `/frep perf stop`, `/frep perf reset`.

## Feedback / Fehlermeldungen

Please use [Issues](https://github.com/Gruffii/ForeverRep/issues) and include the addon version, client version, steps to reproduce and any Lua error. / Bitte Addon- und Clientversion, Schritte zum Reproduzieren und gegebenenfalls Lua-Fehler angeben.

## Other addons by Gruffii / Weitere Addons

- [GoldLedger](https://github.com/Gruffii/GoldLedger)
- [ForeverCooldowns](https://github.com/Gruffii/ForeverCooldowns)
- [MacroIconSearchForever](https://github.com/Gruffii/MacroIconSearchForever)
- [ForeverGameSuit](https://github.com/Gruffii/ForeverGameSuit)
