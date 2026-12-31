# Sane Exile

*Still sane, exile? Now you are.*

A free overlay for Path of Exile 2. Press a key over the game to see what an item is worth, whether it beats yours, what your maps made and what to sell. There is no account to create and no AI inside, and each figure says where it comes from and when it was read.

**[Download the latest version](../../releases/latest)** (Windows) · [See the site](https://rafayassine.github.io/sane-exile/)

![The menu, page Strategy](images/strategy.png)

## Install

1. Right-click the zip, **Extract All**, in a folder that you keep. Do not start the program from inside the zip.
2. Double-click `SaneExile.exe`. An icon shows up near the clock, maybe under the arrow `^`.
   Windows may say "Windows protected your PC", because the program is new and not signed. If you trust it, click **More info**, then **Run anyway**. Never turn your antivirus off for it.
3. In the game: **Options, Graphics, Windowed Fullscreen**. The game must be in English. The map tracker needs a screen of 1920 × 1080.
4. Enter the game with your character. A short tour starts by itself, and you can close it.

**You already have it?** In a town or in your hideout, a card says what is new. Click **Update**: the game stays open, your settings and your progress stay.

**The whole guide comes with it**, in English and in French: click the icon near the clock, then **How it works**. It opens in your browser, without the internet.

## One menu: `Shift + Space`

### Strategy

It shows what to buy for your next ten maps, which map to run, how to play it and what to take as a reward. After a few maps, you see what the strategy really pays you. You make your own with pictures, or you paste the code of a friend, which is only text. Two searches find your good waystones and tablets in your stash.

### Build

![The page Build](images/build.png)

Path of Building calculates your character, and it comes with the tool. **Update my build** says how to give it yours.

**What to improve** lists what you can change, with the most that each could give you: items, gems, points of the tree and quest rewards. **Best first** puts the biggest gain at the top. Open an item, type a budget and press **Find**: in a few seconds to two minutes, the tool reads real offers, tries them on your character and shows those that beat what you wear. You can also open the same search on the trade site, in your browser.

`Ctrl + G` on an item tries it on the same character. On a waystone, it says how much damage and survival each mod takes from you.

![Ctrl + G on a waystone](images/waystone.png)

### Craft

![The page Craft](images/craft.png)

Copy an item in the game with `Ctrl + C`, then try any currency on it. You work on a copy, so the real item does not change. **I want mods** looks for the cheapest way to the mods that you choose, with its chances and its average cost. **All mods** shows everything that the item can have, and **Learn** explains every currency of the game. The chances are estimates made by players, because the game does not tell them. When nobody knows, the page says "chance unknown".

### Your maps

A counter in the corner says what each map gave you, how long it took, and what you make in an hour. It compares your bag before and after the map. When you open a stash tab afterwards, it checks the result item by item. When it could not see something, it says "at least".

### Stash

![The page Stash](images/stash.png)

Open your currency, omen, fragment or essence tabs in the game, and the tool counts them at the prices of the day. Each tab has the date of its last reading, and the page says which ones to open again. **Read my stash** asks the trade site for your other public tabs.

### Trade

![The page Trade, tab by tab](images/tab-by-tab.png)

It looks up your rare items on the trade site, slowly enough to leave room for your own searches. Then it draws each tab with what to sell, what to keep and what goes to the vendor. **Light up** puts a ring around these items in your real stash. A full stash takes a few hours, and you can play meanwhile.

Once, for each tab to sort: make it public, and paste your price after its name (page Trade, **Options**, **Copy**). For example `Loot ~price 1403 divine`. The trade site shows no stash to a tool that does not log in, and this one never does, so it searches that price instead. Yours is your own, and too high for anybody to buy. An item that you price yourself keeps its price.

### Loot filter

![The page Loot filter](images/loot-filter.png)

It changes your own filter, the one that you already use, and one click gives back the file of before. Hide what is worth less than you want, at the prices of now. Show, hide, colour or give a sound to each kind of item, or to one item that you copied in the game. No filter yet? The levels of NeverSink come in one click.

## The price of an item: `Ctrl + D`

![A price check](images/price-check.png)

Choose the stats that matter and those to avoid, the item level and the sockets. The first ten offers come first, and **Read the next ones** reads more. **Copy regex** gives the same search for the box of your stash.

At a Ritual, the same key puts a price on every reward of the page.

Since 30 December 2026, the trade site refuses heavy searches from anybody who is not logged in. The tool keeps its searches light enough. When it has to leave out a few stats, it shows which ones.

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

It reads the log file that the game writes, the item that you ask about (the same copy as `Ctrl + C`), and one picture of your screen when you click in your hideout. It does not read the memory of the game, and it never plays, buys or sells for you.

Grinding Gear Games does not approve any tool, so nobody can promise you that one is allowed. Like other price checkers, this one uses the searches of the trade site itself, which Grinding Gear Games has not approved. A price check sends one search when you press the key. Sorting your stash sends many, slowly, and only when you ask for it. Sorting by itself during your maps is off until you turn it on: Grinding Gear Games wrote that automation is against its terms.

It goes online for the prices (the official trade site and poe.ninja), and to see if there is a new version on this page. To stop the second one: `update_automatic = no` in `data\settings.txt`. Your settings, your maps and the pictures stay on your PC.

To remove it: quit from the icon, then delete its folder.

## Thanks

The campaign build comes from FGKorbyn21's guide on Mobalytics. Calculations: Path of Building Community (MIT). Item lists and trade searches: Exiled Exchange 2 (MIT). Loot filter: NeverSink (MIT). Prices: poe.ninja. Craft: the lists of mods come from [poe2db](https://poe2db.tw) (CC BY-NC-SA 3.0) and [RePoE](https://github.com/repoe-fork/poe2) (MIT). Their weights were measured by Krakenbul and the players of the Prohibited Library, and published by poe2db and [Craft of Exile](https://www.craftofexile.com). Font: Fontin, by Jos Buivenga (exljbris). The licences are in the zip.

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
