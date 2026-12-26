# Path of Exile 2 tools

A small overlay for Path of Exile 2: a campaign guide for one build, and the price of an item.

**[Download the latest version](../../releases/latest)** (Windows, 8 MB)

## Install

1. Right-click the zip, **Extract All**, in a folder that you keep. Do not start the program from inside the zip.
2. Double-click `PoE2-Tools.exe`. An icon shows up near the clock, maybe under the arrow `^`.
   Windows may say "Windows protected your PC": the program is new and not signed. If you trust the person who gave it to you: **More info**, then **Run anyway**. Never turn your antivirus off for it.
3. In the game: **Options, Graphics, Windowed Fullscreen**. The game must be in English.
4. Enter the game with your character. A short tour starts by itself, and you can close it.

## A new version

When you are in a town or in your hideout, a card says what is new. Click **Update**: the tool changes in a few seconds, the game stays open, your settings and your progress stay. A new version is only taken when it is signed, and the one you had comes back by itself if the new one does not start.

**From 1.0 or 1.1**, once by hand: right-click the icon near the clock, **Quit**. Double-click the new zip, open its folder `PoE2-Tools`, and copy `PoE2-Tools.exe` over the old one, in the folder that you kept. Start it again.

## The campaign guide

Made for a Duelist who plays Eviscerate, from level 1 to the maps and the final build. A card says what to do in each area, then shrinks when you have read it. `Ctrl + F6` opens your build: skills, gear and passive tree. Click what you have done. Mouse on a gem: its name. On a rare: what to look for at your level.

It also puts two things in `Documents\My Games\Path of Exile 2`: eight passive tree guides for the Build Planner of the game, and five loot filters, each one stricter. The first one is `Campaign - Eviscerate`. A card says when to take the next one, and one click does it. If the game answers "Failed to load Item Filter", open its Options, tab Game, once: it reads the folder again. Then click again, or pick the filter there.

## The keys

| Key | What it does |
|---|---|
| `F6` | Show or hide the card of the guide |
| `Ctrl + F6` | My build |
| `Ctrl + G` | Mouse on an item: is it part of your build? For a rare item: its figures, and you decide. |
| `Ctrl + D` | Price of the item |
| `Ctrl + Alt + D` | Price of the item, and the panel stays open |
| `Shift + Space` | Settings: place of the guide, size, keys, language, and the tours again |
| `F5` | Go to your hideout |
| `F9` | Back to the characters |

If Exiled Exchange 2 is running, it holds some of these keys: close it, or change the keys in the settings.

## What it does, and what it does not

It reads the log file that the game writes, and the item that you ask about (the same copy as `Ctrl + C`). It does not read the memory of the game, and it never plays for you. It goes online for the prices (the official trade site and poe.ninja), and to see if there is a new version on this page. To stop the second one: `update_automatic = no` in `data\settings.txt`. Your settings stay on your PC.

To remove it: quit from the icon, then delete its folder.

## Thanks

The campaign build comes from FGKorbyn21's guide on Mobalytics. Item lists and trade searches: Exiled Exchange 2 (MIT). Loot filter: NeverSink (MIT). Prices: poe.ninja. Font: Fontin, by Jos Buivenga (exljbris). The licences are in the zip.

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
