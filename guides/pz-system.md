# Father Maow's PZ System - the full guide

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3847959769) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 0.2.1, for Build 42

---

Everything the description didn't have room for - every item, every recipe, the whole progression step by step, every terminal button, all 28 sandbox options, and exactly how the network behaves and where it stops.

It runs on my server with four active players, and it gets hotfixed whenever they break shit or I spot something that could work better. Recipe costs and timings move with that, so check back after updates. If something is off, tell me on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

---

## What's new in 0.2.1

- **Your bags are in the terminal.** A column of icons on the right, the same ones your inventory window has - main inventory, every bag you wear or hold, key rings, and All. Pick one, and Store takes out of it and Fetch puts into it.
- **Two of the same bag in storage don't confuse Fetch all anymore.** It used to empty one and ignore the other.

## What was new in 0.2.0

- **Fetch and Store don't quit on you anymore.** Quick clicks or a step sideways could throw out everything you had queued until you reopened the window. Now you can click as fast as you like and walk around while it works.
- **Store all stores the stack you picked**, not your whole inventory. Store everything is its own button, and it asks first.
- **Double-click moves 1, Shift+click the whole stack**, on both sides.
- **Drop boxes** - a crate that puts away whatever you dump in it.
- **Pick one container** to look at, fetch from or store into, and see how full it is.
- **Pack crates** empties your emptiest crates into the others, and Store fills crates up instead of spreading things around.

## What was new in 0.1.8

- **Dispatch really uses fuel with LG Extended Electricity.** LG lights buildings from generators way across the yard, and the mod used to find none of them, so every trip was free. Now the generator lighting the controller pays, 0.1% of a tank per trip.
- **Every craft in a batch pays the same as the first** - tube jam roll, dispatch fuel and the carry limit. If you can't carry the next craft's ingredients, you're told, and nothing is used up or lost.
- **Ledgers say "Workshop"** for a workshop with no name of its own, instead of a raw code. Old books too.
- **A crate that fills up during Store says so.**

## What was new in 0.1.7

- **You can actually craft the tubes and kits on a server.** The bar filled, the sparks flew, and nothing came out, because the server never learned the recipes. Works now, right from login, Easy Mode and the magazine included.
- **Every trip runs on a server, not just the first.** Store all, Tidy up, Fetch from three different crates, a craft waiting for its ingredients - they all used to quit after one trip.
- **The 600 line limit on ledgers is dead.** Write down the whole damn county if you want. The pages live in the world save now instead of on the book, so a fat ledger doesn't bloat your character anymore, and your old ledgers move over on their own.
- **Pause a Keep stocked rule.** Click the box in front of it and you can empty that drawer without the terminal stuffing it right back.
- **Store fills Keep stocked containers first**, up to what the rule wants. The rest goes where it always went.
- **You get a warning before a workshop comes down.** What's fitted, and whether the kits go to you or land on the floor for everyone.
- **Crafting stays at the bench.** Your character doesn't jog over to the shelf an ingredient is on anymore, and borrowed tools go back where they came from on servers too.
- **Furniture with something in it doesn't turn.** If a trip drops something into the crate while you're spinning it, you get told instead of the crate eating it. And stuff on its way to furniture that just left stays in your pockets.
- **Tidy up leaves Keep stocked alone.** They used to undo each other's work all day.
- **Rotating a workshop doesn't delete it.** The game turns furniture by picking it up and putting a new one down, and the new one knew nothing about your workshop, its rules or its kits. Now everything stays right where it was. Labels on ordinary shelves survive a spin too.
- **Raiders don't pocket your kits anymore.** If somebody without access to your claim takes your workshop down, the kits drop on the ground right there instead of straight into their inventory.
- **Two terminals stopped fighting over the same nails.** If both keep 20 and you own 30, they used to steal from each other every half hour, forever, with noise and fuel every time. Now a shelf another terminal keeps stocked only gives what it has to spare.
- **Automatic restock minds its own claim.** A neighbour's claimed crate on the other side of the wall is the neighbour's.
- **Nothing gets lost in the tubes.** If an item can't go where it was sent, it stays where it was.
- **A build the game refuses** doesn't drag the planks over to you anymore.

### Earlier updates

- **0.1.6** - building next to a workshop, kits come back, Fetch knows what you can carry, Keep stocked runs on its own, bags in storage count, big bases hold together through unloaded parts of the map, and single player gets tubes and dispatch outside buildings.
- **0.1.5** - Tidy up, container labels, Keep stocked, the Crafting button, Fetch the list, sending stuff to another workshop, the Tube Compressor, tube runs with bends, Trace this line, tube jams and dispatch fuel use.
- **0.1.4** - the ledger keeps several workshops, Walk there, distance hints, a live check, By item, the gather list, Look up in ledger, and the Workshops for Pussies magazine.
- **0.1.3** - the ledger and terminal search like Father Maow's Inventory Overhaul.
- **0.1.2** - crafting at a workshop actually finishes.
- **0.1.1** - real recipe costs, Easy Mode, and big furniture works as one workshop.

---

## How the network works

### The workshop

Right-click any table, counter, workbench, surface or container object and choose **Workshop &gt; Set up workshop here**. That piece of furniture is now a workshop, and crafting near it can use every container within its reach on that floor.

- **Reach** is a square on the workshop's own floor - 4 tiles out in every direction by default, so a 9x9 square. Organized characters get 6 tiles (13x13), Disorganized get 3 (7x7). All three are sandbox options.
- Reach is measured from the nearest tile of the furniture, so a 2-tile desk or a 2x2 table counts as one workshop, and its reach box is bigger to match.
- You have to **stand within 2 tiles** of a workshop, same floor, for the network to be available at all (sandbox option, 1-5).
- Reach goes **through interior walls** by default, for odd-shaped rooms and the closet next door. A sandbox option locks it to the workshop's own room instead.
- Workshops never need power, and work anywhere, inside or outside a building or claim.
- Containers already in the vanilla loot pane (the ones right next to you) are left to vanilla. The network only handles the ones further away.
- Every crafting screen sees the network - the crafting window, an item's right-click menu, and the Build menu.

### Bags in storage

A bag or box sitting inside a container in reach is part of the network too, a few levels deep (a bag in a bag in a crate counts). Crafting, the terminal, the ledger, Fetch and Fetch the list all see inside it. Store, Tidy up and Keep stocked never take anything out of a bag or put anything in, so your go-bag stays packed exactly how you left it. Keeping a crate out of the workshop keeps the bags in it out too.

Items lying on the floor and vehicle trunks are not part of the network.

### Trips - how items get to you

When a recipe uses something from a network container, it doesn't teleport. It arrives on a timed trip, and the item shows "Fetching" while it's on the way. Ingredients from one shelf for one recipe travel together, in one trip.

