# Father Maow's PZ System - the full guide

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3847959769) - [All guides](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

---

Everything the description didn't have room for - every item, every recipe, the whole progression step by step, all 18 sandbox options, and exactly how the network behaves and where it stops.

It runs on my server with four active players, and it gets hotfixed whenever they break shit or I spot something that could work better. Recipe costs and timings move with that, so check back after updates. If something is off, tell me on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

---

## What's new in 0.1.1

- **Real recipe costs.** Tube sections and risers are welding jobs now, and the kits eat blower fans, transmitters, motion sensors, a ham radio and a car battery. Full list under Crafting.
- **Easy Mode. Pussy.** A sandbox option that puts the old cheap recipes back, for everyone, if that's your server's vibe.
- **Big furniture works.** Any tile of a 2-tile desk or a 2x2 table is the workshop now, and the reach is measured from whichever tile is nearest.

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

### Trips - how items get to you

When a recipe uses something from a network container, it doesn't teleport. It arrives on a timed trip, and the item shows "Fetching" while it's on the way. Ingredients from one shelf for one recipe travel together, in one trip.

Tools the recipe borrowed get sent back to the container they came from the same way. Disorganized characters leave tools wherever they set them down, same rule as vanilla. Somewhere in Knox County there's a hammer in a fridge, and honestly, that's a system.

**Trip length** = Time per trip (25) + Extra time per item (4) for every item after the first + travel cost.

- Travel cost is 0 for your own workshop's reach.
- Over tubes - 2 per tile of tube between the two workshops, plus 12 per floor.
- Over dispatch - 1 per tile of straight-line distance, plus 12 per floor.
- Moodles and traits that slow your actions slow trips too.
- 25 units is about half a second at normal speed.

Worked examples, at default settings - (3 items off a shelf in your own workshop's reach - 25 + 4 + 4 = 33 units, so, a bit over half a second. The same 3 items from a workshop 40 tiles of tube away and one floor up - 25 + 8 + 80 + 12 = 125 units, roughly two and a half seconds. Over dispatch, 30 tiles away in a straight line and two floors up - 25 + 8 + 30 + 24 = 87 units.)

If a container can be reached through more than one link, the cheapest one is used.

### Keeping a container out

**Workshop &gt; Keep this out of the workshop** on any container, and crafting and the terminal will not touch it. **Let the workshop use this** undoes it. Both options only show up while you're at a workshop, or on a container that's already excluded, so your ordinary looting menus stay clean.

### Where a network stops

A network never reaches past the safehouse claim or map building its workshop stands in. Tubes and dispatch only work inside one. Unloaded squares are skipped.

---

## Items

Six items, all crafted. None of them spawn as loot.

| Item | Tier | What it's for | Weight | Where it comes from |
| --- | --- | --- | --- | --- |
| Inventory Ledger | 2 | Update it at a workshop to write down what the storage holds and where. Read it anywhere. | 0.2 | Crafted |
| Pneumatic Tube Section | 3 | One tile of tube. Carrying these shows existing tubes on the floor and lets you start a run. | 0.4 | Crafted, 4 per recipe. Given back when tubes are removed |
| Pneumatic Tube Riser | 3 | Carries a tube line up to the floor above. | 1.5 | Crafted. Given back when removed |
| Tube Station Kit | 3 | Fit to a workshop so tube runs can connect to it. | 4.0 | Crafted. Given back when removed |
| Warehouse Terminal Kit | 4 | Fit to a workshop for a powered terminal that searches, fetches and stores across the whole network. | 3.0 | Crafted. Given back when removed |
| Dispatch Controller Kit | 5 | Fit to a workshop. While powered, every workshop in the claim or building links without tubes. | 6.0 | Crafted. Given back when removed |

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

---

## Progression

1. **Tier 1 - the Workshop.** You have a table, a garage full of crates, and no patience left. Right-click the table, Workshop &gt; Set up workshop here, and the crates around it stop being eleven separate problems.

   Needs - nothing crafted, no skill, no power. Setting up takes 150 units.

   Gives - crafting within 2 tiles of the workshop uses every container within 9x9 on its floor (13x13 Organized, 7x7 Disorganized). Works anywhere, in or out of a building or claim.
1. **Tier 2 - the Inventory Ledger.** A notebook, a pencil, and the patience to write down every can of beans you own. Somebody has to.

   Needs - 1 Notebook and a pen or pencil (kept), and you have to be able to read. Craft Start Inventory Ledger, stand at a workshop, open the ledger and press Update ledger (150 units).

   Gives - a written snapshot of what the network holds and where, readable anywhere while it's in your inventory, with search, sort and Show where.
1. **Tier 3 - the Pneumatic Tube network.** You weld pipe and sheet into lengths, tape the seams and run them along the walls and ceilings like a bank drive-through that got rather out of hand, and the workshop in the garage starts talking to the one in the basement.

   Needs -
   - a safehouse claim or a map building to build in (tubes can't be laid outside one)
   - Pneumatic Tube Sections (Welding 3 - pipe, a small steel sheet, duct tape and a Welding Torch use, 2 per craft)
   - one Pneumatic Tube Riser for every floor change (Welding 5)
   - one Tube Station Kit for every workshop that joins (Electrical 4, Welding 4, and each one eats a Blower Fan)
   - power at one or more stations on the line

   Do - set up two or more workshops, fit a station to each, lay runs between them, and risers between floors.

   Gives - the joined workshops' containers merge into one network. Trips take longer per tile and per floor, and make noise at the far end.
1. **Tier 4 - the Warehouse Terminal.** Twenty scrap electronics, a few amplifiers, radio receivers and transmitters, a motion sensor and a lot of wire, and suddenly you can see every item in the building from one chair. Somehow, it works.

   Needs - a Warehouse Terminal Kit (Electrical 6) fitted to a workshop, and power where that workshop stands.

   Gives - a live search, sort and filter window over everything the network reaches. Fetch any amount, Store from your inventory.
1. **Tier 5 - the Dispatch Controller.** The endgame. You stop running tubes and start running the whole place like a warehouse.

   Needs - a Dispatch Controller Kit (Electrical 8, Welding 6) fitted to any workshop in the claim or building, with power there.

   Gives - every workshop in the same claim or building links without tubes. Travel time goes by straight-line distance and floors.

Skill levels above are for the real recipes. On Easy Mode they drop to the ones in the Easy Mode table.

---

## Tier 2 in detail - the Inventory Ledger

- **Update ledger** is a button in the ledger window. It only works while you're standing at a workshop, and it writes down what the network holds and where. Takes 150 units by default (sandbox option).
- **Read ledger** works anywhere while the ledger is in your inventory. It's paper. It doesn't care where you are.
- One entry per item type per container - item name, count, category, container type and floor (shown as "container, floor N"). The header says when it was written, e.g. "Written Day 12, 14:30. 87 entries."
- Holds up to 600 entries. Item names are written in the server's language.
- Search box, category filter, sort by Name, Count or Category.
- **Show where** (or double-click a row) highlights the container in orange for 6 seconds if it's loaded nearby. If it isn't, you get "That container is not nearby".
- Illiterate characters can't read or update one ("You can't read or write"). Sorry.
- Ledgers never need power.

---

## Tier 3 in detail - the Pneumatic Tubes

### Laying a run

- Carry some tube sections. Right-click the start square, **Tubes &gt; Start tube run here**.
- Walk to the end and choose **Finish tube run here (N tiles, M new)**. The tooltip tells you how many sections it needs and how many you've got on you.
- Each run is one L shape on one floor - along x first, then along y, both ends included. Walls don't block a route, tubes run along walls and ceilings.
- Longest single run - 60 tiles by default (sandbox option, 5-200). Longer or more complicated lines are just several runs.
- Only squares that don't already have tube use up a section. Laying takes 15 units per new tile (sandbox option).
- A run started on one floor can't be finished on another. Finish it on that floor and use a riser.
- **Cancel tube run** clears a run you've started.
- Tubes only go inside a safehouse claim or a map building, and a run can't leave it.

### Risers

- **Tubes &gt; Install riser going up** connects the tube on this square to the square directly above. Takes 200 units.
- Needs a floor above, and both squares inside the same claim or building.
- Installing a riser also marks both squares as tube, without using any tube sections.

### Stations, power and noise

- Fit a Tube Station Kit to every workshop that should join. Stations joined by tubes share their containers.
- At least one station on the line has to be powered, grid or generator, unless the power sandbox option is off.
- Every tube trip that moves an item makes compressor noise in a 12-tile radius around the far workshop. Zombies hear it. (Sandbox option, 0 turns it off.) Plan where you put the loud end.
- Travel cost - 2 per tile of tube between the workshops, plus 12 per floor. A 40-tile run at 2 adds about 1.6 seconds.

### Taking it apart

- **Remove tube here** - one tile. If there's a riser on that square, it comes out too.
- **Remove connected tubes on this floor** - up to 300 tiles per action.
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
| White | Other workshop |
| Magenta | Start of the run you're laying |

---

## Tier 4 in detail - the Warehouse Terminal

Fit a Warehouse Terminal Kit to a workshop. With power at that workshop, **Workshop &gt; Use warehouse terminal** opens a live window.

- Left list, "In storage" - everything the network reaches, grouped by item type with counts. Right list, "On you (not worn, held or favorited)".
- Search, category filter, sort by Name, Count or Category. Refreshes every second.
- Status line - "N workshops linked, M containers. Tubes on/off, dispatch on/off." If it's offline it tells you why - you're not at a workshop, there's no terminal fitted, or there's no power.
- **Fetch** - type an amount (default 1) and press Fetch, or Fetch all. Double-clicking a row fetches the typed amount. Items come from the cheapest (fastest) containers first, one trip per source container.
- **Store / Store all** - sends items from your main inventory to a container that already holds that item type (cheapest trip wins). If none does, it goes to the cheapest real storage container with room.
- Stoves, microwaves, toasters, coffee makers, barbecues, fireplaces, wood stoves, washers, dryers, combo washer-dryers, fridges and freezers are never picked as fallback storage. They only get an item if that item type is already inside. Nobody wants their shotgun shells in the microwave.
- If something has nowhere to go you get "Some items had nowhere to go".
- Store skips worn, held, favorited and hotbar-attached items, and doesn't take anything out of your bags.

---

## Tier 5 in detail - the Dispatch Controller

- Fit a Dispatch Controller Kit to any workshop. While it's powered, every workshop in the same claim or building links without tubes.
- Travel cost - 1 per tile of straight-line distance, plus 12 per floor.
- Dispatch noise - 6-tile radius around the far workshop (sandbox option, 0 turns it off).
- If the controller loses power, linking falls back to tubes, or to local reach only if there are none.

---

## Kits and action times

Fitting a kit uses it up. **Remove** gives it back, and **Take down workshop** gives back every kit fitted to it. You walk next to the target before any of these start.

| Action | Time (units) |
| --- | --- |
| Set up workshop | 150 |
| Fit a kit | 150 |
| Take down workshop, or remove a kit | 100 |
| Keep a container out / let the workshop use it | 20 |
| Lay tube (per new tile) | 15 |
| Install riser | 200 |
| Remove riser | 100 |
| Remove one tube | 30 |
| Remove connected tubes | 100 |
| Update ledger | 150 |

Workshops and ledgers never need power. Tubes, terminals and controllers do, unless you turn that off.

When something goes right or wrong you get a little message over your head - "Workshop set up", "Fitted", "Tubes laid", "Riser installed", "Ledger updated", "Too far away", "You don't have access here", "That run is too long", "Tubes only run inside a building or a claim", "That run leaves the building or claim", "Not enough tube sections", "There is no floor above this square", "You need a tube riser", "You need the kit in your inventory", "The terminal is offline".

---

## Sandbox options

All 18 live on their own page, "Father Maow's PZ System". Times are in timed-action units. If you add the mod to an existing save before these get written, it uses the same defaults.

| Option | Default | Range | What it changes |
| --- | --- | --- | --- |
| Workshop reach, in tiles | 4 | 1-10 | How far each workshop reaches on its own floor in every direction. 4 = a 9x9 square, which covers most bedrooms even with the bench against a wall. |
| Workshop reach with the Organized trait | 6 | 1-12 | Used instead of the normal reach for Organized characters. 6 = 13x13, most living rooms and garages. |
| Workshop reach with the Disorganized trait | 3 | 1-10 | Used instead of the normal reach for Disorganized characters. 3 = 7x7. |
| How close you must stand to the workshop | 2 | 1-5 | The network is only available while you're this many tiles or fewer from a workshop, same floor. |
| Workshop reach stays in its room | Off | On/off | Off - reach goes through interior walls (odd rooms, the closet next door). On - only containers in the workshop's own room. |
| Time per trip | 25 | 1-200 | Base length of every trip bringing items to you or sending them back. 25 is about half a second at normal speed. Slowing moodles and traits apply. |
| Extra time per item in a trip | 4 | 0-50 | Added for every item after the first when several travel together. |
| Tube travel time per tile | 2 | 0-20 | Added per tile of tube between your workshop and the one holding the item. 40 tiles at 2 adds about 1.6 seconds. |
| Dispatch travel time per tile | 1 | 0-20 | Added per tile of straight-line distance between workshops linked by a Dispatch Controller. |
| Travel time per floor | 12 | 0-100 | Added per floor between the workshops, for tubes and dispatch. |
| Tube noise radius | 12 | 0-60 | Compressor noise this many tiles around the far workshop on every tube trip. Zombies hear it. 0 = off. |
| Dispatch noise radius | 6 | 0-60 | Noise around the far workshop on dispatch trips. 0 = off. |
| Longest single tube run | 60 | 5-200 | Most tiles you can lay in one run. |
| Time to lay each tube section | 15 | 1-100 | Laying time per new tile in a run. |
| Time to update a ledger | 150 | 10-1000 | How long writing takes when you update an Inventory Ledger. |
| Tubes, terminals and dispatch need power | On | On/off | On - tube lines need a powered station, terminals and controllers need power where they stand (grid or generator). Off - they always work. Workshops and ledgers never need power. |
| Easy Mode. Pussy. | Off | On/off | On - tube sections, risers and all three kits go back to the cheap first-build recipes (see Easy Mode recipes). No welding, lower skill levels, a fraction of the loot. Everyone gets the matching recipes when they load in, so flip it and rejoin. Off - the real costs. |
| Debug logging | Off | On/off | Writes network decisions (rejected moves, filtered containers) to the console. For testing only. |

---

## Multiplayer

Built for dedicated servers. The server runs it and every client needs it too. Add FatherMaowsPZSystem to the server's mod list. The mod has to match on the server and every client, and sandbox options come from the server.

- **The server has the final say on every move and every change.** Your client shows network contents, the windows and the floor highlights. It moves nothing.
- **Item moves** - every trip is a networked timed action. The server works out the network fresh (no cache), re-checks access and room in the container, moves only items that are still where they're expected to be, syncs them, and makes the noise.
- **World changes** (workshops, exclusions, kits, tubes, risers, writing the ledger) are requests the server applies after checking you're within 3 tiles of the object or square on the same floor (for a tube run, within 3 tiles of either end), that you have access, and that you have the materials. The server takes and gives back the items itself.
- **Craft guard** - for recipes done from the floor, the server drops any container from the craft that neither vanilla (2 tiles, 5 for vehicles) nor your network can reach. Normal crafting next to a crate isn't affected.
- **Access,** checked before every move - the vanilla safehouse loot rule, the Jeeve's Claims "containers" right when that mod is loaded, vanilla padlocks on player-built containers, and per-container exclusion. Whoever may take from the containers on a square may set up workshops and tubes there. Forced moves by non-members or visitors without rights get rejected.
- Workshops live on the furniture itself and sync like any other object. Tubes, risers and the list of workshops are kept by the server and sent out after every change, and clients ask for it when they join. So a second player sees tubes appear live, and still sees them after reconnecting.
- Two players fetching the last item at the same time - one gets it, the other's trip moves nothing.
- Split-screen players each get their own tube run in progress.

---

## Compatibility

- Requirements - none. Build 42.22 or newer.
- **Jeeve's Claims** (optional) - claim areas define where a network can reach, including up to 10 tiles of yard on building claims, and custom or plot claims on player-built land. Its per-claim "containers" right is checked before every move, because its own protection only covers vanilla transfers and crafts.
- It hooks into the crafting screens' container list, the ingredient transfer before a craft and the tool return after one. It wraps them, doesn't replace them.
- No vanilla items, recipes or files overridden. Vanilla items, tags and icons only.
- Father Maow's Inventory Overhaul runs alongside it on my server.
- The Build 42 build menu also sees network items.

---

## Limits and known issues

- Single player has no safehouse claims, so player-built bases there only get Tier 1 (tubes and dispatch need a claim or a map building). Map buildings get every tier. What to do about that hasn't been decided yet.
- Tubes, risers and fitted kits have no world art, only floor highlights. Kits disappear into the workshop furniture.
- Each tube run is one L shape. Complicated lines need several runs, up to 60 tiles each by default.
- Tube tracing stops after 4000 squares per network. If you hit that, I'd honestly love to see the base.
- A network only reaches squares the server has loaded. Unloaded squares are skipped, so building-sized networks are the sweet spot.
- Recipes that can be done from the floor use network items where they sit, with no trip time. The craft guard still covers them.
- Fetching into your own inventory doesn't check how much you can carry. Maybe don't Fetch all on the bricks.
- Terminal Store only takes from your main inventory, not bags, and skips worn, held, favorited and hotbar items.
- A ledger holds up to 600 entries, and item names are written in the server's language.
- If a workshop's furniture gets destroyed, the workshop is ignored from then on, it just isn't cleaned out of the list.
- The preview, poster and icon are placeholders.

---

## Installing, existing saves

- Subscribe and enable Father Maow's PZ System. On a server, add FatherMaowsPZSystem to the mod list.
- Works when added to an existing save. Nothing in the world changes until you set up a workshop.
- Kits fitted to a workshop come back when you remove them or take the workshop down, so if you ever pull the mod, take your workshops down first and get your kits back.

That's everything. Go build the mf, try not to get eaten while the compressor's going.
