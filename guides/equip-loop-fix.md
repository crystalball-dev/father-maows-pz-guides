# Father Maow's Equip Loop Fix

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3847962417) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 1.1.1, for Build 42

---

The fence behind the hardware store rattles, and the first one comes over it in a heap. You swap to your sledgehammer. It's in your hands. Then it isn't. Then it is again, and again, and again, your guy fumbling it on and off like a cursed magic trick, while the smell of rot gets a lot closer than you'd like.

You are not crazy, and you are not bad at the game. It's a Build 42 multiplayer bug, and this mod fixes it.

## What's actually going on

When the server changes what's in your hands, it tells your game. Your game answers every one of those messages with what's in your hands. And when your game asks for a change, the server sends that change right back to you as well. The two of them are basically playing catch with your weapon.

With one hand state on the wire that's fine, everybody agrees, done. With two different ones in flight at the same time, they keep overtaking each other - each answer flips the other side, which answers again, and it just keeps going. Your weapon goes on and off, on and off...

Two things put that second state on the wire -

- **A weapon swap** where putting one weapon away and taking the other out finish on the server closer together than a network round trip.
- **Zombies.** In multiplayer your game runs some of the zombies near you. When one climbs through a window, climbs over or down a fence, lands from a fall, falls to its knees or drops what it's holding, your game sends the server a hand update. For a zombie. Yeah. That can't actually be built for a zombie, so your game sends a leftover copy instead - your own hands, as they were the last time it sent them. The server takes it as yours and puts your old hands back. In a horde that's many times a second, and that's what kicks the loop off.

## How it got me

On 2026-12-04 I was alone on my own server, running 1.0.0 of this very mod. I swapped weapons, the loop started on the spot, my guy kept equipping and unequipping, slowed to a crawl, and a horde caught up with him. Taken out of the fight by my own bug fix. Incredible stuff.

My game sent 845 of those leftover updates that session, up to 330 in ten seconds, and with nobody else online the server accepted every single one as mine. 1.0.0 didn't catch it, for two rather embarrassing reasons -

1. Its first rule only skips updates naming items you don't carry. These were my own items.
1. Its second rule ("copied empty hands") could never fire, for anybody. The server swaps your own ID into the update before the rule ever looked at it, so that rule sat there doing absolutely fuck all.

## What it does now

**On the server** (ZombieBuddy required) -

- **No echo.** After the game applies your hand update, the server doesn't send it back to you, as long as a) your update is what triggered the send and b) the server now holds exactly the items you named. If it couldn't do what you asked, or it has a change of its own waiting, the send goes out like normal. Other players still see your update. This is the part that breaks the loop.
- **Items you don't have.** It still skips a hand update that names an item you aren't carrying.

**In your game** (only if you run ZombieBuddy and approved the jar) -

- **No leftovers.** Your game doesn't send hand updates for zombies anymore. No copy of your old hands, nothing. The zombie still drops whatever it was holding.

The old "copied empty hands" rule is gone. It never fired, and a version that did could leave the server thinking you hold something your own game doesn't show.

Either half on its own ends the horde kind of loop. Only the server half ends the fast-swap kind, so the server half is the one you can't skip.

Everything else goes to the game untouched. If the game changes how hand updates work, or something throws an error, each part switches itself off, writes one line in the log saying so, and the game handles equips like it always did.

## Requirements

