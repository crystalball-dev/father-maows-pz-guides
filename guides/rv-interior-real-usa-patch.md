# Father Maow's RV Interior x Real USA Patch

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3838717919) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 1.5.3, for Build 42

---

You've finally found it. A camper, keys in the ignition, a full tank, parked on the shoulder of some highway with the whole of America ahead of you. You open the door and step inside, ready to see your cozy new home on wheels... and you are standing in a field. Wind, grass, mountains. Somewhere between Washington and Montana, apparently.

Yeah. That's what Project RV Interior does on the Real USA map without this patch. This patch makes them work together, so stepping into your RV puts you in your RV.

## Why it broke

Project RV Interior keeps its rooms in a little map of its own, tucked onto the Kentucky map. Real USA's country map is a whole separate world, so those rooms never load there, and the spot where they should be is just Real USA's own land. Hence - field. Montana.

## What it does

- Carries the same RV rooms in a map folder that belongs to Real USA's world, 260 cells south of the country where there's nothing else, and moves every room Project RV Interior hands out to match.
- Adds 62 rooms of my own for every size of RV on top of Project RV Interior's 38, so a world has 100 of each. Vans, buses, campers, the big empty trailers, all of it.
- Rooms already handed out in a save, to vehicles and to players inside one, move along the next time it loads.
- The "get out" option only shows when you're actually inside a room.
- Vehicles from other mods that Project RV Interior supports work the same way.
- Doesn't replace a single file of any other mod.

It only acts in a Real USA country world with the room folder in its map list. Anywhere else, Kentucky included, all it does is let you into the Double Decker Bus. If the folder is missing it also does nothing and leaves a warning in console.txt, on a line starting with [RVInteriorRealUSA].

## Setup

**New single player world** - enable it with Project RV Interior and Real USA, start a Real USA world. Done.

**Existing single player save** - a save keeps its own list of map folders, so one made before the patch needs the folder added. This mod comes with a little script for that, add-to-save.ps1, in its folder.

1. Stuck where the bug dumped you? Load in and use "get out" first.
1. Close the game. Fully. Back up the save. Seriously.
1. Open PowerShell in the mod's folder and run this, with your own save's folder in it -

   `powershell -ExecutionPolicy Bypass -File add-to-save.ps1 -Save "C:\Users\<you>\Zomboid\Saves\Sandbox\<save>"`
1. Load the save.

It adds "RV Interior RealUSA" to the front of the save's map list and keeps the old file as map\_ver.bin.bak. If the save isn't a Real USA save, it changes nothing.

**Multiplayer** - add the patch to the mod list, and **RV Interior RealUSA** to Map= **before** Real USA Country. Order matters. Every player needs it.

## Getting out

On servers -

- You come out at the RV, wherever it's been driven since you went in.
- Still stuck in a room 5 seconds after getting out? You're put back at the RV, in your seat.
- Right-click inside a room for the emergency exit. It only shows in a room.
- Nobody gets left in there. Log out in a room, come back a week later to find the RV gone and the room given to somebody else, and you still get out - at your RV's last spot, or wherever you last stood outside.

