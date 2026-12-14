# Father Maow's RV Interior x Real USA Patch

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3838717919) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 1.4.0, for Build 42

---

You've finally found it. A camper, keys in the ignition, a full tank, parked on the shoulder of some highway with the whole of America ahead of you. You open the door and step inside, ready to see your cozy new home on wheels... and you are standing in a field. Wind, grass, mountains. Somewhere between Washington and Montana, apparently. Your camper is nowhere to be seen.

Yeah. That's what Project RV Interior does on the Real USA map without this patch. This patch makes them work together, so stepping into your RV puts you in your RV.

## Why it broke

Project RV Interior keeps its rooms in a little map of its own, tucked onto the Kentucky map. Real USA's country map is a whole separate world, so those rooms never load there, and the spot where they should be is just Real USA's own land. Hence - field. Montana. Sadness.

## What it does

- Carries the same RV rooms in a map folder that belongs to Real USA's world, 260 cells south of the country where there's nothing else, and moves every room Project RV Interior hands out 66,560 squares south to match.
- Adds 62 rooms of my own for every size of RV on top of Project RV Interior's 38, so a world has 100 of each. Vans, buses, campers, the big empty trailers, all of it.
- Rooms already handed out in a save, to vehicles and to players inside one, move along the next time it loads.
- The "get out" option only shows when you're actually inside a room.
- Vehicles from other mods that Project RV Interior supports work the same way.
- Doesn't replace a single file of any other mod.

It only acts in a Real USA country world with the room folder in its map list. Anywhere else, Kentucky included, it does nothing. If the folder is missing it also does nothing and leaves a warning in console.txt, on a line starting with [RVInteriorRealUSA].

## Setup

**New single player world** - enable it with Project RV Interior and Real USA, start a Real USA world. Done.

**Existing single player save** - a save keeps its own list of map folders, so one made before the patch needs the folder added. This mod comes with a little script for that, add-to-save.ps1, in its folder.

1. Stuck where the bug dumped you? Load in and use "get out" first.
1. Close the game. Fully. Back up the save. Seriously.
1. Open PowerShell in the mod's folder and run this, with your own save's folder in it -

   `powershell -ExecutionPolicy Bypass -File add-to-save.ps1 -Save "C:\Users\<you>\Zomboid\Saves\Sandbox\<save>"`
1. Load the save.

All the script does is add "RV Interior RealUSA" to the front of the save's map list, keeping the old file as map\_ver.bin.bak. It refuses and changes nothing if the save isn't a Real USA save or the file isn't laid out the way it expects.

**Multiplayer** - add the patch to the mod list, and **RV Interior RealUSA** to Map= **before** Real USA Country. Order matters. Every player needs it. Real USA's log mentions the extra folder, that line is just a note.

## Getting out

On servers -

- You come out at the RV, wherever it's been driven since you went in.
- Still stuck in a room 5 seconds after getting out? You're put back at the RV, in your seat. Checked once more 10 seconds later.
- Right-click inside a room for the emergency exit. It only shows in a room.
- Nobody gets left in there. Log out in a room, come back a week later to find the RV gone and the room given to somebody else, and you still get out - at your RV's last spot, or wherever you last stood outside.

Running [RV Exit Fix](https://steamcommunity.com/sharedfiles/filedetails/?id=3823608653)? Out east on Real USA it thinks you're inside an RV basically everywhere, so in a Real USA world this patch does those parts for it, and its emergency exit only shows in rooms. Without it, the patch brings its own.

## Claimed RVs

For servers with [Jeeve's Claims](https://steamcommunity.com/sharedfiles/filedetails/?id=3674013419). Claim your RV's room as a safehouse and add your friends, and they can now actually get in and out of the damn thing, even if the RV itself is claimed too. They don't get to drive it, strip it or tow it, that's still the RV's own list. Strangers stay out unless you opened the claim to the public, the server checks. And anyone who's already inside can always leave, member or not.

## Running out of rooms

A vehicle keeps its room forever once someone's been inside. Even after it's a burnt-out husk in a ditch. Once all 100 of a size are taken, "Get In To RV" just... does nothing. On servers you get told instead, and the log says which kind ran out.

Admins get **RV rooms (admin)** in the right-click menu. Every room handed out, who went in last and when, how many items are in it, whose safehouse it is, who's inside or logged out in there. Rooms whose RV is gone from where it was last seen come first, in red. From there -

- **Go to** the room, and **Go back**.
- **Free** - the room goes back to the pool and keeps its stuff for whoever gets it next. Wrong one? **Give back** undoes it, until another RV gets the room.
- **Wipe + free** - also deletes every item on its floors and in its containers, and the corpses. Furniture stays. Go there first, the server needs it loaded. Can't be undone, so it asks, and asks again before it touches a player's corpse.

It won't free a safehouse or a room someone else is standing in.

## Dead friends stay put

When anyone leaves a room, Project RV Interior clears the dead bodies around it. Your buddy's corpse and all their gear included. On Real USA player corpses now stay where they dropped. Zombie corpses still get cleaned up.

## The Oshkosh

Project RV Interior puts the ['86 Oshkosh P19A](https://steamcommunity.com/sharedfiles/filedetails/?id=2566953935) in the same 2x2 cab as the minivans. A big-ass fire truck with a broom closet inside. On Real USA it gets the 2x3 van room instead, all three versions, single player and servers. One that already had the cab gets a fresh van room on its next visit. The old cab stays reserved with whatever's inside until an admin frees it.

## Compatibility

- Build 42.22 or later.
- Requires [[B42] Project RV Interior](https://steamcommunity.com/sharedfiles/filedetails/?id=3543229299) and [Real USA](https://steamcommunity.com/sharedfiles/filedetails/?id=3829712469), loads after both.
- If Project RV Interior ever changes its rooms, this patch needs an update to carry the new ones. It says so in the log on start.
- RV Exit Fix - optional, see above.
- [Companion Dogs](https://steamcommunity.com/sharedfiles/filedetails/?id=3740052292) - it had the same Kentucky idea of where RVs are, so on Real USA your dog got packed away and brought back every time you crossed an invisible line. Now only real room trips count.
- Other maps and vanilla - untouched.

## Good to know

- Taking it out of a save - get everyone out of their interiors first, and back up.
- No items, no recipes, no options. It's plumbing. Very important plumbing.

## Credits

[B42] Project RV Interior and its interior map by Mickey Knox. This patch includes a copy of that map's files, moved to a new spot. The 62 extra rooms of each size are mine, built from the game's own tiles. Real USA by its authors. Patch by ojinyx, who just wanted to walk into a camper and end up inside the fucking camper.

---

## Change notes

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
