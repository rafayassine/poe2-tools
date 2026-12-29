# Sane Exile

*Still sane, exile? Now you are.*

One overlay for Path of Exile 2: what to do in the campaign, what your maps give, what your stash is worth, what to sell, your build, and the price of any item. No account to create, no AI: every figure says where it comes from and when it was read.

**[Download the latest version](../../releases/latest)** (Windows) · [See the site](https://rafayassine.github.io/sane-exile/)

![The menu, page Strategy](images/strategy.png)

## Install

1. Right-click the zip, **Extract All**, in a folder that you keep. Do not start the program from inside the zip.
2. Double-click `SaneExile.exe`. An icon shows up near the clock, maybe under the arrow `^`.
   Windows may say "Windows protected your PC": the program is new and not signed. If you trust the person who gave it to you: **More info**, then **Run anyway**. Never turn your antivirus off for it.
3. In the game: **Options, Graphics, Windowed Fullscreen**. The game must be in English. The map tracker needs a screen of 1920 × 1080.
4. Enter the game with your character. A short tour starts by itself, and you can close it.

**You already have it?** In a town or in your hideout, a card says what is new. Click **Update**: the game stays open, your settings and your progress stay.

**The whole guide comes with it**, in English and in French: click the icon near the clock, then **How it works**. It opens in your browser, without the internet.

## One menu: `Shift + Space`

### Strategy

What to buy, which map to run, how to play it, and what to take as a reward. Six strategies come with it, and you can make yours in pictures. Two searches find your good waystones and tablets in your stash. **Share it** gives a code that anybody can paste: it is only text.

### Build

![The page Build](images/build.png)

Your character, calculated by Path of Building, which comes with the tool: what is missing, what each item brings, and which stats would help the most. **Update my build** says how to give it your character. `Ctrl + G` on an item tries it on the same character, and on a waystone it says what the mods cost you.

![Ctrl + G on a waystone](images/waystone.png)

### Your maps

A counter in the corner says what each map gave you, and how long it took. It compares your bag before and after the map, then your stash has the last word: when you open a tab, what is in it is checked item by item. When something was not seen, it says "at least" instead of guessing.

### Stash

![The page Stash](images/stash.png)

Open your currency, omen, fragment or essence tabs in the game: they are read on your screen, without any search. Each tab has the date of its last reading, and the page says which ones to open again. "Read my stash" asks the trade site for your other public tabs.

### Trade

![The page Trade, tab by tab](images/tab-by-tab.png)

It looks up your rare items on the trade site, slowly enough not to block your own searches, and tells what to sell, what to keep and what goes to the vendor. **Light up** puts a ring around these items in your real stash.

### Loot filter

![The page Loot filter](images/loot-filter.png)

It changes your own filter, the one that you already use, and one click gives back the file of before. Hide what is worth less than you want, at the prices of now. Show, hide, colour or give a sound to each kind of item, or to one item that you copied in the game. No filter yet? The levels of NeverSink come in one click.

## The price of an item: `Ctrl + D`

![A price check](images/price-check.png)

Choose the stats that matter and those to avoid, the item level, the sockets. **Copy regex** gives the same search for the box of your stash.

`F4`, stash open: the good waystones and tablets light up, as you chose in the settings.

![The settings of the maps](images/maps-settings.png)

## The campaign guide

![A card of the guide](images/guide.png)

From level 1 to the maps, with the build guide that you chose. Download the file of a guide (`.build`) from one of the sites that the tool opens: it shows up by itself in **Build**, **My guide**. A guide for a Duelist who plays Eviscerate comes with the tool. A card says what to do in each area, then shrinks when you have read it. `Ctrl + F6` opens your build: skills, gear and passive tree. Click what you have done.

![The guides that you can follow](images/my-guide.png)

![My build at level 17](images/my-build.png)

![The passive tree](images/passive-tree.png)

It also puts the passive trees of your guide in `Documents\My Games\Path of Exile 2`, for the Build Planner of the game. With the Eviscerate guide, it adds five loot filters, each one stricter. If the game answers "Failed to load Item Filter", open its Options, tab Game, once: it reads the folder again.

## The keys

| Key | What it does |
|---|---|
| `Shift + Space` | The menu, with the settings |
| `Ctrl + D` | Price of the item under the mouse |
| `Ctrl + Alt + D` | The same, and the panel stays open |
| `Ctrl + G` | Is this item better than yours? On a waystone: what its mods cost you |
| `F4` | Stash open: light up the good waystones and tablets |
| `F6` | Show or hide the card of the guide |
| `Ctrl + F6` | My build |
| `F5` | Go to your hideout |
| `F9` | Back to the characters |

`Shift + Space` does not answer? Right-click the icon near the clock, then **Open the menu**. If Exiled Exchange 2 is running, it holds some of these keys: close it, or change the keys in the settings.

## What it does, and what it does not

It reads the log file that the game writes, the item that you ask about (the same copy as `Ctrl + C`), and one picture of your screen when you click in your hideout. It does not read the memory of the game, and it never plays, buys or sells for you. It goes online for the prices (the official trade site and poe.ninja), and to see if there is a new version on this page. To stop the second one: `update_automatic = no` in `data\settings.txt`. Your settings, your maps and the pictures stay on your PC.

To remove it: quit from the icon, then delete its folder.

## Thanks

The campaign build comes from FGKorbyn21's guide on Mobalytics. Calculations: Path of Building Community (MIT). Item lists and trade searches: Exiled Exchange 2 (MIT). Loot filter: NeverSink (MIT). Prices: poe.ninja. Font: Fontin, by Jos Buivenga (exljbris). The licences are in the zip.

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