Tools the recipe borrowed get sent back to the container they came from the same way. Disorganized characters leave tools wherever they set them down, same rule as vanilla. Somewhere in Knox County there's a hammer in a fridge, and honestly, that's a system.

**Trip length** = Time per trip (25) + Extra time per item (4) for every item after the first + travel cost.

- Travel cost is 0 for your own workshop's reach.
- Over tubes - 2 per tile of tube between the two workshops, plus 12 per floor. Half the time per tile on a line with a Tube Compressor.
- Over dispatch - 1 per tile of straight-line distance, plus 12 per floor.
- Moodles and traits that slow your actions slow trips too.
- 25 units is about half a second at normal speed.

Worked examples, at default settings - (3 items off a shelf in your own workshop's reach - 25 + 4 + 4 = 33 units, so, a bit over half a second. The same 3 items from a workshop 40 tiles of tube away and one floor up - 25 + 8 + 80 + 12 = 125 units, roughly two and a half seconds. Over dispatch, 30 tiles away in a straight line and two floors up - 25 + 8 + 30 + 24 = 87 units.)

If a container can be reached through more than one link, the cheapest one is used.

Anything coming to you stops at what you can carry - the same limit vanilla uses when you drag stuff into your inventory. The server checks it again item by item, and you get "You can't carry N of them" for the rest.

Only the first craft of a batch gets timed trips. For the later crafts, recipes that can be done from the floor and builds from the Build menu, the ingredients come over right before with no trip time, still making the noise at the far end, rolling for a tube jam and burning dispatch fuel like a trip. For crafts, only what you can carry comes over - you're told about the rest, and that craft makes nothing and uses nothing up. Tools brought over that way stay in your inventory.

### Keeping a container out

**Workshop &gt; Keep this out of the workshop** on any container, and crafting and the terminal will not touch it. **Let the workshop use this** undoes it. Both options only show up while you're at a workshop, or on a container that's already excluded, so your ordinary looting menus stay clean.

### Where a network stops

- A network never reaches past the safehouse claim or map building its workshop stands in. Tubes and dispatch only work inside one.
- With Jeeve's Claims, a claim includes its yard padding and custom or plot claims on player-built land.
- Single player has no claims, so a workshop outside a map building gets a square 30 tiles out from it in every direction, on every floor, instead (sandbox option, 0 turns it off). In multiplayer a workshop outside both a claim and a building gets Tier 1 only.
- Tube lines keep working through parts of the map the server hasn't loaded. A workshop whose own area isn't loaded can't lend you its containers, though, because they aren't there yet.

---

## Items

Seven items. Six are crafted, and the magazine is rare loot.

| Item | Tier | What it's for | Weight | Where it comes from |
| --- | --- | --- | --- | --- |
| Inventory Ledger | 2 | Update it at a workshop to write down what the storage holds and where. Read it anywhere. | 0.2 | Crafted |
| Pneumatic Tube Section | 3 | One tile of tube. Carrying these shows existing tubes on the floor and lets you start a run. | 0.4 | Crafted, 2 per recipe (4 on Easy Mode). Given back when tubes are removed |
| Pneumatic Tube Riser | 3 | Carries a tube line up to the floor above. | 1.5 | Crafted. Given back when removed |
| Tube Station Kit | 3 | Fit to a workshop so tube runs can connect to it. | 4.0 | Crafted. Given back when removed |
| Warehouse Terminal Kit | 4 | Fit to a workshop for a powered terminal that searches, fetches and stores across the whole network. | 3.0 | Crafted. Given back when removed |
| Dispatch Controller Kit | 5 | Fit to a workshop. While powered, every workshop in the claim or building links without tubes. | 6.0 | Crafted. Given back when removed |
| Workshops for Pussies | - | A dog-eared hobbyist magazine. Reading it swaps your tube section, riser and kit recipes for the cheap versions, for keeps. | 0.5 | Rare loot |

A Tube Compressor isn't its own item - it's a vanilla Blower Fan fitted to a station, and the fan comes back when you take it off.

---

## Crafting

Six recipes. None of them needs a workbench or a crafting station, any surface does. Times are the recipe's own time values in game units. "Pipe" means Iron Pipe or Lead Pipe, any mix. "Saw" means any saw, small saw or metal saw, and it can't be broken. Same for the screwdriver. A "Welding Torch use" is one use out of a Welding Torch.

These are the real prices since 0.1.1. The first ones let you wire up an entire apartment block in about two days of looting, which, cool, but no. So the tubes are a welding job now and the kits eat the good electronics. Want the old cheap ones back? Flip Easy Mode in the sandbox options, they're listed right after these.

### Start Inventory Ledger

- Uses up - 1 Notebook
- Tools kept - 1 pen or pencil
- Skill - none
- Where - in your hands (Miscellaneous)
- Time - 120
- XP - none
- You get - 1 Inventory Ledger, blank until you update it

### Cut Pneumatic Tube Sections

- Uses up - 1 Iron Pipe or Lead Pipe, 1 Steel Sheet - Small, 2 Duct Tape, 1 Welding Torch use
- Tools kept - 1 saw, 1 Welder Mask
- Skill - Welding 3
- Where - any surface (Metalworking), it's a welding job
- Time - 200
- XP - Welding 10
- You get - 2 Pneumatic Tube Sections

### Make Pneumatic Tube Riser

- Uses up - 4 Iron Pipe or Lead Pipe, 2 Steel Sheet, 8 Screws, 4 Welding Torch uses
- Tools kept - 1 saw, 1 screwdriver, 1 Welder Mask
- Skill - Welding 5
- Where - any surface (Metalworking), welding again
- Time - 400
- XP - Welding 30
- You get - 1 Pneumatic Tube Riser

### Assemble Tube Station Kit

- Uses up - 1 Blower Fan, 2 Steel Sheet, 4 Iron Pipe or Lead Pipe, 8 Scrap Electronics, 4 Electrical Wire, 12 Screws, 3 Welding Torch uses
- Tools kept - 1 screwdriver, 1 Welder Mask
- Skill - Electrical 4 and Welding 4
- Where - any surface (Electrical)
- Time - 600
- XP - Electrical 40
- You get - 1 Tube Station Kit

### Assemble Warehouse Terminal Kit

- Uses up - 20 Scrap Electronics, 3 Amplifier, 2 Radio Receiver, 2 Radio Transmitter, 1 Motion Sensor, 6 Electrical Wire, 2 Steel Sheet - Small, 8 Screws
- Tools kept - 1 screwdriver
- Skill - Electrical 6
- Where - any surface (Electrical)
- Time - 800
- XP - Electrical 60
- You get - 1 Warehouse Terminal Kit

### Assemble Dispatch Controller Kit

- Uses up - 1 Ham Radio (Premium Technologies or US ARMY COMM., either works), 1 Car Battery, 4 Blower Fan, 40 Scrap Electronics, 4 Amplifier, 4 Radio Receiver, 4 Radio Transmitter, 2 Motion Sensor, 12 Electrical Wire, 4 Steel Sheet, 24 Screws, 6 Welding Torch uses
- Tools kept - 1 screwdriver, 1 Welder Mask
- Skill - Electrical 8 and Welding 6
- Where - any surface (Electrical)
- Time - 1500
- XP - Electrical 100
- You get - 1 Dispatch Controller Kit

Yes, the Dispatch Controller eats a ham radio, a car battery and a fuckton of electronics. It's the endgame. Go strip some radios.

What a real setup costs, roughly (so, a two-floor tube link with two stations, one riser and 40 tiles of tube is 20 tube crafts, one riser and two kits - about 32 pipes, 30 Welding Torch uses, 40 Duct Tape and 2 Blower Fans). Start hoarding pipe early.

### Easy Mode recipes

Turn on the sandbox option "Easy Mode. Pussy." (yes, that's its name, I named it, I stand by it) and everyone gets these instead. Same names, no welding, lower skills, a fraction of the loot. The ledger recipe is the same either way. Each player gets the matching set when they load in, so if you flip it on a running save, rejoin to pick it up. With the vanilla "See Not Known Recipes" option on, the set you aren't using still shows up in the list, you just can't craft it.

| Recipe | Uses up | Tools kept | Skill | Time | XP | You get |
| --- | --- | --- | --- | --- | --- | --- |
| Cut Pneumatic Tube Sections | 1 pipe, 1 Duct Tape | saw | none | 90 | Welding 5 | 4 sections |
| Make Pneumatic Tube Riser | 2 pipe, 1 Steel Sheet - Small, 4 Screws | saw, screwdriver | Welding 2 | 150 | Welding 10 | 1 riser |
| Assemble Tube Station Kit | 1 Steel Sheet, 2 pipe, 3 Scrap Electronics, 2 Electrical Wire, 6 Screws | screwdriver | Electrical 2, Welding 2 | 300 | Electrical 15 | 1 kit |
| Assemble Warehouse Terminal Kit | 6 Scrap Electronics, 1 Amplifier, 1 Radio Receiver, 3 Electrical Wire, 1 Steel Sheet - Small, 4 Screws | screwdriver | Electrical 4 | 400 | Electrical 25 | 1 kit |
| Assemble Dispatch Controller Kit | 12 Scrap Electronics, 2 Amplifier, 2 Radio Receiver, 1 Speaker, 4 Electrical Wire, 1 Steel Sheet, 8 Screws | screwdriver | Electrical 6, Welding 3 | 600 | Electrical 40 | 1 kit |

**Workshops for Pussies.** While Easy Mode is off, this rare magazine turns up in loot - electronics store magazines, electrician, engineer and metalworker tool spots, tool store books, blue-collar and misc bookstore shelves, magazine crates and racks, post office and library magazines. Whoever reads it gets the cheap set for keeps, right when they finish reading, and it sticks after reloads and reconnects. Everybody else keeps the real recipes. Sandbox option "Easy recipes from a rare magazine" (on) - turn it off and it stops spawning, and a copy you already have teaches nothing.

---

## Progression

1. **Tier 1 - the Workshop.** You have a table, a garage full of crates, and no patience left. Right-click the table, Workshop &gt; Set up workshop here, and the crates around it stop being eleven separate problems.

   Needs - nothing crafted, no skill, no power. Setting up takes 150 units.

   Gives - crafting within 2 tiles of the workshop uses every container within 9x9 on its floor (13x13 Organized, 7x7 Disorganized). Works anywhere, in or out of a building or claim.
1. **Tier 2 - the Inventory Ledger.** A notebook, a pencil, and the patience to write down every can of beans you own. Somebody has to.

   Needs - 1 Notebook and a pen or pencil (kept), and you have to be able to read. Craft Start Inventory Ledger, stand at a workshop, open the ledger and press Update ledger (150 units).

   Gives - a written snapshot of what the network holds and where, readable anywhere while it's in your inventory, with search, sort, Show where, Walk there and a gather list.
1. **Tier 3 - the Pneumatic Tube network.** You weld pipe and sheet into lengths, tape the seams and run them along the walls and ceilings like a bank drive-through that got rather out of hand, and the workshop in the garage starts talking to the one in the basement.

   Needs -
   - a safehouse claim or a map building to build in (tubes can't be laid outside one) - in single player, 30 tiles around the workshop works too
   - Pneumatic Tube Sections (Welding 3 - pipe, a small steel sheet, duct tape and a Welding Torch use, 2 per craft)
   - one Pneumatic Tube Riser for every floor change (Welding 5)
   - one Tube Station Kit for every workshop that joins (Electrical 4, Welding 4, and each one eats a Blower Fan)
   - power at one or more stations on the line

   Do - set up two or more workshops, fit a station to each, lay runs between them, and risers between floors.

   Gives - the joined workshops' containers merge into one network. Trips take longer per tile and per floor, and make noise at the far end.
1. **Tier 4 - the Warehouse Terminal.** Twenty scrap electronics, a few amplifiers, radio receivers and transmitters, a motion sensor and a lot of wire, and suddenly you can see every item in the building from one chair. Somehow, it works.

   Needs - a Warehouse Terminal Kit (Electrical 6) fitted to a workshop, and power where that workshop stands.

   Gives - a live search, sort and filter window over everything the network reaches. Fetch, Store, labels, Tidy up, Keep stocked, Fetch the list and sending stuff to another workshop.
1. **Tier 5 - the Dispatch Controller.** The endgame. You stop running tubes and start running the whole place like a warehouse.

   Needs - a Dispatch Controller Kit (Electrical 8, Welding 6) fitted to any workshop in the claim or building, with power there.

   Gives - every workshop in the same claim or building links without tubes. Travel time goes by straight-line distance and floors, and on a generator every trip sips a little fuel.

Skill levels above are for the real recipes. On Easy Mode they drop to the ones in the Easy Mode table.

---

## Tier 2 in detail - the Inventory Ledger

- **Update ledger** is a button in the ledger window. It only works while you're standing at a workshop, and it writes down what the network holds and where - its own reach, plus every workshop linked to it by tube or dispatch. Takes 150 units by default (sandbox option).
- **Read ledger** works anywhere while the ledger is in your inventory. It's paper. It doesn't care where you are.
- One entry per item type per container - item name, count, category, the container and the workshop it was written from ("Crate at the Workbench, floor 6"). Stuff in a bag in a crate says so ("Duffel Bag in the Crate at the Workbench").
- **Several workshops in one book.** Update at a workshop that isn't linked and its pages get added instead of replacing the book. Updating again rewrites only the workshops in the network you're standing in. Two workshops with the same name get numbered. The picker next to the gather buttons shows one workshop's pages and when they were written, and **Tear out** (with a yes/no) removes a workshop's pages.
- **Size.** There isn't a limit. The pages are kept in the world save, and the book just knows which pages are its own, so trade it, drop it, stash it in a crate, whoever holds it can read it. Opening a monster on a server takes a couple of seconds the first time (it says "Reading, page 50 of 164"), after that your game remembers it until somebody writes in it.
- Item names show in your own language. Stuff somebody renamed keeps the name it had.
- **Search** works like Father Maow's Inventory Overhaul - plain words match the name, #words match the category, every word has to match, commas separate alternatives and -word hides matches, so "#food, #drink -rotten" does what you think. Under the box is a category bar with counts (the rest under More...), a sort (Name, Category, Weight, Count, Distance) and a favorites star.
- **Distance.** Every row ends with where it is from you ("2 floors up, about 14 tiles", "this floor, about 6 tiles", "right here"), updated every second. The Distance sort counts a floor as 10 tiles.
- **Live check.** For containers within 10 tiles and at most a floor away, a row whose count changed since writing shows "x40, now 12" in orange, and the status line tells you it's time to update.
- **By item** groups the places one item sits ("4 places, nearest ..."). Double-click to list them.
- **Show where** (or double-click a row) lights the container up in orange for 6 seconds if it's loaded nearby. **Walk there** walks you to it and opens it, from any floor, as long as its square is loaded and there's a way to get next to it.
- **Gather list.** Tick the box at the left of rows, then **Walk the list (N)**. You visit the containers nearest first, each one opens when you get there, and the trip waits at each stop until **Next stop** so you can grab stuff. Stops you can't reach get skipped with a note. **End trip** and **Clear list** do what they say. Ticks survive closing the ledger, not quitting the game.
- **Look up in ledger** on any item you right-click, while you carry a written ledger - your most recently updated one opens, searched for that item.
- Illiterate characters can't read or update one ("You can't read or write"). Sorry.
- Ledgers never need power.

---

## Tier 3 in detail - the Pneumatic Tubes

### Laying a run

- Carry some tube sections. Right-click the start square, **Tubes &gt; Start tube run here**.
- Want it to turn corners? **Add a bend here** on any square of the same floor, up to 10 bends.
- Walk to the end and choose **Finish tube run here (N tiles, M new)**. The tooltip tells you how many sections it needs and how many you've got on you.
- The run goes in an L from each point to the next - along x first, then along y, both ends included. A square crossed twice is laid once. Walls don't block a route, tubes run along walls and ceilings.
- Longest single run - 60 tiles by default, bends included (sandbox option, 5-200). Longer lines are just several runs.
- Only squares that don't already have tube use up a section. Laying takes 15 units per new tile (sandbox option).
- A run started on one floor can't be finished on another. Finish it on that floor and use a riser.
- **Cancel tube run** clears a run you've started.
- Tubes only go inside a safehouse claim or a map building (in single player, within 30 tiles of where the run starts, when you're outside a building), and a run can't leave it.

### Risers

- **Tubes &gt; Install riser going up** connects the tube on this square to the square directly above. Takes 200 units.
- Needs a floor above, and both squares inside the same claim or building.
- Installing a riser also marks both squares as tube, without using any tube sections.

### Stations, power and noise

- Fit a Tube Station Kit to every workshop that should join. Stations joined by tubes share their containers.
- At least one station on the line has to be powered, grid or generator, unless the power sandbox option is off.
- Every tube trip that moves an item makes compressor noise in a 12-tile radius around the far workshop. Zombies hear it. (Sandbox option, 0 turns it off.) Plan where you put the loud end.
- Travel cost - 2 per tile of tube between the workshops, plus 12 per floor. A 40-tile run at 2 adds about 1.6 seconds.

### Tube Compressor

**Workshop &gt; Fit Tube Compressor** on a workshop that has a station, and it eats one Blower Fan. Every line it's on travels at half the time per tile (sandbox option, as a percent). It's only offered once a station is fitted, the fan comes back when you remove it, and it comes off with the station.

### Trace this line

**Tubes &gt; Trace this line** on any tube square or station. For 10 seconds every tube, riser and station on that line lights up, on every floor - stations green with power, red without, orange when jammed - with a summary like "3 stations, 42 tubes, 2 risers, powered, compressor fitted".

### Jams

Off by default. With "Tube lines can jam" on, every tube trip that moves something has a 2% chance (sandbox option) to jam the line at the far station. You get "The tube line jammed", the station shows orange, the terminal says the tubes are jammed, and nothing travels on that line until someone uses **Workshop &gt; Clear tube jam** there, which takes one use of duct tape.

### Taking it apart

- **Remove tube here** - one tile. If there's a riser on that square, it comes out too.
- **Remove connected tubes on this floor** - up to 300 tiles per go (sandbox option). Do it again for the rest.
- **Remove riser** and **Remove riser from the floor below.**
- Every tube section and riser you remove comes back to you.

### Seeing your tubes

Tubes and risers have no world art. Instead the floor lights up while you carry tube sections or risers, have a run started, or have the terminal open. It covers your floor within 30 tiles and refreshes every half second.

| Colour | Means |
| --- | --- |
| Cyan | Tube |
| Yellow | Riser |
| Green | Powered station |
| Red | Unpowered station |
| Orange | Jammed station |
| White | Other workshop |
| Magenta | Start and bends of the run you're laying |

---

## Tier 4 in detail - the Warehouse Terminal

Fit a Warehouse Terminal Kit to a workshop. With power at that workshop, **Workshop &gt; Use warehouse terminal** opens a live window. Every move it makes is a real trip with its time and noise, up to 40 items a trip (sandbox option), and the server checks there's a powered terminal before every one of them.

- Left list, "In storage" - everything the network reaches, grouped by item type with counts. Right list, what you're carrying (not what you wear, hold or starred). Same search, category bar, sort and favorites star as the ledger. Changes show up within about a second, and rows say how many are "on the way".
- **Quick clicks** - double-click a row to move 1, Shift+click it to move the whole stack, on either side.
- **Space** - used and total space with the percentage left ("212.4 / 600, 64% left") and a bar, and what you're carrying on your side.
- **One container** - the picker above the storage list shows all of storage or a single container, each with its percentage left. Pick one and the list shows only what's in it, Fetch takes from it, and Store puts into it whatever its label says. It lights up for a moment so you know which crate you're looking at.
- **Your bags** - the column of icons on the right has the same buttons as your inventory window - main inventory (that's the one you see first), every bag you wear or hold, and your key rings - and All at the end. Pick one and the list shows what's in it, Store takes from it, and Fetch and Fetch the list put things into it, as much as fits in the bag and as much as you can carry. All is your main inventory and your bags together, without the key rings, and with All picked Fetch puts things in your main inventory. A bag that's just lying in your inventory counts as an item, wear it or hold it to get a button.
- Status line - "N workshops linked, M containers. Tubes on/off, dispatch on/off." If it's offline it tells you why - you're not at a workshop, there's no terminal fitted, or there's no power.
- **Fetch** - type an amount (default 1) and press Fetch, or Fetch all for every one of the selected item. Items come from the cheapest (fastest) containers first, and only as much as you can carry.
- **Walk there** - walks you to the nearest container holding the selected item and opens it. Works with the power off too.
- **Store / Store all** - puts away the typed amount, or all, of the item you selected on your side. **Store everything** puts away the whole list and asks first, and with All picked it tells you how many of those come out of your bags. Things go, in this order - a container whose Keep stocked rule is short of it (up to the rule's amount), then a container labelled for the item's category that already holds it, any container labelled for its category, an unlabelled one that already holds it (a fridge counts, so milk goes back in the cold), then the cheapest plain storage with room. When two are equally good, the fullest one that still has room gets it. Store skips worn, held, starred and hotbar items and your key rings, and only takes things out of a bag when you've picked that bag or All. "Some items had nowhere to go" when nothing has room.
- **Labels** - Workshop &gt; Label on any container (while you're at a workshop) picks the item category it's for. A labelled container takes that category and nothing else.
- **Tidy up** - every item type ends up in one place - the labelled container for its category that holds the most of it, otherwise whichever container already holds the most. Cheapest trip breaks ties, the next best takes the overflow, and nothing ever moves somewhere worse. What a Keep stocked rule keeps in a container stays there. You get a yes/no with the counts first ("Tidy up moves 134 items in 6 trips. Go?").
- **Pack crates** - empties the containers with the least in them into the fuller ones, so your stuff takes up as few crates as it can. It only empties a container when everything in it fits somewhere else, stays within one workshop and one label, and asks first with the counts. Fridges, freezers, appliances, drop boxes, containers with a Keep stocked rule and starred items are left alone.
- **Walking off** - you can move around while trips run, as long as you stay by the terminal's workshop. From further away the window stays open, and your next Fetch or Store walks you back first.
- **Keep stocked...** - select an item in storage, pick an amount and a container in this workshop's own reach. Rules live on the terminal workshop, so everyone using it shares them (up to 40, sandbox option). **Restock** tops every rule back up from the rest of storage, cheapest first. **Rules (N)** lists them ("12/20", orange when short), **Remove rule** deletes one. The box in front of a rule pauses it - no restock, no Store, and Tidy up may empty the container - until you click it again.
- **Restocking on its own** - it restocks once when the terminal comes on, and the server also tops every powered terminal's rules up every 30 in-game minutes while that area is loaded, nobody needed (sandbox option, 0 turns it off). That one uses the plain workshop reach and skips containers that are kept out, locked, or in someone else's claim. A shelf another terminal keeps stocked only gives what it has above that terminal's amount. Those trips make their noise and burn dispatch fuel like any other, so yes, your shelves restocking themselves at 3am can ring the dinner bell.
- **Crafting** - opens the vanilla crafting window at this workshop. It already sees the whole network and fetches by trip.
- **Fetch the list (N)** - everything ticked in your ledger's gather list, brought by trip instead of walking. Ticks the network can't reach from here are skipped with a count. If you can't carry it all, the ticks stay so you can grab the rest.
- **To me / To ...** - where Fetch, Fetch all, Fetch the list, Store and Store all deliver. With a bag picked it says "To me" and the bag's name. Pick another workshop and things go into containers in that workshop's own reach - a labelled one for the category, else one already holding the item, else the workshop furniture's own drawers, then the nearest with room.
- Fridges, freezers and appliances (stoves, microwaves, toasters, coffee makers, barbecues, fireplaces, wood stoves, washers, dryers) are never emptied or tidied into. Starred items are never moved by Tidy up or Keep stocked. Bags in storage are never emptied or filled by Store, Tidy up or Keep stocked. Nobody wants their shotgun shells in the microwave.

### Drop boxes

You come home with a duffel bag's worth of crap and zero desire to sort it. So don't. Right-click a container near the terminal &gt; **Workshop &gt; Use as drop box**, and from then on it's a chest you never have to empty.

- Put things in with the normal inventory window. A moment after you stop, they're on their way to wherever Store would put them, one trip at a time, with the usual noise and dispatch fuel.
- It needs a powered terminal whose workshop reaches the box. Nobody has to stand there or have the window open. With the power out, everything waits in the box.
- Starred items stay in the box. So does what a Keep stocked rule keeps there, and anything there's no room for. You're told if you're close by.
- Store, Tidy up and Pack crates never put anything into a drop box. The terminal still shows what's in it.
- You can have as many as you like, and turning the furniture keeps the mark. **Stop using as drop box** makes it an ordinary container again.

---

## Tier 5 in detail - the Dispatch Controller

- Fit a Dispatch Controller Kit to any workshop. While it's powered, every workshop in the same claim or building links without tubes.
- Travel cost - 1 per tile of straight-line distance, plus 12 per floor.
- Dispatch noise - 6-tile radius around the far workshop (sandbox option, 0 turns it off).
- **Fuel use - on by default.** On a generator, every dispatch trip takes 0.1% of a full tank from the generator powering the controller (the fullest one if several do), so a full tank covers about 1000 trips. With LG Extended Electricity that's the generator whose circle the controller stands in, or the one its building is wired up to. A controller lit only through a cord from another building runs free. Grid power costs nothing, and so does a region Nuclear Winter has switched back on. Sandbox option, 0 turns it off. Keep an eye on that gas can.
- If the controller loses power, linking falls back to tubes, or to local reach only if there are none.
- A controller in a part of the map the server hasn't loaded still links, if it had power the last time it was seen. It burns no fuel while it's out of sight.

---

## Building from the Build menu

The Build menu sees the network's containers too. Near a workshop, right before the thing gets built, any materials still sitting in far network containers come over to your inventory (with the noise at the far end), and the build goes through. Away from a workshop, building works exactly like vanilla.

---

## Kits and action times

Fitting a kit uses it up. **Remove** gives it back, and **Take down workshop** gives back every kit fitted to it and clears its jam and Keep stocked rules. You walk next to the target before any of these start. Hover over Take down workshop first and it tells you what's fitted, where the kits will go and how many rules you'd lose. Picking the furniture up, taking it apart or swinging a sledgehammer at it says the same over your head while you can still stop.

Picking up, taking apart or sledgehammering the workshop's furniture takes the workshop down first - every kit goes to your inventory, or onto the floor at your feet if you're full, and you get "Workshop taken down, N kits back".

That's if you have access there. Nobody claimed the spot? Then anyone does. In a claim it's the owner, the members and admins (with Jeeve's Claims, the ones with the "containers" right). Anybody else gets "Kits dropped on the ground (N)" and the kits lie where the furniture stood, for everyone to see and grab, so a raid can still cost you if nobody's home. Same for Take down workshop and Remove in the menu. It doesn't matter whether your server allows looting safehouses.

The picked-up furniture is just furniture again. Rotating it is fine, though - the workshop, its kits and its rules stay put (empty the drawers first, same as vanilla). If zombies or a fire wreck it, though, the kits go with it.

| Action | Time (units) |
| --- | --- |
| Set up workshop | 150 |
| Fit a kit | 150 |
| Take down workshop, or remove a kit | 100 |
| Keep a container out / let the workshop use it | 20 |
| Label a container | 20 |
| Lay tube (per new tile) | 15 |
| Install riser | 200 |
| Remove riser | 100 |
| Remove one tube | 30 |
| Remove connected tubes | 100 |
| Update ledger | 150 |

Workshops and ledgers never need power. Tubes, terminals and controllers do, unless you turn that off.

---

## Sandbox options

All 28 live on their own page, "Father Maow's PZ System". Times are in timed-action units. If you add the mod to an existing save before these get written, or your server's settings file is older than the option, it uses the same defaults.

| Option | Default | Range | What it changes |
| --- | --- | --- | --- |
| Workshop reach, in tiles | 4 | 1-10 | How far each workshop reaches on its own floor in every direction. 4 = a 9x9 square, which covers most bedrooms even with the bench against a wall. |
| Workshop reach with the Organized trait | 6 | 1-12 | Used instead of the normal reach for Organized characters. 6 = 13x13, most living rooms and garages. |
| Workshop reach with the Disorganized trait | 3 | 1-10 | Used instead of the normal reach for Disorganized characters. 3 = 7x7. |
| How close you must stand to the workshop | 2 | 1-5 | The network is only available while you're this many tiles or fewer from a workshop, same floor. |
| Workshop reach stays in its room | Off | On/off | Off - reach goes through interior walls. On - only containers in the workshop's own room. |
| Time per trip | 25 | 1-200 | Base length of every trip. 25 is about half a second at normal speed. Slowing moodles and traits apply. |
| Extra time per item in a trip | 4 | 0-50 | Added for every item after the first when several travel together. |
| Tube travel time per tile | 2 | 0-20 | Added per tile of tube between your workshop and the one holding the item. |
| Dispatch travel time per tile | 1 | 0-20 | Added per tile of straight-line distance between workshops linked by a Dispatch Controller. |
| Travel time per floor | 12 | 0-100 | Added per floor between the workshops, for tubes and dispatch. |
| Tube noise radius | 12 | 0-60 | Compressor noise this many tiles around the far workshop on every tube trip. 0 = off. |
| Dispatch noise radius | 6 | 0-60 | Noise around the far workshop on dispatch trips. 0 = off. |
| Longest single tube run | 60 | 5-200 | Most tiles in one run, bends included. |
| Time to lay each tube section | 15 | 1-100 | Laying time per new tile in a run. |
| Time to update a ledger | 150 | 10-1000 | How long writing takes when you update an Inventory Ledger. |
| Tubes, terminals and dispatch need power | On | On/off | On - tube lines need a powered station, terminals and controllers need power where they stand. Off - they always work. |
| Tube lines can jam | Off | On/off | On - a tube trip can jam its line until someone clears it with duct tape. |
| Chance a tube trip jams, in percent | 2 | 1-50 | Rolled once per tube trip that moves something, only with jams on. |
| Dispatch fuel use per trip | 1 | 0-100 | Tenths of a percent of a full generator tank per dispatch trip. 1 = a full tank lasts 1000 trips. Nothing on grid power. 0 = off. |
| Easy Mode. Pussy. | Off | On/off | On - tube sections, risers and all three kits go back to the cheap recipes for everyone. Flip it and rejoin. |
| Easy recipes from a rare magazine | On | On/off | Only while Easy Mode is off. On - Workshops for Pussies turns up, rarely, and teaches its reader the cheap recipes for keeps. Off - it stops spawning and teaches nothing. |
| Automatic restock, every N minutes | 30 | 0-1440 | In-game minutes. Powered terminals top up their Keep stocked rules on their own this often while their area is loaded. Checked every 10 minutes. 0 = off. |
| Tube Compressor travel time, in percent | 50 | 10-100 | A line with a compressor takes this percent of the normal time per tile. 100 = the compressor does nothing. |
| Items per terminal trip | 40 | 1-200 | Most items one trip carries for Fetch, Store, Tidy up, Restock and Fetch the list. |
| Keep stocked rules per terminal | 40 | 1-200 | How many rules one terminal workshop can hold. |
| Single player - network area without a building | 30 | 0-100 | Single player only. A workshop outside a map building links tubes and dispatch this many tiles out. 0 = Tier 1 only there. |
| Most tubes removed at once | 300 | 10-2000 | Most tube squares one Remove connected tubes takes. |
| Debug logging | Off | On/off | Writes network decisions to the console. For testing only. |

---

## Multiplayer

Built for dedicated servers. The server runs it and every client needs it too. Add FatherMaowsPZSystem to the server's mod list. The mod has to match on the server and every client, and sandbox options come from the server.

- **The server has the final say on every move and every change.** Your client shows network contents, the windows and the floor highlights. It moves nothing.
- **Item moves** - every trip is a networked timed action. The server works out the network fresh, re-checks access, room in the container and how much you can carry, checks for a powered terminal on terminal trips, moves only items that are still where they're expected to be, syncs them, and makes the noise.
- **World changes** (workshops, exclusions, labels, kits, tubes, risers, writing the ledger) are requests the server applies after checking you're within 3 tiles of the object or square on the same floor (for a tube run, within 3 tiles of either end), that you have access, and that you have the materials. The server takes and gives back the items itself.
- **Crafting and building guard** - the engine refuses a whole craft or build if anything in its container list is more than 2.5 tiles away, and that list includes the network. So on the server, right before the craft or build, ingredients still in far network containers come over to your inventory and the far containers are dropped from the list, along with any other player's inventory. Normal crafting next to a crate, away from a workshop, isn't touched.
- **Access,** checked before every move - the vanilla safehouse loot rule, the Jeeve's Claims "containers" right when that mod is loaded, vanilla padlocks on player-built containers, and per-container exclusion. Only furniture and crates in the world (and bags inside them) are ever part of a network - never anyone's inventory, a corpse or a vehicle. Whoever may take from the containers on a square may set up workshops and tubes there. Forced moves by non-members or visitors without rights get rejected.
- Workshops live on the furniture itself and sync like any other object. Tubes, risers and the list of workshops are kept by the server and sent out after every change, and clients ask for it when they join. So a second player sees tubes appear live, and still sees them after reconnecting.
- Two players fetching the last item at the same time - one gets it, the other's trip moves nothing.
- Split-screen players each get their own tube run in progress.
- Server owners - 0.1.7 needs no settings change. Any option you haven't set uses its default, and the automatic restock is on at 30 minutes.

---

## Compatibility

- Requirements - none. Build 42.22 or newer.
- **Jeeve's Claims** (optional) - claim areas define where a network can reach, including up to 10 tiles of yard on building claims, and custom or plot claims on player-built land. Its per-claim "containers" right is checked before every move, because its own protection only covers vanilla transfers and crafts.
- It hooks into the crafting screens' container list, the ingredient transfer before a craft, the tool return after one, the moment a craft or build is made, and the pickup, take-apart and sledgehammer actions (for the kits). It wraps them, doesn't replace them.
- No vanilla items, recipes or files overridden. Vanilla items, tags and icons only.
- Father Maow's Inventory Overhaul runs alongside it on my server, and with it loaded the favorites star also shows item types pinned to its Favorites tab.

---

## Limits and known issues

- Tubes, risers and fitted kits have no world art, only floor highlights. Kits disappear into the workshop furniture.
- A run has at most 10 bends and 60 tiles in all by default. Longer lines need several runs.
- Tube tracing stops after 4000 squares per network. If you hit that, I'd honestly love to see the base.
- Tidy up and Keep stocked plan with the room containers have right now. Room freed by items leaving isn't counted, so a very full base may need a second Tidy up. Big plans are a lot of trips, and leaving the terminal's workshop cancels the rest.
- Keep stocked rules only target containers in the terminal workshop's own reach.
- Terminal Store skips worn, held, starred and hotbar items. Keys only leave a key ring when you pick that key ring.
- Pack crates goes by weight and stays within one workshop and label, so it packs well, not perfectly.
- Drop boxes only work while that part of the map is loaded.
- Items on the floor and vehicle trunks aren't part of the network.
- Kits on workshop furniture wrecked by zombies or fire are gone.
- Turning a 2-tile desk can move its corner, and the ledger knows a workshop by that corner, so its old pages hang around until you tear them out.
- A Dispatch Controller in an unloaded part of the map counts as powered if it was the last time it was seen, even if its generator ran dry since.
- In single player outside a map building, the network area is 30 tiles around the workshop you stand at. Anything past that doesn't link.
- Ledgers written before 0.1.4 have no workshop sections and are replaced on their next update. Ledgers written before 0.1.3 file items without a display category under "Unknown" until they're updated again.
- The live check only reads containers your game already knows the contents of. On a server, a container nobody has opened this session may be skipped instead of shown as changed.
- The preview, poster and icon are placeholders.

---

## Installing, existing saves

- Subscribe and enable Father Maow's PZ System. On a server, add FatherMaowsPZSystem to the mod list.
- Works when added to an existing save. Nothing in the world changes until you set up a workshop.
- If you ever pull the mod, take your workshops down first and get your kits back (as someone with access to the claim, or they end up on the floor).

That's everything. Go build the mf, try not to get eaten while the compressor's going.

---

## Change notes

### 0.2.1 - The terminal looks in your backpack

You make it home. Your back hurts, your boots are wet, and you're carrying enough guns to invade Tennessee. You walk up to the terminal, open it, and it tells you that you own nothing. Not a thing. Because it's all in the backpack, and the terminal has apparently never heard of backpacks. Well, now it has.

- **Your bags are in the terminal.** There's a column of icons on the right, the same ones your inventory window has - main inventory, every bag you wear or hold, your key rings, and All at the end. Click one to see what's in it.
- **Store and Fetch work with the bag you picked.** Store takes things out of it, Fetch puts things into it, and it shows how full it is. If something doesn't fit, or it's more than you can carry, you're told how many stayed behind.
- **All is all of it at once,** main inventory and bags together. Store everything still asks first, and it tells you how many of those things come out of your bags. Your keys stay on the ring unless you pick the ring yourself, and starred stuff doesn't go anywhere.
- **Your main inventory is what you see first.** When there's nothing loose in it, it tells you to check your bags instead of showing you a big sad empty box.
- **Two of the same bag in storage don't confuse it anymore.** Fetch all used to empty one duffel bag and completely ignore its twin.

Heads up for server owners - the server and every player need 0.2.1, or joining fails the mod check. Restart the server after the update. No sandbox changes needed.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 0.2.0 - The terminal stops ghosting you

You click Fetch. Nails. You click it again, because you need more nails, you always need more nails. Nothing. You click the axe. Nothing. You close the window, open it again, and now it works, like it was never mad at you in the first place. Yeah, that's dead. And since I had the whole terminal in pieces on the table anyway, it got a lot nicer to use.

- **Fetch and Store don't quit on you anymore.** Clicking twice quickly sent a second trip after the same items, and when they were already gone the game threw out everything you'd queued behind it. Taking a step sideways could do it too. Now the terminal knows what's on its way, you can click as fast as you like and walk around while it works, and if something can't go, you're told why. Wander off too far and your next click walks you back first.
- **Store all stores the stack you picked.** Not your entire pockets. If you do want to dump everything, that's its own button now, Store everything, and it asks first. Clothes, whatever you're holding, your belt, starred stuff and your keys stay on you.
- **Quick clicks.** Double-click a row to move 1, Shift+click to move the whole stack. Works on both sides, and the row shows how many are on the way.
- **Drop boxes.** Right-click a crate near your terminal &gt; Workshop &gt; Use as drop box. Now it's a chest that sorts itself. Come home, dump your loot in like any other container, walk away, and a moment later it's all on its way to the right shelves. Nobody has to stand at the terminal, it just needs power. Starred items stay in the box, and so does anything there's no room for.
- **Pick the container.** Above the storage list you can choose one container. You see what's in it, Fetch takes from it, and Store puts into it.
- **See how full you are.** Used and total space with the percentage left, for all of storage and for every container on its own, plus how much you're carrying.
- **Pack crates.** One button empties your emptiest crates into the others, so eleven half-full crates turn into six full ones. It tells you what it's going to move and asks first. Labels, fridges, Keep stocked containers and starred items are left alone.
- **Store fills crates up.** When two crates are equally good for something, the fuller one gets it, as long as it fits.
- **A faster window.** It only looks at what changed instead of counting your whole base every second.

Heads up for server owners - the server and every player need 0.2.0, or joining fails the mod check. Restart the server after the update. No sandbox changes needed, and everything you've set up stays the way it is.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 0.1.8 - Dispatch pays for its gas now

The Dispatch Controller was supposed to sip a little fuel on every trip. On a server running LG Extended Electricity, it sipped exactly nothing. LG lights a building from a generator way across the yard, and the mod only looked right next to the controller, found no generator, and waved every trip through for free. Free shipping, forever. Not anymore. Plus three small ones from going through the whole mod again.

- **Heads up - dispatch really uses fuel now on servers with LG Extended Electricity.** Every dispatch trip takes 0.1% of a full tank from the generator lighting the controller, the same as it always said it would. That's the generator whose circle the controller stands in, or the one the building is wired up to (the fullest one if several do). Grid power still costs nothing, and so does a region Nuclear Winter has switched back on. If your base has been running dispatch off a generator, keep an eye on that tank.
- **Every craft in a batch pays the same as the first.** Queue 20 crafts and the later ones used to skip the tube jam roll, the dispatch fuel and the carry limit. Now they don't. If you can't carry the ingredients for the next one, you're told, that craft makes nothing and uses nothing up, and the ingredients stay right where they were.
- **Ledgers say "Workshop" instead of UI\_ZME\_Menu.** A workshop on a counter with no name of its own got written into the book as a raw code on a server. Books that already have it show the proper word too.
- **A crate that fills up during Store says so.** If somebody else filled the crate first, whatever didn't fit stays with you, and now you know why.

Heads up for server owners - the server and every player need 0.1.8, or joining fails the mod check. Restart the server after the update. No sandbox changes needed. Dispatch fuel use is still the sandbox option "Dispatch fuel use per trip", 0 turns it off.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 0.1.7 - The server finally learned to read

If you've been welding tube sections on a server and wondering why the bar fills, the sparks fly, and you end up with exactly fuck all - that wasn't you. The server never learned the recipes, so it watched you work and then threw it away. Nobody could build a tube, a riser or a kit on a server unless they'd found the magazine. I'm so sorry. That's fixed, along with a few more that only ever happened on servers.

Then there's the other one. You finally get the workbench wired up. Terminal, station, rules for the nails and everything. Then you notice it's facing the wall the wrong way, so you give it a little spin... and it's a table. Just a table. No terminal, no rules, no kits, not a word about it. Yeah, that one's on me, and I'm sorry.

- **Tube sections, risers and all three kits can be crafted on a server.** Right from login, after a relog too, and Easy Mode and the magazine still pick your recipes.
- **On a server every trip runs now, not just the first.** Store all, Tidy up, Fetch from several crates and crafts that wait for their ingredients all used to stop after one trip.
- **You stay at the bench.** A craft that needs something from a shelf across the room brings it over instead of sending you jogging after it, and borrowed tools go back to their shelf on servers too.
- **Ledgers don't get full anymore.** The 600 line limit is gone, the sandbox option with it. The pages live in the world save now instead of on the book, so a ledger the size of a phone book doesn't weigh on your character, and it opens, searches and sorts without a hitch. Your old ledgers move over on their own with everything in them.
- **You can pause a Keep stocked rule.** Click the box in front of it in the rules list and empty that drawer in peace.
- **Store fills Keep stocked containers first**, up to what the rule wants.
- **You get told before a workshop comes down.** Hover over Take down, or start picking it up, taking it apart or swinging a sledgehammer at it, and you see what's fitted and whether the kits go to you or on the ground.
- **Rotating a workshop keeps it.** The game turns furniture by picking it up and setting a new one down, and the new one never heard of your workshop. Now the workshop, its kits, its Keep stocked rules and its labels all stay put, 2-tile desks included. Labels on ordinary shelves survive a spin too. Kits that already went missing this way don't come back with the update, though.
- **Raiders don't get your kits gift-wrapped.** If somebody without access to your claim picks up, takes apart or sledgehammers your workshop, or takes it down through the menu, the kits drop on the ground right there for everyone to see, instead of straight into their inventory. Claim members still get them in hand, and at a spot nobody claimed, anyone does.
- **Two terminals stopped robbing each other.** If both keep 20 nails and you own 30, they used to swap them back and forth every half hour until the end of time, with the noise and the fuel bill to match. Now a shelf another terminal keeps stocked only gives what it has to spare. Same for the Restock button.
- **The automatic restock stays out of other people's claims.** A neighbour's claimed crate within reach is still the neighbour's.
- **Nothing gets lost on the way.** If somebody turns or smashes the crate your stuff is headed for, your stuff stays with you. And furniture that has something in it by the time you're done turning it doesn't turn, instead of eating it.
- **Tidy up leaves what Keep stocked keeps.** They used to undo each other.
- Fetch doesn't freeze on thousands of nails anymore.
- **A build the game refuses doesn't move your planks.** They come over once the spot is good.
- If a game update ever renames something this mod hooks into, that one part switches off and says so in the log, instead of breaking your furniture. The log also says which version is running.
- If another mod's furniture code breaks halfway through picking something up, your workshop and kits are still on it.

Heads up for server owners - the server and every player need 0.1.7, or joining fails the mod check. Restart the server after the update. No sandbox changes needed, a saved ledger limit just gets ignored.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 0.1.6 - The hammer actually hits something now

You stand at your workbench, plank in one hand, hammer in the other, the whole Build menu lit up because it can see every plank on the shelves behind you. You hammer for a solid ten seconds. The noise carries halfway down the street. And then... nothing. No wall. Planks still on the shelf. Turns out the build menu next to a workshop has been doing that the whole time. Fixed that, and a pile of other shit from going through the whole mod with a magnifying glass.

- **Building next to a workshop works.** Materials on far shelves come over to you right before the build, and the wall actually goes up.
- **Your kits come back.** Picking up, taking apart or sledgehammering workshop furniture takes the workshop down first, and every kit lands in your inventory (on the floor at your feet if you're full). They used to just vanish with the table.
- **Fetch knows your back has limits.** Fetch, Fetch all and Fetch the list stop at what you can carry and tell you how many stayed behind.
- **Keep stocked runs on its own.** Every 30 in-game minutes the server tops up every powered terminal's rules, nobody needed. Those trips make noise and burn dispatch fuel like any other, so heads up. Sandbox option, 0 turns it off.
- **Bags in storage count.** A bag or box sitting in a crate in reach is part of the network - crafting, the terminal and the ledger see inside it. Store, Tidy up and Keep stocked never touch your bags.
- **The ledger tells you when it's full** and how many entries didn't fit, instead of cheerfully saying "Ledger updated". The 600 limit is a sandbox option now.
- **Big bases hold together.** Tube lines work through parts of the map the server hasn't loaded, and a Dispatch Controller in an unloaded chunk keeps linking if it had power when last seen.
- **Single player outside a building** gets tubes and dispatch within 30 tiles of the workshop (sandbox option). Multiplayer still goes by claims and buildings.
- **The server checks the terminal and its power** on every terminal trip, not just your screen.
- Taking a workshop down clears its tube jam and its Keep stocked rules, so setting it back up starts clean.
- Workshops whose furniture is gone get cleaned out of the list.
- Closed a hole where a workshop could reach into the inventory of another player standing next to it. Nobody's pockets are part of your warehouse.
- New sandbox options - automatic restock, Tube Compressor speed, items per terminal trip, rules per terminal, ledger size, the single player area, and how many tubes come out at once. 29 options now.

Also a reminder, since the old description never said it - dispatch trips on a generator take 0.1% of a full tank each, and that's on by default. Sandbox option if you'd rather not.

Heads up for server owners - the server and every player need 0.1.6, or joining fails the mod check. Restart the server after the update. No sandbox changes needed.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).
