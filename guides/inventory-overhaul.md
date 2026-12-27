# Father Maow's Inventory Overhaul - the full guide

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3835793300) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 1.5.3, for Build 42

---

Everything the grid does, every button, every key and every option, in one place. Grab a drink, this one's long.

## Getting started

1. Subscribe, enable Father Maow's Inventory Overhaul in Mods, back out, and load or start a save.
1. A thin strip shows up at the top of the screen. Hover or click it to peek, press I to keep it open, or hit the pin button to lock it open.
1. Your inventory is on the left, the selected container on the right. Pick containers in the column on the far right, or roll the mouse wheel over it.
1. Type in a search box (#food, or #food, #tool, or #food -rotten) or click a category to narrow down what's shown.
1. Move stuff by dragging, with modifier-clicks, or with the action buttons, which act on everything currently shown.
1. Star items with K (that keeps them out of drops and bulk moves from your own bags), or pin whole item types to the Favorites tab from the right-click menu.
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

Icons, item names under them (on by default), stack counts, the vanilla tooltip and the vanilla right-click menu. Cells follow your font size by default, so names stay readable whether you play on a laptop or a 4K wall. Want a fixed size? 40, 48, 56, 64, 80 or 96 px.

### What the marks on a cell mean

| Mark | Meaning |
| --- | --- |
| Star | Favorite (vanilla's star). Locked against drops and bulk moves out of your own bags. |
| Small blue square | That item type is pinned to the Favorites tab |
| Green / red bar | Condition |
| Blue bar | Remaining uses, or fluid volume for Build 42 bottles, pots and buckets (shown when not full) |
| Number | Stack size |
| Small icons on the left | Equipped, on the hotbar, broken, frozen, poison |

- **Stack spread bar** - on a stack where the items aren't all the same, the bright part of the bar reaches the worst item and the dim part the best. So one glance tells you if there's a busted one hiding in there.
- Names that don't fit get cut short with "..". On really narrow cells you might only get the dots. That's what bigger cells are for.
- A pane outlines itself green or red while something dragged from elsewhere is over it, so you know before you let go whether it's going in.
- The selected container gets its outline in the world, and hovering a container button outlines that one, same as vanilla, while the grid is open.
- Other mods' marks from vanilla's list show on the cells too - RGM rarity colours on item names, the gold name and slowly pulsing gold frame on WW1 Weapons' unique guns and swords, Lifestyle's yellow invention names and custom furniture names (you can search and sort by those too). Unwanted stuff is still greyed out underneath all that.
- An empty container says "Empty". If your search or filter hides everything, it says "No items match the current search or filter", so you don't panic thinking somebody stole all your shit.

### Items in a stack

The grid's version of vanilla's stack drop-down. Click the count badge (the little arrow and number) and every item in that stack gets its own cell right after the stack, tinted as a group, captioned with whatever sets it apart - condition (72%), remaining uses, fluid volume (0.25L) or food left, best first. Each of those cells works like any other cell - tooltip, select, drag, right-click, double-click, shortcuts, all of it. Click the badge again to fold it back up. Switching containers folds it too. Grab a stack by its badge and it drags like the rest of the icon.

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
- **Sort** - Name, Category, Weight or Count from the drop-down. Weight goes by the whole stack, so ten nails at 0.1 sort as the 1.0 they actually weigh together.
- **Sort direction** - the arrow button next to the drop-down flips it. Up is A to Z, lightest or smallest stack first, down is the other way round. Stuff that ties stays A to Z either way.
- Each side remembers how you sorted it, direction included, the next time you play. The default sort is an option, and changing it sets both sides.

## Favorites and pinned types

- The star button opens the Favorites tab - every starred item (vanilla favorites) plus every item type you pinned.
- Star or unstar with K while hovering an item, or vanilla's own way.
- Pin a type - right-click an item, "Pin type to Favorites tab". Unpin with "Unpin type from Favorites tab". The option shows up in the vanilla inventory too.
- Pinned types are stored either Per character (saved with the survivor, synced in multiplayer) or Global (one list for every save on this PC). Per character lists die with the character. Rest in peace, little list.

## Selecting and moving

- Click selects, Ctrl+click toggles, Shift+Alt+click selects everything from the last cell you clicked to this one, dragging on empty space draws a selection box (hold Ctrl to add to what you have), Ctrl+A selects everything shown.
- Drag the selection to the other side, onto a container button, onto the hotbar, onto the equipped-item HUD, or onto empty screen to drop it on the floor.
- Holding dragged items near the top or bottom edge of a long container scrolls it.
- Shift+right-click opens "How many to move?" so you can type an exact amount.

## Mouse controls

| Input | What happens |
| --- | --- |
| Click | Select |
| Ctrl+click | Toggle in the selection |
| Shift+Alt+click | Select a range, from the last clicked cell to this one |
| Drag on empty grid space | Selection box, Ctrl adds |
| Ctrl+A | Select all shown |
| Drag a selection | Move it to the other side, a container button, the hotbar, the equipped-item HUD, or empty screen (floor) |
| Shift+click | Move the clicked stack to the other side. A generator or a corpse goes into your hands |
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
| Press a bag's button in your column and drag it up or down | Reorder your bags |
| Right-click one of your bags | Reset bag order (also the bag's own menu) |
| Wheel over the grid | Scroll the grid |
| Hover or click the strip | Peek the dock open |
| Pin button / collapse arrow | Lock / unlock the dock |
| Drag in the bottom margin (corner grip or handle bar) | Resize |
| Right-click the top strip | Reset size |
| Shift+click Proximity Inventory's button | Toggle its force select (with Proximity Inventory) |

## Action buttons

These act on what's currently shown after your search, category and Favorites filter, and they show how many items the other side would take. Nothing to do? They grey out. Dock too narrow for all of them? The ones that don't fit wait under More...

| Button | Side | What it does |
| --- | --- | --- |
| Store shown (n) | Yours | Moves the shown items into the selected container |
| Store all | Yours | Vanilla Transfer All |
| Store matching | Yours | Vanilla "transfer same type". Hover it and the items it would store light up green. |
| Drop shown (n) | Yours | Drops the shown items on the floor |
| Take shown (n) | Container | Moves the shown items into whichever bag is selected on your side |
| Take all | Container | Vanilla Loot All |

- Out of your own bags, equipped, hotbar, key-ring and starred items stay put, exactly like vanilla Transfer All. Out of anything else - a corpse, a bag on the ground, a crate - starred stuff comes along, exactly like vanilla Loot All, and Take shown skips the stuff you marked unwanted.
- Drop shown never drops equipped, hotbar or favorite items. Bulk unequip-and-drop was judged way too dangerous, and I stand by that. Sitting in a car with the window shut? Nothing goes out, same as dragging it out.
- Hovering vanilla's Take same type icon highlights the matching items in green too.
- The numbers count what the container or bag on the other side accepts. They don't know how full it is though, so when it fills up the rest stays put, same as vanilla Loot All. A heavy thing (generator, corpse) only gets picked up when it's the one thing shown, same as vanilla Loot All, so that's the only time it's counted. Both numbers recount when you pick another container or bag on the other side, because some of them only take some stuff (your key ring is very picky).
- With SaucedCarts, a cart is never picked up by Take shown or a double-click - you get SaucedCarts' own "can't fit this cart" notice, same as in the vanilla list, and its Push Cart option is how you grab it.

## Vanilla container controls

After its own buttons, each side shows whatever vanilla puts under its window.

Your side gets the buttons from under vanilla's inventory window - Build 42.22's Transfer items of matching types to nearby containers (the little icon, hover it and everything it would move lights up green, click it and your stuff goes to every nearby container that already has that type), plus whatever other mods add there. Vanilla's own Transfer all and same type buttons are left out, since Store all and Store matching already do that.

The container side gets what vanilla puts under the loot window for that container -

- Delete All on trash cans (when the server allows it)
- Stove, microwave, washer, dryer and barbecue toggles and settings
- Campfire fuel, light and put out
- Mannequin outfits
- Trunk lock and close
- Buttons other mods add to that same list

Campfires, fireplaces and barbecues also say how long their fuel lasts, next to the weight (1:35 means an hour and 35 minutes, when there's no room for words). Forgot the propane tank? It tells you that too.

Vanilla's own rules decide what shows and vanilla's own actions do the work. Menus they open appear under the grid's button. Whatever doesn't fit goes under More... Vanilla's own Take all is left out, since the grid already has one.

## The container column

- The container buttons from the vanilla page, mirrored. Click to switch, or roll the wheel over the column to cycle.
- Long columns (a pile of corpses, a fuckton of bags) are clipped and scroll. +n markers at the top and bottom tell you how many containers are out of view. Shift+wheel scrolls the column without switching.
- Quick wheel turns stop at the ends of a long column instead of wrapping around (as vanilla, within 750 ms). A slow turn wraps.
- When the server sets an item limit per container, the status line shows it as (n / limit).
- **Your bags, your order** - press a bag's button in your own column and drag it up or down. A yellow line shows where it'll land. The order is saved with your character (sent to the server in multiplayer), your main inventory always stays on top, a bag you put on later goes to the bottom, and a bag you take off keeps its spot for when you wear it again. Right-click a bag and pick Reset bag order to go back. Only the grid's column changes, the game's own order is left alone.

### Empty containers

- **Show** - everything is listed, like vanilla.
- **Dim and skip** - opened empty containers (looted corpses, empty bags and crates) are greyed out and the wheel skips them. Clicking one still opens it.
- **Hide** - they're left out of the column, but come back while you're dragging items, in case you want to fill one.

Never-opened containers, the floor, Proximity Inventory's container and your own bags are always listed. The game doesn't know a container is empty until somebody opens it, so neither do I.

## Keybinds

Options &gt; Key Bindings &gt; Father Maow's Inventory Overhaul. Rebinds apply without a restart (the mod checks for changes about every 2 seconds).

| Bind | Default | What it does |
| --- | --- | --- |
| Drop hovered item stack | Delete | Drops the stack under the mouse. Skips favorites, equipped and hotbar items, and nothing goes out of a car with the window shut. Only while the pointer is over an item in the open grid. |
| Favorite / unfavorite hovered item | K | Vanilla star on the hovered stack, which keeps it out of drops and bulk moves from your own bags. Only while hovering an item. |
| Focus search box | unbound | Puts the cursor in the search box (grid open) |
| Next container | unbound | Selects the next container |
| Previous container | unbound | Selects the previous container |
| Toggle vanilla inventory | unbound | Switches between the grid and the vanilla windows |
| Toggle inventory (vanilla's own bind) | I | Opens and holds the dock open, or closes it |

The hover keys only do anything while your pointer is over an item in the open grid, so if Delete or K is also bound to something in the game, that keeps working everywhere else. Typing in a search box never triggers them either, so you can search for "kettle" without starring half your bag.

## Mod options

Options &gt; Mods &gt; Father Maow's Inventory Overhaul. 15 options, per player, client side. Apply takes effect without a restart.

| Option | Default | Choices | What it changes |
| --- | --- | --- | --- |
| Use grid inventory | On | On / Off | Off brings the vanilla windows back immediately. The Toggle vanilla inventory key does the same. |
| Window layout | Docked at the top of the screen | Docked / Floating window | A strip that opens on hover, click or I, or a movable window |
| Docked width | Two thirds of the screen | Two thirds / Half the screen / Full width | Starting width of the dock. Dragging the corner overrides it until you change this option. |
| Dock edge | Top | Top / Bottom / Left / Right | Which screen edge the dock sits on. Bottom stays above the hotbar, Left and Right make a tall column. Changing it resets the dragged size. |
| Show the strip while closed | On | On / Off | Off hides the dock completely until you press I |
| Open when hovering the strip | Instantly | Off (click or I only) / Instantly / After a short delay (0.2 s) / After a longer delay (0.5 s) | When hovering opens the dock |
| Close after the mouse leaves | Instantly (about 0.08 s) | Instantly / After 0.3 s / After 1 s / Never | Only for docks opened by hover or click. I or the pin keeps it open, also while aiming. Never closes while dragging, typing or in a menu, and closes at once when you aim. |
| Cell size | Automatic | Automatic (follows the font size) / Small 40 / Medium 48 / Large 56 / Huge 64 / 80 / 96 px | Grid cell size |
| Show item names under icons | On | On / Off | Off gives you a denser grid |
| Pinned favorites storage | Per character | Per character (saved with the survivor, synced in MP) / Global (one list for all saves, this PC only) | Where pinned item types are kept |
| Default sort order | Name | Name / Category / Weight / Count | Used until you sort a side some other way. Changing it sets both sides. |
| Empty containers | Show | Show / Dim and skip / Hide | How opened empty containers appear in the column |
| Focus search box when opening with I | Off | On / Off | Puts the cursor in the search box when you open with I |
| Clear search when closing | On | On / Off | Empties the search when the dock closes |
| Diagnostic log | Off | On / Off | Writes every shortcut click, hover key and move to console.txt (what it moved, or why it moved nothing), plus how long big containers take to refresh. Turn it on when you're reporting a problem. Always on when the game runs in debug mode. |

## Languages

English, Russian, German, French, Spanish and Brazilian Portuguese, 100 strings each. Everything except English is machine-assisted. If yours reads like it was translated by a microwave, tell me on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)) and I'll fix it.

## Multiplayer

- Nothing to configure. The server remembers your pinned favorites and your bag order, and keeps the stuff on the ground honest.
- Ghost items on the ground - the game sometimes takes the wrong item off your screen when somebody picks something up, and then nothing from that tile can be picked up until you relog. The grid catches that. Your own pickup gets put right the moment the server confirms it. Somebody else's gets put right within a second or two while you're looking at the ground.
- It still has to be in the server's mod list, and the server and every player need the exact same files, or the join fails on the game's file check.
- Every move, drop and star goes through the same synced vanilla calls, so server validation, per-container item limits and safehouse rules apply exactly like vanilla.
- Pinned types on Per character are saved with your survivor on the server, and so is the order of your bags. Global is a local list on that PC only.
- Delete All on trash cans follows the server's setting for it.

**Server owners** -

1. Add the Workshop item and the mod ID FatherMaowsInvOverhaul to the server's mod list.
1. Make sure everybody has the same version. That's it. No server config.

## Compatibility

- [Proximity Inventory](https://steamcommunity.com/sharedfiles/filedetails/?id=2847184718) - supported since 1.4.0. Its button is first in the column, and selecting it shows every item in reach. Take all and Take shown pull from the real containers. Force select works - picks in the grid (click, wheel, container keys) are recorded the way its own buttons record them, Shift+click on its button toggles force select, and its container shows the floor controls (Take same type) like vanilla. Its loot controls show up too.
- Mods that add buttons to vanilla's loot-window container controls - shown on the container side. Mods that add buttons under vanilla's inventory window - shown on your side.
- RGM (and so Father Maow's Re-Roll), WW1 Weapons, Lifestyle and Sunshi Cooler System - their marks on items show in the grid, and Sunshi's coolers keep their frozen state up to date in multiplayer while you look at them.
- SaucedCarts - carts are left to its Push Cart option, as in the vanilla list.
- Making a mod that colours or marks items in vanilla's list? The grid has a hook for doing the same on its cells. Hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)) and I'll point you at it.
- Mods that hook vanilla's container button click - the grid's container buttons call the same vanilla handler, so they still fire.
- Mods that use the vanilla player inventory keep working, since the vanilla windows are only hidden.
- What changes in vanilla - the vanilla inventory and loot windows are hidden for player 1 on keyboard and mouse, the I key now toggles the dock, and item right-click menus get the pin / unpin type option (in the vanilla UI too).

## Good to know

- Build 42.22 or newer, checked against 42.22.2. No other mods required.
- Player 1 on keyboard and mouse only. Controller players and split-screen players 2 to 4 keep the vanilla UI. Put the controller down, pick keyboard and mouse, and the grid comes back.
- Food rots, thaws and freezes in the grid like it does in vanilla's list, food in your bags included, and wet clothes you took off dry out.
- Not active in the Tutorial.
- Vanilla 42.20 doesn't draw a 3D preview when you drag out of the inventory, so the grid doesn't either.
- Hide empty containers only knows what your game knows. A container nobody has opened is always listed.
- Huge containers (Proximity Inventory next to a stuffed warehouse, say) don't get rebuilt every second anymore. The grid checks once a second whether anything actually changed and only redoes the work when it did. Condition, uses, litres and weight keep up within a second or so for whatever's on your screen. Stuff you'd have to scroll to catches up every 5 to 30 seconds, longer for big containers.
- Coming from a version before 1.2.0? The mod was renamed and the mod ID changed. Enable it again once in Mods and use FatherMaowsInvOverhaul in server lists. Options, keybinds, pinned favorites and dock size carried over. A layout saved by 1.0 comes back as the floating window size.

That's the lot. Go loot something.

---

## Change notes

### 1.5.3 - Ghost stories, part two

Remember 1.5.2 swearing your pile gets fixed "on the spot"? Yeah... about that. On 42.23 the server never actually tells the mod who picked up what, so that part just sat there doing nothing, and the slower backup check was the only thing cleaning up after the game. My bad. This one does it properly, plus a few small things from the latest once-over.

#### Fixed

- **Your own pickups get fixed for real.** The second the server says your pickup went through, anything of it still lying on your screen is a ghost, and it's gone. If the game ate a different item instead, the mod asks the server about it and it's back a moment later, right where the server has it in the pile. It only asks when something actually went wrong, so a normal looting run sends nothing extra. If that item was next in line for Take shown, hit Take shown again.
- **Somebody else's pickup gets fixed faster.** While you're looking at the ground, or at Proximity Inventory's container, an item the game took off your screen by mistake comes back within a second or two instead of five. Ghosts still wait for a second look before they go, because some mods park their own stuff on the ground for a moment and I'm not deleting that.
- **Take shown takes your starred stuff off corpses and out of bags.** Loot your own corpse and Take shown left all your starred gear on the body. Vanilla Loot All takes it, so now the grid does too, Shift+click and friends included. Starred stuff in your own bags still stays put when you Store shown, Drop or bulk-move, same as vanilla Transfer All.
- **Occupied seats say Occupied.** A car seat with somebody's ass on it now tells you why your stuff won't go there, same as vanilla.
- **No dropping through a shut car window.** Drop shown and the drop key happily threw your stuff out of a closed car. Now the window has to be open, same as dragging it out.
- **The log tells the truth.** The ground line said "after it was picked up" even when another mod just swept the twigs away. It says what actually happened now.

Heads up for server owners - the server and every player need 1.5.3, or joining fails the mod check. Restart the server after the update.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.5.2 - Ghost stories

The fight is over. There's a pile of loot at your feet, you hit Take shown, and your survivor just crouches there... rummaging... forever. You relog, and everything works again. If you play on a server you know exactly what I'm talking about, and I got sick of it too.

Turns out it's the game. When somebody picks an item up, the server doesn't tell you which item left, it just says "number 7 on that tile". If your list is off by one, your game deletes the wrong damn thing. So now there's a ghost on the floor, something real has gone missing, and every pickup after that goes wrong the same way. All it takes is one zombie's hat landing one tile over on your screen.

- **Wrong item gone? Put right on the spot.** The server now says which one actually left, and the mod fixes your pile before you can blink.
- **Ghosts get busted.** While you're looking at the ground, or at Proximity Inventory's container, the mod checks your pile against the server's. Stuff that isn't really there goes away, stuff you couldn't see shows up.
- **No more eternal rummaging.** If the server quietly drops a pickup, your survivor gives up after a moment and gets on with the next item.

Heads up for server owners - the server and every player need 1.5.2, or joining fails the mod check. Restart the server after the update.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.5.1 - The little lies

You take a long drink from a warm water bottle, look down at the grid, and it swears the bottle is still full. It catches up eventually, sure, somewhere between five and thirty seconds later... but that's five to thirty seconds of your own inventory lying to your face. That one was me, I made 1.5.0 a bit too lazy. Here's that, a handful of other small shit, and a few new toys.

#### New

- **Cells grow with your font.** On a 1440p or 4K screen the letters got big and the cells didn't, so half your loot was called "Ri..". Cell size is Automatic now and follows the game's font size. There's an 80 and a 96 px too if you like them chunky. If you'd picked your own size, it stays. If you were on 48 px, that was the old default, so you're on Automatic now - just pick 48 again if you want it back.
- **How long the fire lasts.** Campfires, fireplaces and barbecues tell you right next to their name, even on the closed strip. No more standing in the dark wondering where dinner went.
- **Hot is red, cold is blue.** Same as vanilla's list, just on the cells.
- **It remembers your sort.** Each side, direction included, the next time you play.

#### Fixed

- **Food goes off like it's supposed to.** The grid never told your food that any time had passed. So the steak you left on the counter for a week still said Fresh, right up until you ate it and spent the night regretting it. Now whatever you open ages, thaws and freezes like it does in vanilla's list, food in your bags included, and wet clothes you took off dry out too. Maybe go and look in your fridge... carefully.
- **The stack number got out of the way.** With bigger fonts (1440p and 4K, mostly) the little arrow and number covered most of the icon, and trying to drag a stack by it unfolded the damn thing instead. It stays in its corner now. Drag it and the stack drags, click it and the stack unfolds.
- **Stacks keep up again.** Drink, eat, use or repair something and the bar, the little captions, the weight in the tooltip and the weight sort follow within a second or so for everything on your screen. The big containers are still just as quick as 1.5.0 made them.
- **Take shown counts for the bag you picked.** It moves stuff into whichever bag is selected on your side, but it was counting for your main inventory. So with your key ring selected it promised you a whole crate, and with a backpack selected it offered you a generator and then did fuck all. Now it counts what that bag accepts, and a lone generator gets picked up whatever bag you've got selected. It still can't tell how full the bag is though, so if you run out of room the rest stays put, same as vanilla Loot All.
- **Shift+click picks up generators and corpses.** It used to just stand there and judge you.
- **Buttons that don't fit go under More...** In a narrow dock, or in any language with longer words than English, they ran straight into the weight.
- **Bleach has its skull.** Please keep not drinking it.
- **Keeps its hands to itself.** On a server, pinning a favorite or moving a bag around sent the server a copy of everything every mod had stored on your character, and that could wipe stuff other mods only keep over there. Now it only sends your favorites and your bag order. The ones you already have are still there.
- **The grid survives a controller.** Play a bit on a controller, go back to keyboard and mouse, and the grid comes back with you. No relog.
- **A closed dock does fuck all.** On purpose, this time. It was sorting your loot behind the scenes on every step you took, so walking past a stuffed warehouse is lighter now.
- **No more ghost highlight.** Closing the dock with I while hovering Store matching (or the send to nearby containers button) left green cells behind when you opened it again. Gone.
- **Lifestyle names can be searched.** Called your lamp Gerald? Type gerald and there he is. He sorts under G too.
- **Other mods' marks don't give up.** If RGM, WW1 Weapons, Lifestyle or a Sunshi cooler hiccups once, its marks come back by themselves in a couple of seconds instead of staying gone until you relog.

Needs Build 42.22 or newer, and the mod list says so now.

Heads up for server owners - the server and every player need 1.5.1, or joining fails the mod check. Restart the server after the update.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.5.0 - Everybody else's stuff shows up now

You roll a sick rare axe, the name glows that nice rarity colour in the vanilla list... and in the grid it's plain grey, like every other axe in Knox County. Turns out a bunch of mods paint the vanilla list, and the grid never let them near it. Fixed that, and cleaned up a pile of other shit while I was in there.

- **Other mods' marks show in the grid.** RGM rarity colours on names (Re-Roll results too), WW1 Weapons' gold names and the slowly pulsing gold frame on their uniques, Lifestyle's yellow invention names and custom furniture names. Sunshi's coolers keep their frozen state current in multiplayer while you look at one, instead of sitting there stale until the server answers.
- **Your side gets vanilla's buttons too.** 42.22's transfer items of matching types to nearby containers is on your side now (the little icon after Drop shown, hover it to see what it'd move), plus whatever other mods put under the inventory window.
- **Sort both ways.** There's an arrow next to the sort box that flips the order. Weight now goes by the whole stack, so ten nails sort as the 1.0 they actually weigh, not 0.1. Hitting Apply in the options doesn't reset your sort anymore either.
- **Take shown counts what it moves.** It used to count a generator it was never going to touch. Now a heavy thing only counts when it's the one thing shown and you'd actually pick it up, same as Loot all. Store shown recounts when you pick another container.
- **SaucedCarts carts** aren't grabbed by a double-click or Take shown anymore - you get SaucedCarts' own notice, same as the vanilla list, and Push Cart does the job.
- **Big containers stopped hitching.** The grid used to rebuild everything once a second, which with Proximity Inventory next to a stuffed warehouse was a lot of work for nothing. Now it checks once a second whether anything actually changed and only redoes the work when it did. Also, sorting about a thousand different items could straight up crash the sort - it doesn't now.
- **Quieter console.** The shortcut log lines from 1.4.2 are behind a new option, Diagnostic log (off). Turn it on when you're reporting a problem.
- Shift+Alt+click selects a range, by the way. Shift+click alone is the quick move, and the old docs lied about that. Sorry.

Heads up for server owners - the server and every player need 1.5.0, or joining fails the mod check. Restart the server after the update.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.4.1 - Put your damn bags where you want them

You know the ritual. You're crouched behind a gas station counter at 3am, sweating through your shirt, taking off every bag you own so you can put them back on in exactly the right order - fanny pack, then backpack, then duffel - just so the container column lines up the way your brain wants it. Every. Single. Time.

Fuck that. Not anymore.

- Grab a bag's button in your container column and drag it up or down. A yellow line shows where it'll land, let go and it's there. A normal click still just opens the bag.
- The order sticks with your character, and in multiplayer it gets sent to the server, so it's still there after a relog.
- Your main inventory always stays on top. A bag you put on later goes to the bottom, same as vanilla, and a bag you take off keeps its spot for when you wear it again.
- Changed your mind? Right-click a bag and hit **Reset bag order**.
- Dragging a bag (or a pile of items) near the top or bottom of a long container column scrolls it now, wherever your mouse is on the column.

Only the grid's column changes. The game's own inventory order is left alone, so crafting and everything else that reads it works exactly like before.

Heads up for server owners - the server and every player need 1.4.1, or joining fails the mod check. Restart the server after the update.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).
