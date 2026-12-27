# Father Maow's Cars Pass Through Animals

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3850466819) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 1.0.4, for Build 42

---

Dusk on a farm road, headlights on, and for once you're making good time. A deer steps out of the ditch. You see it, it sees you, and neither of you does a damn thing about it. Thud. The car bucks like you hit a curb, there's a deer in the road, and every rotting asshole within earshot just heard the whole thing.

Not anymore. With this mod, cars drive straight through animals.

## What it does

When a car is moving with the engine running, the game checks every animal on the tiles around it, and if one's in the way, that's a hit. This mod switches that check off. So -

- **No hit.** The animal isn't hurt, isn't killed and doesn't get knocked around.
- **No bump.** Your car doesn't get shoved back, and it takes no damage from the animal.
- **No thud.** No hit sound either.

It covers every animal the game runs as an animal - deer, rabbits, cows, pigs, sheep, chickens and the rest of the Build 42 lot, plus modded ones built on the game's animals (Companion Dogs' dogs, for one).

Everything else is vanilla. Animals still walk around parked cars. You can still hunt them, butcher them and slaughter them the normal way. Dead animals are corpses, not animals, so cars treat those the same as before.

## How it works

In multiplayer, the driver's own game decides whether their car hit an animal, and then tells the server. That's why this one has to run in every player's game, not just on the server. It's a Java patch, and ZombieBuddy is what loads it.

It does two things -

1. **In your game** - the "did this car hit this animal" check always answers no. That's the whole fix. Same in single player, on a host, and for every driver in multiplayer who has it running.
1. **On the server** - a backstop for players whose game doesn't run it. Their game still spots the hit and reports it, and the server ignores the report, so the animal isn't hurt. Their car still bumps into it on their end, though, and on their screen it might look like they clipped it.

## Requirements

- [ZombieBuddy](https://steamcommunity.com/sharedfiles/filedetails/?id=3619862853) 2.3.4 or later, installed and running on the server AND in every player's game. Yes, every player. See How it works.
- Build 42.22 or later. Build 42 only.

## Setup

**Server**

1. Make sure ZombieBuddy (2.3.4 or later) is installed and running on the server.
1. Add this mod to the server's mod list, along with ZombieBuddy.
1. Approve the jar in ZombieBuddy - on a PC that has ZombieBuddy, enable this mod and start a game. ZombieBuddy asks you to approve it. Check that the hash it shows matches this one before you say yes -

   `c0e7c2b9eaa28bf778028230e0d36e5b9020db551efce6ad19e88138c456f4e5`

   The same source always builds the exact same file with the exact same hash, so if it doesn't match, don't approve it, and come yell at me.
1. Get that approval onto the server too. ZombieBuddy keeps it in its approvals file on the PC you approved it on, and how you copy that over depends on your host.
1. Restart the server and check the console for this line (yes, it still says 1.0.0, the Java hasn't changed since) -

   `[CarsPassThroughAnimals] v1.0.0 loaded: cars pass through animals`

**Players**

1. Install ZombieBuddy in your game. Its Workshop page walks you through it.
1. Join the server. When ZombieBuddy asks about this mod's jar, check the hash above, then approve it.
1. That's it. If your game isn't running it, you get a note when you load in, once a session, saying why.

## What you'll see in the logs

Each player's console says whether it's running in their game -
`[CarsPassThroughAnimals] Java active in this game: cars pass through animals`  
As each player joins, their game tells the server too, and the server log names them either way. Somebody without it looks like this -
`[CarsPassThroughAnimals] WARNING: <player>'s game does NOT run this mod's Java (no ZombieBuddy): their car still bumps into animals; the server doesn't hurt the animals`  
That's your list of who to nag, before anybody hits a single deer.

When a player without it does hit an animal, the server logs that as well, at most once every 10 minutes per player, counting the ones in between -
`[CarsPassThroughAnimals] ignored 3 car-animal hits reported by <player>'s game, which doesn't run this mod's Java (no ZombieBuddy, or the jar not approved). Their car still bumps into animals; the animals aren't hurt.`

## Good to know

- **It's all animals or nothing.** No sandbox option to pick which ones. If you miss mowing down deer, take the mod off.
- Players without it still get bumped. The server keeps the animal safe, but it can't reach into their game and stop the bump, and other players without it might see that bump on their screens too. Get them ZombieBuddy.
- It's tied to 42.22's car-animal code. After a big game update, check the console for the loaded line, and hit me up if cars start eating deer again.
- Also tested offline - a check that every part of the game it touches exists in the real game files, and a test that the patch, applied to the real game code, skips the hit like it should.
- If it breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

## Credits

Made by ojinyx. Built on [ZombieBuddy](https://steamcommunity.com/sharedfiles/filedetails/?id=3619862853), which does the heavy lifting of letting a mod patch the game.

---

## Change notes

### 1.0.4 - One percent sign too many

Since Build 42.23 the note you get when this mod's Java isn't running was slightly broken. The reason in brackets came out with a stray "$s" stuck to the end, and the game dropped a warning in its log every time it showed the note. All because of a percent sign in the folder name it tells you about. One character. That's the whole bug.

- The note reads right again, reason and folder name included.
- That's the only change. The Java is the exact same file with the same hash, so nobody approves anything again. Update and restart the server.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.0.3 - Roll call, take two

Last update said the server log would tell you who's running this mod's Java and who isn't. It did not. Your game was shouting its name while the door was still closed, and the server never heard a word.

- Your game now waits about 5 seconds after you join, then tells the server. If the server is still busy letting you in, it tries again every 10 seconds until it gets an answer, six times at most.
- The log gets one line per join, whether that player has it running or not, so a quiet log no longer passes for "everyone's fine".
- The Java is still the exact same file, same hash, so nobody approves anything again. Just update and restart the server.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.0.2 - Roll call

- When you join a server, your game now tells the server whether it's running this mod's Java, and the server log names you either way. Server owners see who's still bumping into deer the moment they log in, not only after the first thud.
- The Java is the exact same file as before, same hash, so nobody approves anything again. Just update and restart the server.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).
