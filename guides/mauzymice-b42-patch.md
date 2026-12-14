# Father Maow's MauzyMice B42 Patch

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3835892769) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 1.2, for Build 42

---

You boot up Build 42, open character creation, and scroll the Species list looking for your mouse. Fox. Wolf. Fox again, basically. No MauzyMice. Somewhere in Knox County there's a mouse standing in the rain with nowhere to spawn, and honestly, that's just sad.

This patch brings the MauzyMice species from Anthro Survivors - Mauzymice over to Build 42, so you can pick it like any other species again.

## What it does

- Registers MauzyMice with the Build 42 version of Anthro Survivors. One species group, "MauzyMice", with one species, "MauzyMice".
- Male body - the original MauzyMice model and textures, untouched.
- Female body (new in 1.1) - before this, female characters wore the male model, and it clipped like hell under clothes. Now they get a MauzyMice body fitted to the female shape - the original fur wrapped around the vanilla female body, with the head, paws and tail kept exactly as they were. Same texture, same layout. Living and dead versions both.
- Female MauzyMice made before 1.1 switch to the female body on their own (new in 1.2) - in single player when the save loads, in multiplayer when they log in. No need to pick the species again, which plenty of servers don't even allow. Blood and dirt on the fur carry over.
- Works in multiplayer. The species is registered on the server too, because the Build 42 server also works out who's what species. Skip that and the server quietly turns your mouse into the default fox, which is some bullshit.
- Works around a mix-up in the Build 42 Anthro Survivors species code, and keeps working if that bug ever gets fixed.
- Names and IDs match the original, so it stays compatible with the original's species.
- Does not change the original mod.

## The fur

The fur counts as worn clothing you never see. Male and female are identical.

| Stat | Living fur | Dead fur |
| --- | --- | --- |
| Weight | 0 | 0 |
| Insulation | 0.2 | - |
| Wind resistance | 0.2 | - |
| Water resistance | 0.45 | - |
| Bite defense | 2 | - |
| Scratch defense | 4 | - |
| Can get holes | No | - |
| Hidden | Yes | Yes |

## What changed from the B41 mod

- Requires the Build 42 Anthro Survivors instead of the B41 one.
- Item type, body location and tags updated to the names Build 42 Anthro Survivors uses.
- The fur icon is gone. The items are hidden, same as the base mod.
- Species registration moved from client only to both client and server.

## How to use

1. Subscribe to [Anthro Survivors](https://steamcommunity.com/sharedfiles/filedetails/?id=2893930681), [Anthro Survivors - Mauzymice](https://steamcommunity.com/sharedfiles/filedetails/?id=2955328232) and this patch.
1. Enable Anthro Survivors (the Build 42 version) and this patch. You don't enable the original Mauzymice. Build 42 can't even see it as a mod, it's only there as a Steam requirement.
1. Single player - start a new character and pick MauzyMice from the Species dropdown on the character creation screen.
1. Multiplayer - Anthro Survivors turns species selection off in Build 42 multiplayer character creation. Spawn first, then pick MauzyMice in the species window that pops up.

Can't see the Species dropdown? Improved Hair Menu replaces the character creation layout and hides it. Turn Improved Hair Menu off while you make the character.

## Pairs with the Anthro Clothing Fix

Want clothes to actually hide the fur instead of it poking through your jeans? Grab [Father Maow's Anthro Clothing Fix](https://steamcommunity.com/sharedfiles/filedetails/?id=3837727926) and turn on its **"Father Maow's Anthro Clothing Fix - MauzyMice"** add-on (it's in the same Workshop item). That add-on has masks for both the male and the female MauzyMice body. Optional, but your mouse will thank you.

## Multiplayer

Put the patch in the server's mod list. Players get it through the Workshop. Species gets picked after spawning (see above), and the server knows about MauzyMice, so nobody gets swapped to fox.

## Good to know

- Build 42 only, 42.20 or newer.
- The female body had a rough first test (blocky head, inside-out shading). Both got fixed before release, and the combined release got the in-game verdict "It works!".
- This patch copies the original's model and textures because Build 42 can't load them from the original mod. The original itself is left alone.

## Credits

MauzyMice OC, model and textures by MAUZYMICE, from the original Anthro Survivors - Mauzymice mod. The female body is built from that model. Build 42 patch by ojinyx. All the cute is MAUZYMICE's, I just carried it across the version gap.