- [ZombieBuddy](https://steamcommunity.com/sharedfiles/filedetails/?id=3619862853) 2.3.4 or later, installed and running on the dedicated server. Optional on players' PCs, where it turns on their half.
- Build 42.22 or later. Build 42 only.
- A dedicated server. Multiplayer bug, multiplayer-only fix.

## Server setup

1. Get ZombieBuddy 2.3.4 or later running on the dedicated server.
1. Add Workshop item 3847962417 and the mod ID FatherMaowsEquipLoopFix to the server's mod list.
1. Approve the jar in ZombieBuddy - on a PC with ZombieBuddy, enable this mod and start a game, and ZombieBuddy asks. Tick **Save decisions to disk**, or the approval only lasts that session. Check the hash matches before you say yes. For 1.1.1 it's -

   `e4d22354a89ecbdac4b695ac37ebce6ecc1892407d217975f4767167dd893861`

   Same source, same file, same hash, every time. If it doesn't match, don't approve it, and come yell at me.
1. Get that approval onto the server **before** the server starts with the new version. ZombieBuddy skips a jar it hasn't approved, and then your server runs with no fix at all. How you get it there depends on your host, so I can't give you one recipe for it.
1. Restart the server and check the console for this line, plus ZombieBuddy's own lines patching the hand updates in two places -

   `[EquipLoopFix] v1.1.1 loaded`

**Updating** - new jar, new hash. The server and every player who runs ZombieBuddy approve it again.

**Players** - nothing required. If you run ZombieBuddy, approve the same hash when it asks (tick Save decisions to disk) and your half switches on.

## What you'll see in the server log

One line when somebody joins, saying if their half is running or why not, so you know who still has to approve the jar (they see it over their head too).

When it steps in for somebody (the first time straight away, then at most once a minute) -
`[EquipLoopFix] <player>: skipped N hand update(s) naming items they don't carry, didn't echo M of their own update(s) back to them`  
A "didn't echo" count that keeps climbing means it was stopping a loop. Good.

## Good to know

- Players without ZombieBuddy still send leftover hand updates when zombies climb near them. The server half keeps those from looping, but one can still flip that player's hands on the server for a moment, until their game answers the next hand change.
- The server log can still show rejected hand updates ("wrong player connection index"). Those come from players who haven't got the current version running yet. Harmless, just chatty.
- It comes with tests against the real game files, including a tick-by-tick model of the game's hand sync that reproduces the 2026-12-04 loop with the plain game and with 1.0.0, and shows 1.1.0 ending it.
- No mod options, no sandbox options. Nothing to tune.
- If it breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

## Credits

Made by ojinyx. Found on 2026-11-28 on my own server, game 42.22.2, by digging through a player's client log and the server log. It came back on 2026-12-04 and got me, so I went back in with my own log, the server log and the game's code until the real cause showed up. Built on [ZombieBuddy](https://steamcommunity.com/sharedfiles/filedetails/?id=3619862853), which does the actual heavy lifting of letting a mod patch the game.

---

## Change notes

### 1.1.1 - Zombies don't have a say in what you're holding

A zombie leaning on a window was making your game send the server a hand update. On every single frame. A couple of them at the living room window and that's hundreds a second, and the server wrote two log lines about each one. On my server one 13 minute log was about 70% zombies asking about hands.

- Your game doesn't send those at all anymore. 1.1.0 already stopped them from messing with your weapons, this stops the spam too.
- Your own equips work exactly like before, and zombies still drop what they're holding.
- Server owners, the log now gets one line per player when they join, saying whether their half is running, and if not, why. No more guessing who still has to approve the jar.
- Players whose half isn't running get one short line over their head when they join. Once. It won't nag.
- The server's "didn't echo" line now says "since their last line" instead of "in the last minute", because that's what it was always counting.

Heads up - the jar changed, so everybody approves it again. Server owners, get the new approval onto the server **before** it starts with 1.1.1, or ZombieBuddy skips the jar and you run with no fix at all. Players who run ZombieBuddy approve it too, and until they do their half is off.
`e4d22354a89ecbdac4b695ac37ebce6ecc1892407d217975f4767167dd893861`

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.1.0 - It got me, so I fixed it for real

On 2026-12-04 the equip loop came back on my own server, with 1.0.0 running, right after a weapon swap, and a horde caught me mid-fumble. Turns out the real cause wasn't quite what I thought.

- The server no longer sends your own hand update back to you when it did exactly what you asked. That's what kept the server and your game answering each other forever.
- If you run ZombieBuddy, zombies climbing near you no longer make your game send a leftover copy of your old hands.
- It still skips hand updates naming items you don't carry.
- The "copied empty hands" rule is gone. It never fired, not once.

Heads up for server owners - the jar changed, so approve the new hash on the server **before** it starts with 1.1.0, or ZombieBuddy skips the jar and you run with no fix at all. Players who run ZombieBuddy approve it too.
`69b6e228339ed2d4b2686029380ab9d7975e7f65aef672bcea2618ab23032066`

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).