Running [RV Exit Fix](https://steamcommunity.com/sharedfiles/filedetails/?id=3823608653)? In a Real USA world this patch does those parts for it, so its emergency exit only shows in rooms. Without it, the patch brings its own.

## Claimed RVs

For servers with [Jeeve's Claims](https://steamcommunity.com/sharedfiles/filedetails/?id=3674013419). Claim your RV's room as a safehouse and add your friends, and they can now actually get in and out of the damn thing, even if the RV itself is claimed too. They don't get to drive it, strip it or tow it, that's still the RV's own list. Strangers stay out unless you opened the claim to the public, the server checks. And anyone who's already inside can always leave, member or not.

## Running out of rooms

A vehicle keeps its room forever once someone's been inside. Once all 100 of a size are taken, "Get In To RV" just... does nothing. On servers you get told instead, and the log says which kind ran out.

Admins get **RV rooms (admin)** in the right-click menu. Every room handed out, who went in last and when, how many items are in it, whose safehouse it is, who's inside or logged out in there. Rooms whose RV is gone from where it was last seen come first, in red. From there -

- **Go to** the room, and **Go back**.
- **Free** - the room goes back to the pool and keeps its stuff for whoever gets it next. Wrong one? **Give back** undoes it, until another RV gets the room.
- **Wipe + free** - also deletes every item on its floors and in its containers, and the corpses. Furniture stays. Go there first, the server needs it loaded. Can't be undone, so it asks, and asks again before it touches a player's corpse.

It won't free a safehouse or a room someone else is standing in.

## Dead friends stay put

When anyone leaves a room, Project RV Interior clears the dead bodies around it. Your buddy's corpse and all their gear included. On Real USA player corpses now stay where they dropped. Zombie corpses still get cleaned up.

## The Double Decker Bus

A two-storey bus deserves a two-storey home. On Real USA the [Double Decker Bus](https://steamcommunity.com/sharedfiles/filedetails/?id=3774008303) gets a room of my own, 4x12 on both floors, with real stairs. Red seats and shelves downstairs. Kitchen, a double bed, bunks and a bathroom upstairs. 62 of them. And on any map, you can finally get in through its doors and keep the dashboard.

## The Oshkosh

Project RV Interior puts the ['86 Oshkosh P19A](https://steamcommunity.com/sharedfiles/filedetails/?id=2566953935) in the same 2x2 cab as the minivans. On Real USA it gets the 2x3 van room instead, all three versions, single player and servers. One that already had the cab gets a fresh van room on its next visit, and the old cab stays reserved until an admin frees it.

## Compatibility

- Build 42.22 or later.
- Requires [[B42] Project RV Interior](https://steamcommunity.com/sharedfiles/filedetails/?id=3543229299) and [Real USA](https://steamcommunity.com/sharedfiles/filedetails/?id=3829712469), loads after both.
- If Project RV Interior ever changes its rooms, this patch needs an update to carry the new ones. It says so in the log on start.
- RV Exit Fix - optional, see above.
- [Companion Dogs](https://steamcommunity.com/sharedfiles/filedetails/?id=3740052292) - it had the same Kentucky idea of where RVs are, so on Real USA your dog got packed away and brought back every time you crossed an invisible line. Now only real room trips count.
- Other maps - untouched, except that the bus lets you in.

## Good to know

- Taking it out of a save - get everyone out of their interiors first, and back up.
- No items, no recipes, no options. It's plumbing. Very important plumbing.

## Credits

[B42] Project RV Interior and its interior map by Mickey Knox. This patch includes a copy of that map's files, moved to a new spot. The 62 extra rooms of each size and the bus are mine, built from the game's own tiles. Real USA by its authors. Patch by ojinyx, who just wanted to walk into a camper and end up inside the fucking camper.

---

## Change notes

### 1.5.3 - no squatters in your RV

- **A-Life NPCs stay out of RV interiors.** Project A-Life plans its groups around wherever you're standing, and its own RV Interior support only knows the Kentucky rooms. On Real USA it figured you were standing in your RV room, so it dropped groups out past the edge of the map right next to everybody's campers, and even wrote RV rooms down as homes worth raiding. Now, as far as A-Life is concerned, you're outside with your RV, and that's where its stuff happens.
- Any A-Life stragglers already hanging around out there get sent back to A-Life, and every RV room it had down as somebody's home is forgotten. Your companions are left alone.
- **No more zombie roommates.** The game sometimes drops a zombie into a room the first time it loads, and A-Life NPC bodies could get left behind out there as plain zombies. While anyone is in an RV room, every zombie in the RV area gets removed on the spot. A zombie that used to be a player gets put down instead, so their body and their gear stay put.
- No A-Life on your server? The zombie part works anyway.
- Coming straight from 1.5.1? This also has the 1.5.2 fix, the Double Decker Bus's mechanics screen stays open now.

If anything feels off, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.5.2 - the bus gets its mechanics screen back

- **The mechanics screen on the Double Decker Bus stays open.** If you're an admin and opened it from out in front of the bus, it popped up, flashed, and fucked right off. The game closes that screen when you're more than 6 tiles from the middle of a vehicle, and this thing is nearly 8 tiles long. Now it counts from the end of the bus instead.
- Works on any map, Kentucky included. Every other vehicle is left alone.

If anything feels off, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.5.1 - lights on downstairs

- **The Double Decker Bus has power on both floors.** The generator sits on the roof, and with LG Extended Electricity a generator only reaches one floor up and one floor down. So upstairs had a microwave, and downstairs had... ambiance. There's a second generator now, tucked away outside where nobody has to look at it. Same thing if your server turned the vertical generator range down to 1 itself.
- Already got a bus with a room? Get out, get back in, give it about 20 seconds, and flip the light switch by the stairs. Nothing in there gets touched.
- It runs off the bus's battery like every other RV, so a dead battery still means sitting in the dark.

If anything feels off, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.5.0 - the Double Decker Bus gets an upstairs

- **The [Double Decker Bus](https://steamcommunity.com/sharedfiles/filedetails/?id=3774008303) has an interior now.** Two floors, 4x12 each, with stairs you actually walk up. Red seats, a table and shelves downstairs. Upstairs there's a kitchen, a double bed, bunks, and a bathroom with a door, because we're civilized. I built it from the game's own tiles, and there are 62 of them.
- **You can get into the bus.** It's so damn wide that the game decided you were too far from the door the moment you sat down, and threw you right back out. The dashboard popped up for a split second and fucked off with you. Now you stay in your seat and the dashboard stays with you. Works on every map.
- Getting out, the emergency exit, claims and the admin window all know about the upstairs. Leave somebody napping up there and Free and Wipe still won't touch the room.
- Zombie corpses upstairs get cleaned up when you leave, same as downstairs. Player corpses stay where they dropped.
- Put the bus in one of Project RV Interior's own sandbox lists? Then your pick wins and I keep my hands off.
- Existing saves just get it. Every RV keeps its room and its stuff.

If anything feels off, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.4.0 - way more rooms, and your friends can come in

- **100 rooms of every size instead of 38.** The 62 new ones are mine, built from the game's own tiles. Campers come with a bed, a sink, a fridge and a microwave, the long ones even get a bathroom with a door. Existing saves just get them, and every RV keeps the room and the stuff it has.
- **Claimed RVs.** With Jeeve's Claims, everyone you add to your RV room's safehouse can get in and out now, even when the RV itself is claimed too. They still can't drive it, strip it or tow it. Strangers stay out unless you opened the claim to the public, and the server checks. Heads up - the name you add has to be the account name, and they have a minute to accept.
- Can't get into somebody's RV? It tells you whose claim it is now, and whether that's the RV or the room inside, so you know what to bug them about.
- **Anyone inside can always leave.** A claimed room used to hide "Get Out From RV" from everybody who wasn't a member. Locking people in a camper was not the plan.
- **Logging out in a room that gets freed doesn't trap you anymore.** You come out at your own RV, even if that room belongs to somebody else's by then.
- The admin window shows which rooms are actually abandoned (RV gone from where it was last, how many items are in there, who's in there or logged out inside, whose safehouse it is) and puts those first. Free and Wipe ask before they screw somebody over, and won't touch a safehouse.
- Freed the wrong room? Hit **Give back** and the RV it belonged to gets it back, stuff and all. Works until another RV grabs the room or that RV gets a new one. A wiped room doesn't come back though, that shit is gone.
- Wipe takes the corpses too now. It asks first if one of them used to be a player.
- All out of van rooms, but your Oshkosh still has its old cab? You get the cab instead of nothing.
- The Companion Dogs fix from 1.3.0 only worked when Companion Dogs came first in the mod list. My bad. The order doesn't matter anymore.

If anything feels off, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.3.0 - the RV rooms get a landlord

Project RV Interior has 38 rooms of each size per world and never gives one back. Not even when the RV is a burnt-out husk in a ditch. My server had 32 of the 38 van rooms gone by 2026-12-08, and once they run out, "Get In To RV" just quietly does fuck all. So -

- Out of rooms? You get told now, and the server log says which kind ran out. It also logs how many of each are in use on every start.
- Admins get **RV rooms (admin)** in the right-click menu. Every room handed out, who went in last and when, where its RV is and who's in it. Go to it, go back, free it (stuff stays) or wipe and free it (floor items and container contents deleted, furniture stays, go there first). It won't free a room someone else is standing in.
- Player corpses stay put. Project RV Interior clears the dead bodies around a room whenever anyone leaves it, your dead buddy and all their gear included. Zombie corpses still get cleaned up.
- The Oshkosh's old cab shows up in the admin list, so it can finally be emptied and freed. The truck's room type gets fixed on its next visit too, so leaving cleans up around the whole 2x3 room.
- The emergency exit, the "still stuck after getting out" check and coming out at the RV wherever it's been driven now work without RV Exit Fix too. With it, same as before.
- Companion Dogs thought you walked in and out of an RV every time you crossed an invisible line on Real USA, and kept packing your dog away and bringing it back. Now only real room trips count.
- The log warns on start if Project RV Interior or RV Exit Fix change in a way this patch cares about.

If anything feels off, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).
