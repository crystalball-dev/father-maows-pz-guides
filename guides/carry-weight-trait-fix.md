# Father Maow's Carry Weight Trait Fix

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3848378007) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 1.0.1, for Build 42

---

You've spent months hauling generators and sacks of rice across Knox County, and your arms have the receipts. Strength 10. Strong. The game told you so. You heave a duffel bag onto your back, feel the straps dig into your shoulders, and the weight number says... 20. Not 30. Twenty. Same as some guy without the trait.

You are not crazy. Unified Carry Weight Framework quietly drops the vanilla strength traits, and this puts them back.

## What it does

Makes Strong, Stout, Weak and Feeble count toward carry weight again when Unified Carry Weight Framework (UCWF) is active.

And UCWF is active as soon as *any* mod uses it. Evolving Traits World (Hoarder, Pack Mouse, Pack Mule) and Beyond Ten (Strength mastery) both do, so if you run either of those, you've probably had this problem without knowing it.

## Why it broke

In vanilla, those four traits change your carry weight as a multiplier -

| Trait | Multiplier | Strength level that gives it |
| --- | --- | --- |
| Strong | x1.5 | 9 and up |
| Stout | x1.25 | 6-8 |
| Feeble | x0.9 | 2-4 |
| Weak | x0.75 | 0-1 |

(Strength 5 gets none of them. And yes, "9 and up" matters - with Beyond Ten's levels above 10, you're still Strong.)

The game sets that multiplier once, when the character loads. UCWF takes it over so several mods can change carry weight together. On every recalculation (when you spawn, every in-game hour, and when your client asks for an update, like when you log in) it resets the multiplier to 1 and builds its own from the mods registered with it. Nobody registered the four vanilla traits. So they just... stopped counting.

## How it works

It registers the game's own trait multiplier with UCWF, with the same values and in the same order the game checks them - Strong 1.5, then Weak 0.75, then Feeble 0.9, then Stout 1.25. Only one applies, and the first one your character has wins.

From there it combines with everything else the way UCWF intends -

> (game value + all additions) x all multipliers, capped at 50 if UCWF's "Cap max weight at 50" option is on

That 50 is UCWF's option, not the game's. The game itself doesn't stop your carry weight at 50. (Your inventory's own capacity is a different number - it starts at 50 and the game won't take it past 100.)

Worked example - base carry is 8, and your Strength factor runs from 0.8 at level 0 to 2.5 at level 10. (so, Strength 10 is 8 x 2.5 = 20, and with Strong that's 20 x 1.5 = 30. Under UCWF without this fix, you get 20.)

- **Hoarder** - under UCWF the trait multiplier applies to the whole total, Hoarder's addition included, the same way Pack Mule's multiplier already does.
- **Beyond Ten** - its +1 carry per Strength level above 10 stays exactly +1. Beyond Ten divides its addition by the other multipliers, this one included, so nothing gets double-dipped.
- **Strength level changes** - when your Strength level changes (and the game swaps your trait), the fix asks UCWF to recompute right away instead of making you wait up to an hour for the next recalculation.
- **Any other trait change** (1.0.1) - an admin hands you Strong, a mod takes Weak away, whatever. Once every in-game minute the fix checks each player's multiplier and recomputes anyone whose changed, no level-up needed.
- Registering again replaces, never stacks, and the level-change check is never doubled up on a reload.

Real case from my server on 29 November 2026 - Strength 13, Strong, Hoarder and Pack Mule showed 40. With the fix it was 50, capped from about 59. My server turned that cap off on 8 December 2026, so there it's about 59 now. That's a fuckton of extra canned beans.

## Setup

Enable Unified Carry Weight Framework and this mod, along with whatever uses UCWF (Evolving Traits World, Beyond Ten, etc.). That's it. Nothing to configure. The new carry weight kicks in on the next UCWF recalculation - spawn, the next hour, login, a Strength level change, or within an in-game minute of one of the four traits changing.

No options of its own. The only related one is UCWF's "Cap max weight at 50", which caps the combined total at 50.

## Multiplayer

Has to be on the server and every client. It runs on the server and in single player, where UCWF does the carry weight math. Multiplayer clients don't run it. After an update, the server and every player need the same version, or you get kicked at join.

It's been running on my server since 29 November 2026.

## Compatibility

- Build 42 only. Checked against game 42.22.
- Requires [Unified Carry Weight Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=3682045254) by MusicManiac. Checked against UCWF 2.1.1. Loads after it.
- Adds one modifier to UCWF. No UCWF files replaced.
- Plays nice with Evolving Traits World (Hoarder, Pack Mouse, Pack Mule) and Beyond Ten (Strength mastery).
- Changes nothing in vanilla outside UCWF. It just puts back the vanilla trait effect UCWF drops.

## Good to know

- Only does anything while UCWF is active. Without UCWF it does nothing and says so in the console.
- If a later UCWF version handles these traits itself, take this one out. Its job will be done.
- 13 automated tests on the game's own Lua engine, on top of running on my server - the bug itself (Strong 30 dropping to 20), each trait matching the game without UCWF, Strong + Hoarder + Pack Mule capped at 50 (56 without the cap), stable across hourly recomputes, Strength level changes applying at once, a trait changing without a level-up counting within a minute, one registration only, and running on the server but not on clients.
- Console lines start with [FatherMaowsCarryTraitFix]. An "installed" line means it's working. "Unified Carry Weight Framework not found; nothing to fix" means exactly that. A "recompute error" or "trait check error", send it to me on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

## Credits

Unified Carry Weight Framework by MusicManiac. Fix by ojinyx, for every Strong survivor who's been carrying like a weakling and didn't know why.

---

## Change notes

### 1.0.1 - Any trait change counts

- Before, carry weight only caught up right away when your Strength level changed. An admin handing you Strong, or a mod taking Weak away, waited for the next in-game hour. Now the fix checks every player's Strong, Stout, Weak and Feeble once an in-game minute and recomputes anyone whose changed.
- Fixed the description. It said the game never lets you carry more than 50 because a player inventory holds 50. Wrong - the 50 is Unified Carry Weight Framework's own cap option, and the game doesn't stop carry weight there.

Server and every player need the update, then restart the server. If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).
