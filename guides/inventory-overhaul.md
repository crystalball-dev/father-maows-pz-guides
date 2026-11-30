# Father Maow's Inventory Overhaul - the full guide

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3835793300) - [All guides](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

---

Everything the grid does, every button, every key and every option, in one place. Version 1.4.0. Grab a drink, this one's long.

## Getting started

1. Subscribe, enable Father Maow's Inventory Overhaul in Mods, back out, and load or start a save.
1. A thin strip shows up at the top of the screen. Hover or click it to peek, press I to keep it open, or hit the pin button to lock it open.
1. Your inventory is on the left, the selected container on the right. Pick containers in the column on the far right, or roll the mouse wheel over it.
1. Type in a search box (#food, or #food, #tool, or #food -rotten) or click a category to narrow down what's shown.
1. Move stuff by dragging, with modifier-clicks, or with the action buttons, which act on everything currently shown.
1. Star items with K (that protects them from drops and bulk moves), or pin whole item types to the Favorites tab from the right-click menu.
1. Tweak the layout, edge, width, cell size and timing in Options &gt; Mods, and bind the optional keys in Options &gt; Key Bindings.
1. Want the vanilla windows back? Untick Use grid inventory, or bind and press Toggle vanilla inventory. Instant, no restart, no hard feelings.

## The dock

The default layout. A thin strip, centred, kept clear of the equipped-item HUD on the left. On the left it shows your carried weight (red when you're over capacity), on the right the selected container and its weight, and in the middle a hint - "Hover or click to open - I keeps it open". It also has the vanilla pin button and an X.

### Opening and closing

- **Keep it open** - press I or the HUD inventory button. I again closes it.
- **Peek** - move the mouse onto the strip, or click it. It opens at once and closes as soon as you move off, click somewhere else or aim, exactly like the vanilla inventory does.
- **Lock it open** - the vanilla pin button in the strip. While it's locked the button turns into the vanilla collapse arrow, and clicking that unlocks it. The lock is remembered between sessions, and a locked dock starts open. Only the pin locks. Picking a container never does.
- **Close** - I, or the X. The X closes it but the lock stays on.
- An unlocked dock never closes on you while you're dragging items, typing in a search box, or using a context menu or the quantity dialog. It does close at once when you aim or click outside it.
- Clicking a container in the world (or opening a car trunk) opens the dock, unlocked, on that container. It closes on its own about 2 seconds after the mouse stays away, or when you click somewhere else, like vanilla's loot window.
- Dragging an item onto the closed strip opens the dock so you can drop it inside.
- The container open and close sounds play when the grid opens and closes. Small thing, but it'd feel wrong without them.

### Size and edge

- Resize by pressing in the bottom margin of the open window and dragging. The corner grip changes width and height (the dock stays centred), the handle bar in the middle of the bottom edge changes only the height.
- The size is remembered. Right-click the top strip and pick Reset size to go back to the default.
- Dock edge is an option - **Top** (default), **Bottom** (stays above the hotbar, opens upward, resize handle on its top edge, corner grip top-right), **Left** or **Right** (a tall column with your inventory above the container, clear of the equipped-item HUD and the moodles, corner grip on the inner side).
- Changing the edge resets the size you dragged. The floating window isn't affected.
- Don't want a dock at all? Set Window layout to Floating window and you get a normal movable window instead.

## The grid

Icons, item names under them (on by default), stack counts, the vanilla tooltip and the vanilla right-click menu. Cells come in 40, 48, 56 or 64 px (48 by default).

### What the marks on a cell mean

| Mark | Meaning |
| --- | --- |
| Star | Favorite (vanilla's star). Locked against drops and bulk moves. |
| Small blue square | That item type is pinned to the Favorites tab |
| Green / red bar | Condition |
| Blue bar | Remaining uses, or fluid volume for Build 42 bottles, pots and buckets (shown when not full) |
| Number | Stack size |
| Small icons on the left | Equipped, on the hotbar, broken, frozen, poison |

- **Stack spread bar** - on a stack where the items aren't all the same, the bright part of the bar reaches the worst item and the dim part the best. So one glance tells you if there's a busted one hiding in there.
- Names that don't fit get cut short with "..". On really narrow cells you might only get the dots. That's what bigger cells are for.
- A pane outlines itself green or red while something dragged from elsewhere is over it, so you know before you let go whether it's going in.
- The selected container gets its outline in the world, and hovering a container button outlines that one, same as vanilla, while the grid is open.
- An empty container says "Empty". If your search or filter hides everything, it says "No items match the current search or filter", so you don't panic thinking somebody stole all your shit.

### Items in a stack

The grid's version of vanilla's stack drop-down. Click the count badge (the little arrow and number) and every item in that stack gets its own cell right after the stack, tinted as a group, captioned with whatever sets it apart - condition (72%), remaining uses, fluid volume (0.25L) or food left, best first. Each of those cells works like any other cell - tooltip, select, drag, right-click, double-click, shortcuts, all of it. Click the badge again to fold it back up. Switching containers folds it too.

## Search, categories and sorting

Two search boxes, one per side. The placeholder says "Search... (#category)", and the tooltip explains the rules if you forget.

| You type | You get |
| --- | --- |
| hammer | Anything with hammer in the name |
| #food | Only the Food category |
| can #food | Several words must all match - food with "can" in the name |
| #food, #tool | Commas are "or" - food and tools |
| can #food, water | Canned food, plus anything named water |
| #food -rotten | A minus hides matches - food that isn't rotten |
| -#junk | On its own - everything except junk |

- **Category bar** - built from the items actually there, with All to reset. Categories that don't fit go under More... (and if the active one is hidden in there, the More... button shows it). The category is vanilla's own display category, the same thing vanilla's Category column shows.
- **Sort** - Name, Category, Weight or Count from the drop-down. The default is an option, applied when a game loads.

## Favorites and pinned types

- The star button opens the Favorites tab - every starred item (vanilla favorites) plus every item type you pinned.
- Star or unstar with K while hovering an item, or vanilla's own way.
- Pin a type - right-click an item, "Pin type to Favorites tab". Unpin with "Unpin type from Favorites tab". The option shows up in the vanilla inventory too.
- Pinned types are stored either Per character (saved with the survivor, synced in multiplayer) or Global (one list for every save on this PC). Per character lists die with the character. Rest in peace, little list.

## Selecting and moving

- Click selects, Ctrl+click toggles, dragging on empty space draws a selection box (hold Ctrl to add to what you have), Ctrl+A selects everything shown.
- Drag the selection to the other side, onto a container button, onto the hotbar, onto the equipped-item HUD, or onto empty screen to drop it on the floor.
- Holding dragged items near the top or bottom edge of a long container scrolls it.
- Shift+right-click opens "How many to move?" so you can type an exact amount.

## Mouse controls

| Input | What happens |
| --- | --- |
| Click | Select |
| Ctrl+click | Toggle in the selection |
| Drag on empty grid space | Selection box, Ctrl adds |
| Ctrl+A | Select all shown |
| Drag a selection | Move it to the other side, a container button, the hotbar, the equipped-item HUD, or empty screen (floor) |
| Shift+click | Move the clicked stack to the other side |
| Alt+click | Move one item |
| Ctrl+right-click | Move half the stack |
| Shift+right-click | Move a chosen number (type the amount) |
| Ctrl+Shift+click | Move every item of that type in the container |
| Double-click (container item) | Grab the whole stack. Shift+double-click also wears clothing |
| Double-click (your item) | Vanilla's contextual action - equip, wear, eat |
| Right-click | Vanilla context menu, every vanilla option |
| Click the count badge | Expand or fold the items in a stack |
| Click a container button / wheel over the column | Switch container |
| Shift+wheel over the column | Scroll the column without switching |
| Wheel over the grid | Scroll the grid |
| Hover or click the strip | Peek the dock open |
| Pin button / collapse arrow | Lock / unlock the dock |
| Drag in the bottom margin (corner grip or handle bar) | Resize |
| Right-click the top strip | Reset size |
| Shift+click Proximity Inventory's button | Toggle its force select (with Proximity Inventory) |

## Action buttons

These act on what's currently shown after your search, category and Favorites filter, and they show how many items they'd move. Nothing to do? They grey out.

| Button | Side | What it does |
| --- | --- | --- |
| Store shown (n) | Yours | Moves the shown items into the selected container |
| Store all | Yours | Vanilla Transfer All |
| Store matching | Yours | Vanilla "transfer same type". Hover it and the items it would store light up green. |
| Drop shown (n) | Yours | Drops the shown items on the floor |
| Take shown (n) | Container | Moves the shown items to you |
| Take all | Container | Vanilla Loot All |

- Equipped, hotbar, key-ring, favorite and (when taking) unwanted items are skipped, exactly like vanilla Loot All and Transfer All.
- Drop shown never drops equipped, hotbar or favorite items. Bulk unequip-and-drop was judged way too dangerous, and I stand by that.
- Hovering vanilla's Take same type icon highlights the matching items in green too.

## Vanilla container controls

After its own buttons, the container side shows whatever vanilla puts under the loot window for that container -

- Delete All on trash cans (when the server allows it)
- Stove, microwave, washer, dryer and barbecue toggles and settings
- Campfire fuel, light and put out
- Mannequin outfits
- Trunk lock and close
- Buttons other mods add to that same list

Vanilla's own rules decide what shows and vanilla's own actions do the work. Menus they open appear under the grid's button. Whatever doesn't fit goes under More... Vanilla's own Take all is left out, since the grid already has one.

## The container column

- The container buttons from the vanilla page, mirrored. Click to switch, or roll the wheel over the column to cycle.
- Long columns (a pile of corpses, a fuckton of bags) are clipped and scroll. +n markers at the top and bottom tell you how many containers are out of view. Shift+wheel scrolls the column without switching.
- Quick wheel turns stop at the ends of a long column instead of wrapping around (as vanilla, within 750 ms). A slow turn wraps.
- When the server sets an item limit per container, the status line shows it as (n / limit).

### Empty containers

- **Show** - everything is listed, like vanilla.
- **Dim and skip** - opened empty containers (looted corpses, empty bags and crates) are greyed out and the wheel skips them. Clicking one still opens it.
- **Hide** - they're left out of the column, but come back while you're dragging items, in case you want to fill one.

Never-opened containers, the floor, Proximity Inventory's container and your own bags are always listed. The game doesn't know a container is empty until somebody opens it, so neither do I.

## Keybinds

Options &gt; Key Bindings &gt; Father Maow's Inventory Overhaul. Rebinds apply without a restart (the mod checks for changes about every 2 seconds).

| Bind | Default | What it does |
| --- | --- | --- |
| Drop hovered item stack | Delete | Drops the stack under the mouse. Skips favorites, equipped and hotbar items. Only while the pointer is over an item in the open grid. |
| Favorite / unfavorite hovered item | K | Vanilla star on the hovered stack, which protects it from drops and bulk moves. Only while hovering an item. |
| Focus search box | unbound | Puts the cursor in the search box (grid open) |
| Next container | unbound | Selects the next container |
| Previous container | unbound | Selects the previous container |
| Toggle vanilla inventory | unbound | Switches between the grid and the vanilla windows |
| Toggle inventory (vanilla's own bind) | I | Opens and holds the dock open, or closes it |

The hover keys only do anything while your pointer is over an item in the open grid, so if Delete or K is also bound to something in the game, that keeps working everywhere else. Typing in a search box never triggers them either, so you can search for "kettle" without starring half your bag.

## Mod options

Options &gt; Mods &gt; Father Maow's Inventory Overhaul. 14 options, per player, client side. Apply takes effect without a restart.

| Option | Default | Choices | What it changes |
| --- | --- | --- | --- |
| Use grid inventory | On | On / Off | Off brings the vanilla windows back immediately. The Toggle vanilla inventory key does the same. |
| Window layout | Docked at the top of the screen | Docked / Floating window | A strip that opens on hover, click or I, or a movable window |
| Docked width | Two thirds of the screen | Two thirds / Half the screen / Full width | Starting width of the dock. Dragging the corner overrides it until you change this option. |
| Dock edge | Top | Top / Bottom / Left / Right | Which screen edge the dock sits on. Bottom stays above the hotbar, Left and Right make a tall column. Changing it resets the dragged size. |
| Show the strip while closed | On | On / Off | Off hides the dock completely until you press I |
| Open when hovering the strip | Instantly | Off (click or I only) / Instantly / After a short delay (0.2 s) / After a longer delay (0.5 s) | When hovering opens the dock |
| Close after the mouse leaves | Instantly (about 0.08 s) | Instantly / After 0.3 s / After 1 s / Never | Only for docks opened by hover or click. I or the pin keeps it open, also while aiming. Never closes while dragging, typing or in a menu, and closes at once when you aim. |
| Cell size | Medium (48 px) | Small 40 / Medium 48 / Large 56 / Huge 64 px | Grid cell size |
| Show item names under icons | On | On / Off | Off gives you a denser grid |
| Pinned favorites storage | Per character | Per character (saved with the survivor, synced in MP) / Global (one list for all saves, this PC only) | Where pinned item types are kept |
| Default sort order | Name | Name / Category / Weight / Count | Applied when a game loads |
| Empty containers | Show | Show / Dim and skip / Hide | How opened empty containers appear in the column |
| Focus search box when opening with I | Off | On / Off | Puts the cursor in the search box when you open with I |
| Clear search when closing | On | On / Off | Empties the search when the dock closes |

## Languages

English, Russian, German, French, Spanish and Brazilian Portuguese, 91 strings each. Everything except English is machine-assisted. If yours reads like it was translated by a microwave, tell me on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)) and I'll fix it.

## Multiplayer

- Client-side only. No server code, no custom network packets, nothing to configure.
- It still has to be in the server's mod list, and the server and every player need the exact same files, or the join fails on the game's file check.
- Every move, drop and star goes through the same synced vanilla calls, so server validation, per-container item limits and safehouse rules apply exactly like vanilla.
- Pinned types on Per character are saved with the player and sent to the server the same way vanilla sends hotbar data. Global is a local list on that PC only.
- Delete All on trash cans follows the server's setting for it.

**Server owners** -

1. Add the Workshop item and the mod ID FatherMaowsInvOverhaul to the server's mod list.
1. Make sure everybody has the same version. That's it. No server config.

## Compatibility

- [Proximity Inventory](https://steamcommunity.com/sharedfiles/filedetails/?id=2847184718) - supported since 1.4.0. Its button is first in the column, and selecting it shows every item in reach. Take all and Take shown pull from the real containers. Force select works - picks in the grid (click, wheel, container keys) are recorded the way its own buttons record them, Shift+click on its button toggles force select, and its container shows the floor controls (Take same type) like vanilla. Its loot controls show up too.
- Mods that add buttons to vanilla's loot-window container controls - shown on the container side.
- Mods that hook vanilla's container button click - the grid's container buttons call the same vanilla handler, so they still fire.
- Mods that use the vanilla player inventory keep working, since the vanilla windows are only hidden.
- What changes in vanilla - the vanilla inventory and loot windows are hidden for player 1 on keyboard and mouse, the I key now toggles the dock, and item right-click menus get the pin / unpin type option (in the vanilla UI too).

## Good to know

- Build 42 only. Built on 42.20.4, checked against 42.22.2. No other mods required.
- Player 1 on keyboard and mouse only. Controller players and split-screen players 2 to 4 keep the vanilla UI.
- Not active in the Tutorial.
- Vanilla 42.20 doesn't draw a 3D preview when you drag out of the inventory, so the grid doesn't either.
- Hide empty containers only knows what your game knows. A container nobody has opened is always listed.
- Coming from a version before 1.2.0? The mod was renamed and the mod ID changed. Enable it again once in Mods and use FatherMaowsInvOverhaul in server lists. Options, keybinds, pinned favorites and dock size carried over. A layout saved by 1.0 comes back as the floating window size.

That's the lot. Go loot something.
