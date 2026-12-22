# Father Maow's Horde Performance

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3857534942) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 1.0.0, for Build 42

---

The street is wall to wall with them. The smell hits first, then the noise, a low wet groan from a few hundred throats at once. You've got a rifle and a full magazine, and for once you feel rather good about your odds. You raise the gun.

The screen stops. The groaning stops. Somewhere in Knox County your computer is doing very hard math about every single one of those assholes, and you are standing there, frozen, waiting to find out how this ends.

This mod stops that freeze. Raise a gun into a horde and the game keeps running.

## What it does

Every frame you aim a gun, the game picks out every zombie within 2.75 tiles of your line of fire, all the way out to the gun's full range, and hands each one to the physics engine as a target, whole skeleton and all. That's fine with five zombies. With a horde it's hundreds of them, every frame, and the physics engine grinds through the whole pile every step. The kicker - a shot only ever checks the nearest 20 of those targets. The rest are pure dead weight.

It also snowballs. When the frame rate drops, the game runs more physics steps per frame to catch up (up to 8), each one chewing through the same pile. Slow frame, more steps, slower frame. That's your freeze.

This mod narrows that 2.75-tile radius while you hold a gun near a crowd, so only about 20 zombies become targets instead of hundreds. Melee was never affected, so it isn't touched.

## How it works

- **Only in a crowd.** With 20 or fewer zombies in reach, the game's own 2.75 tiles stays. Nothing changes until there's a crowd worth worrying about.
- **Never narrower than a bullet needs.** The radius never goes under 1.05 tiles. The game measures from a zombie's feet to your line of fire, so any zombie a bullet could touch, anywhere from its feet to its head, is within about 0.9 tiles of that line. Every zombie your shot could actually hit stays a target.
- **Shotguns get more room.** Anything with pellet spread never goes under 2.0 tiles, so spread pellets keep their reach.
- **Really dense crowds keep more than 20.** If 140 zombies are packed inside that 1.05-tile line, all 140 stay. The floor wins over the number.
- **Already set when you raise the gun.** It keeps the radius right the whole time a gun is in your hands, not only while aiming, so the very first frame of aiming is covered.
- **Gone when you're done.** Put the gun away, swap to melee, die, or switch it off, and the game's own 2.75 tiles is back.

It looks at the zombies near you every 150 ms, and picks a new radius when you turn more than about 3 degrees or move a quarter tile. Its own cost didn't even show up in my measurements.

## The numbers

Measured on a local dedicated server with a real game connected, this version -

- **1,131 zombies lined up in front of you.** Without the mod, about 440 of them become targets the moment you aim. With it, about 140. The extra time aiming adds to every frame dropped from about 6.3 ms to about 3.7 ms.
- **The same crowd, moving.** Targets went from 181, 90 and 154 down to 80, 21 and 29 across three runs, and the slowest frames (the worst 1%) from 23, 14 and 10 ms down to 13, 9 and 9 ms.

The freeze that started all this, recorded on my own server, had the game spending about 9 seconds with roughly 90% of its time inside that physics step, starting the exact moment it built gun targets out of a horde. That's the step this mod puts on a diet.

## Sandbox options

On their own page, Horde Performance.

| Option | Default | Choices | What it changes |
| --- | --- | --- | --- |
| Guns in a crowd: fix the freeze | On | On / Off | Off gives you the game's own behaviour, freeze and all |
| Guns in a crowd: zombies kept as targets | 20 | 5 - 200 | About how many zombies near your line of fire stay targets while you aim |

## Multiplayer

- Only your own game ever builds these targets, from your own aiming and shooting. The server never does. So the fix runs in each player's game, and the server just needs it in the mod list like any other mod.
- The Sandbox options come from the server, so the server owner sets them for everyone.
- No Java, nothing for ZombieBuddy to approve. Plain Lua. Works in single player too.

## Compatibility

- Build 42.23 or later. Build 42 only.
- Works with modded guns. Anything the game treats as a ranged weapon gets the same treatment, and anything with pellet spread gets the shotgun floor.

## Good to know

- **It fixes the gun part of a horde, not the whole horde.** A few hundred zombies still cost what they cost - their brains, their animations, all of it. The game also looks over every loaded zombie each frame you aim, and that part stays (a few milliseconds a frame with a couple thousand of them loaded). What goes away is the pile-up in the physics engine.
- In split screen it follows the first player, same as the game's own aiming update.
- Shotgun pellet spread is worked out deep inside the physics engine, so shotguns keep 2.0 of the 2.75 tiles to be safe.
- Your console says it's on at game start, and while it's working you get one line a minute, at most, saying how much it narrowed and how many zombies were in reach.
- If a future game update moves the setting it relies on, it logs one warning and gets out of the way. No errors, no weirdness, just the game's own behaviour.
- If it breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

## Credits

Made by ojinyx, out of pure spite at a frozen screen in the middle of a horde.

---

## Change notes

### 1.0.0 - Guns in a crowd

First release. Raising a gun into a horde no longer turns hundreds of zombies into physics targets every frame.

- While you hold a gun near a crowd, the game's 2.75-tile target radius around your line of fire is narrowed so about 20 zombies stay targets (Sandbox, 5 - 200).
- Never narrower than 1.05 tiles for bullets, so every zombie a shot could hit stays a target. Shotguns never go under 2.0 tiles.
- With few zombies around, or no gun in your hands, the game's own radius stays.
- Runs in each player's game. Add it to the server's mod list, nothing to approve.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).
