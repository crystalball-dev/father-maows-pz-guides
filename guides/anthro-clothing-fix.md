# Father Maow's Anthro Clothing Fix - the full rundown

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3837727926) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 1.3.0, for Build 42

---

Everything that didn't fit on the Workshop page - every helper rule, every modded-clothing detail and every gap I know about. Grab a drink, this one's long as fuck.

## Why the fur clipped

Build 42 decides what a piece of clothing hides using "mask" images, basically a stencil of which bits of the body go away under it. Anthro Survivors' fur bodies have their own texture layout, but they were using the human body's masks. So the game hid the wrong patches of fur - leg and arm fur poked through trousers and jackets, and some fur under clothes just vanished at random.

The second problem is sneakier. T-shirts, socks, most shoes, dresses and a bunch of other clothes have no 3D model at all. The game paints them straight onto the human body hidden inside your fur, and wherever that human body is bigger than the fur (pecs, shoulders, feet), the painted shirt shows through in patches. Yes, there is a human in there. No, we don't talk about it.

## What it does

- Gives every Anthro Survivors fur body masks that match its own layout. Jeans, jackets, hoodies, jumpers, anything with its own 3D model, now hides the fur it covers. (Dog and Jackal use the Wolf body and Leggy uses the Fox body, so they're covered too.)
- Tails stay outside trousers, skirts and coats. Nobody wants a tail stuffed down their pants.
- For painted clothes, it puts hidden helper items on your character that hide the fur under the body parts that garment fully covers, so the painted garment shows clean.
- Includes a MauzyMice add-on that covers both the male and the female MauzyMice body.
- The helpers also know clothing from Tomb's Wardrobe - Alternative (and its Vanilla variant), Spongie's Clothing and Spongie's Open Jackets (since 1.1.0), and Authentic Z, Tarkov Drip Collection, Medieval Makeshiftery and Anthro Accessories (since 1.2.0), and the two Zamazon vests (new in 1.2.1).
- Two Sandbox options, both on by default (new in 1.2.0, see below). Leave them alone and go nuts.

## The hidden helpers

The body is split into 13 zones - chest, waist, belt, crotch, left and right arm, left and right hand, left and right leg, left and right foot, and a dress zone (the skirt panel and shoulder band). Each zone has one helper. A helper only goes on while you wear something that paints that zone almost completely, at least 97% of it. Anything less, and the fur stays.

What that looks like in practice -

- **T-shirt** - hides the chest and belly. The sleeves only cover about 44% of the arm, so arms are left alone, but T-shirts and polos do hide the fur on the upper half of the upper arm, so short sleeves look solid instead of patchy.
- **Socks and shoes** - hide both feet.
- **Tank top** - hides waist and hips. It only covers 64% of the chest, so the chest stays fur.
- **Sleeved tops** (anything that hides an arm) - also hide the chest and shoulder band.
- **Shorts** - fur on the upper thigh counts as part of the crotch, so shorts hide it (and trousers still do).
- **Knee skirts and knee dresses** - hips, crotch and the thigh band. Long skirts, long dresses and long johns hide every leg zone.
- **Ghillie top, mini skirt, cuirasses, boxing gloves** (new in 1.2.2) - the game's own clothes with a 3D model that hide nothing themselves, so the fur poked through. They're measured like everything else now. The ghillie top hides the whole torso and both arms, the mini skirt the hips, every cuirass the chest (bone, coat of plates and magazine the belly too), and the boxing gloves your paws.
- **Long shorts, hockey pants, ponchos, robes, the wedding dress** (new in 1.2.0) - these have their own 3D model but only hide the hips, so the fur thighs used to poke out through their legs. Now the thigh band under them is hidden too, whenever the garment actually covers it (modded ones like Authentic Z ponchos and trench coats count). A thin strip just above the knee can still peek out under long shorts.
- **Sweaters, hoodies and jackets with no trousers** - no more see-through gaps at the hips under the hem when you move.
- **Cuffed trousers with shoes** - the gap between cuff and shoe shows fur, not a white human ankle. Cursed ankle, gone.

Helpers also work in the character creation preview. Humans get none, so picking the human species changes nothing.

Since 1.2.0 helpers only go on species this patch actually has masks for - Anthro Survivors' own species, and MauzyMice when its add-on is on. Any other species (More Species, for one) gets none, because a helper on a fur body without matching masks hides the wrong bits of fur, and random patches of you vanishing under a T-shirt is worse than a little patching. Helpers those characters picked up before 1.2.0 come off by themselves.

Since 1.2.0 helpers also come off the moment you die, before your body turns into a corpse. Before that, looting the shirt off an anthro corpse left a see-through hole where the shirt was. Corpses from before the update keep theirs, sorry.

You will never see a helper. They weigh nothing, give no insulation, wind, water, bite or scratch protection, don't change your speed, can't get holes, aren't listed in your inventory and can't be moved or dropped. They save with your character like any other worn item. Since 1.2.1 Random Gear Modifiers leaves them alone too, so a hidden item can't roll you a secret speed bonus (or a penalty).

## Clothing from other mods

- Masks work for any modded garment that declares which body parts it hides.
- **Tomb's Wardrobe - Alternative** and its Vanilla variant - painted items (bodysuits, catsuits, jeans, shorts, dresses, underwear, tights) and the modelled stuff that declares no masks (leather jackets, leather pants, tac pants, trench coats, pleated skirts) now hide the fur they cover.
- **Spongie's Clothing** and **Spongie's Open Jackets** - painted items only. Spongie's modelled items are unchanged.
- Modded garments are measured separately for male and female wearers, because the two can differ. (Tomb's female leather jacket sleeves stop about 3 cm short of the wrist, for example, so the female version leaves the arm fur alone.)
- **Authentic Z**, **Tarkov Drip Collection**, **Medieval Makeshiftery** and **Anthro Accessories** (new in 1.2.0) - painted items (T-shirts, shoes, gloves, leggings and the rest) and modelled stuff that declares no masks (armour, vests, breastplates, ghillie tops), measured the same way. A handful of modded files the tools can't read (some Authentic Z bags, a radio vest, the Anthro Accessories bulletproof vests) are just left alone.
- **Tarkov Drip Collection's December gear** (new in 1.2.2) - the clothes Tarkov added on December 13th and 19th are measured too. The Forest, Bracken and Snow jackets are ghillie jackets underneath and get the full set, and the reworked female Kirasa now hides the chest for women as well.
- **Zamazon's vests**, blue and orange (new in 1.2.1) - they cover exactly what the game's own waistcoats cover, so they get the same treatment. The belly shows clean, and the chest fur can still patch through if you wear one with nothing under it.
- Sleeved tops from mods it doesn't know are spotted by where they take blood (both upper arms) and get the chest and shoulder helpers. You can turn that guess off (see Sandbox options).
- Entries for clothing mods you don't run do nothing. No files from any of these mods are shipped or changed.

If a modded garment still looks fucked, tell me which one on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

## Sandbox options

New in 1.2.0, on the page "Father Maow's Anthro Clothing Fix". On a server, the server's settings count.

| Option | Default | What it does |
|---|---|---|
| Hidden Helpers for Painted Clothes | On | Off - no helpers at all, and everyone loses the ones they wear within a second of playing. The masks for modelled clothes keep working. |
| Guess Unknown Modded Tops | On | On - modded tops this patch has no measurements for, which take blood on both upper arms, also hide the fur chest and shoulders. Off - no guessing, so open or partial tops can't leave see-through gaps, but closed ones patch through. |

## Fur color

New in 1.3.0. Right-click anywhere while you're an anthro and pick **Fur Color...**.

- **Red, green and blue sliders** (0-255), a **hex box** for #RRGGBB (or #RGB), and a swatch.
- **Live preview** - your character wears the colour while the window is open. That's on your screen only until you hit **Apply**.
- **Apply** makes it yours for everyone. **Reset** goes back to your natural fur. **Close** without Apply puts back what you had.
- It sticks through relogs, species changes and washes (Anthro Survivors swaps in a fresh fur item for both, and the colour goes straight back on).
- How it looks - it's a tint over your fur's own texture, the same way the game colours a dyed shirt. Stripes, spots and markings stay; the whole fur, eyes and nose included, gets multiplied by the colour. So it can only darken. White is your natural fur, pale colours on light furs look the most natural, strong ones look painted, and a dark fur barely changes.
- Anyone wearing a fur can use it for their own fur. Humans don't get the entry.

## The MauzyMice add-on

This Workshop item has a second mod in it - **Father Maow's Anthro Clothing Fix - MauzyMice**. It gives masks to both the male and the female MauzyMice body. It needs Anthro Survivors, [Father Maow's MauzyMice B42 Patch](https://steamcommunity.com/sharedfiles/filedetails/?id=3835892769) and the main patch. The female body comes from version 1.1 of the MauzyMice patch, and since MauzyMice patch 1.2, female MauzyMice made before that get the female body on their next login.

## How to use

1. Subscribe to [Anthro Survivors](https://steamcommunity.com/sharedfiles/filedetails/?id=2893930681) and this item.
1. Enable Anthro Survivors (the Build 42 version) and Father Maow's Anthro Clothing Fix. Anthro Survivors stays above the patch.
1. Playing MauzyMice? Also enable Father Maow's MauzyMice B42 Patch and "Father Maow's Anthro Clothing Fix - MauzyMice", on top of the main patch.
1. Play. That's it.

After the patch updates, quit the game completely and restart before judging the look. The game caches clothing masks.

## What still shows

Masks can do a lot. They cannot do everything.

- The top of the paw rises above shoes. Shoes and socks are painted on the shorter human foot, and hiding more fur would open a see-through gap. Engine limit.
- A sliver of fur where the tail meets the seat of your trousers (and, from the side, under shirts that paint the hips).
- Partial tops - short sleeves and tank tops can still patch a little, a thin line can show at a short sleeve's hem, and a bandeau (48% of the chest) gets no helper.
- Mid-calf skirts and dresses patch between the knee and the hem. Underwear worn alone patches on about 1 cm of the hips.
- A hi-vis or bullet vest worn with the default "Pants", suit or sheepskin trousers and nothing on the upper arms loses the shoulder fur. Known gap.
- Modded partial and open stuff (open jackets, open bodysuits, bandeaus, corsets, micro skirts) only hides what it fully covers. Tomb's bodysuit still patches at the waist, a female in Tomb's leather jacket shows fur inside the sleeves at the wrists, and Tomb's open leather jacket shows your fur chest through the opening, on purpose.
- Clothes keep the human body's proportions - a painted sleeve is a human arm wide, a skirt sits on human thighs. On Anthro Survivors species of the same gender that's within 1-5 mm.
- Hats, helmets and face masks aren't touched. Ears go through hats, and masks can't fix that. For muzzles through face masks, grab [[B42] Anthro Masks](https://steamcommunity.com/sharedfiles/filedetails/?id=2966972794).

## Multiplayer

- Server and every player need it, because each player's game draws every other character with its own copy.
- Add the patch to Mods= and WorkshopItems= next to Anthro Survivors, plus the MauzyMice add-on and the MauzyMice patch if your server runs MauzyMice.
- The server puts the helpers on and takes them off (checked for each player about every 15 ticks) and sends them to everyone, so you all look the same to each other.
- Server and players must run the same version. 1.3.0 changed the scripts, so update the server and players together. The MauzyMice add-on has a tiny script of its own since 1.2.0, so keep it in Mods= next to the main patch like before.
- Anthro Survivors turns off species choice in character creation in Build 42 multiplayer. You pick your species in the window that opens after you spawn.

## Saves

Safe to add to an existing save. Gonna pull it? Turn **Hidden Helpers for Painted Clothes** off first, let everyone log in once (their helpers come off within a second), then remove the mod. Anyone who never logs back in keeps their helpers as unknown items in the save, so back it up first anyway.

## Compatibility

- Build 42 only, 42.20 or newer. Runs on 42.22 on my server.
- Requires [Anthro Survivors](https://steamcommunity.com/sharedfiles/filedetails/?id=2893930681). Only anthro characters are changed. Humans are untouched.
- Tomb's Player Body and similar - masks come from the vanilla bodies, but modded garments are also measured on Tomb's body when it's installed. Expect 1-2 cm more poke-through there.
- Anthro Survivors - More Species is not covered here, because its author doesn't allow reposting edited files without permission. Other species add-ons aren't covered yet either. Since 1.2.0 those species get no helpers, so their fur stays exactly as it is without the patch.
- Works on Linux and Steam Deck, and with the "simple clothing textures" option on.

Mod IDs - FatherMaowsAnthroClothesFix, FatherMaowsAnthroClothesFix\_MauzyMice

## Credits

Anthro Survivors by Wolf and Jackal. MauzyMice by MAUZYMICE. Clothing patch by ojinyx. No models or textures from either mod are included. The clothing files are edited copies of Anthro Survivors files under its BSD licence, and that notice ships with the mod.

---

## Change notes

### 1.3.0 - Paint job

Your fur can be any colour you like now. Well, nearly any.

- Right-click anywhere and pick **Fur Color...** Red, green and blue sliders, a hex box if you know your #RRGGBB, and a swatch. Your character shows the colour while you play with it, nobody else sees it until you hit Apply.
- Apply makes it yours for everyone on the server. Reset takes you back to your natural fur. Close without Apply puts back what you had.
- It sticks. Relogs, species changes, washing your fur - the colour comes back on its own.
- It's a tint laid over your fur's own pattern, so stripes and spots stay. That also means it can only darken, never lighten - pale colours on a light fur look best, and a black wolf won't go pink no matter how hard you try.
- Tarkov Drip Collection dropped another pile of gear on December 23rd, and the helpers know it now too - most of the new armour and rigs hide your belly fur under them. Nothing that already had helpers changed.

Multiplayer - the scripts changed, so update the server and players together.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.2.2 - Ghillie suits and Tarkov's new gear

Two holes in the coverage, plugged.

- A handful of the game's own clothes have a 3D model but hide nothing under them, so your fur poked straight through - the ghillie top, the mini skirt, the seven cuirasses (bone, coat of plates, magazine, metal, scrap metal, tire, wood) and the boxing gloves. They get helpers now, measured the same way as everything else. The ghillie top hides the whole torso and both arms, same as Authentic Z's snow ghillie already did. The mini skirt hides the hips. The cuirasses hide the chest, and the bone, plate and magazine ones the belly too. The boxing gloves hide your paws.
- Tarkov Drip Collection got new clothes on December 13th and 19th. They're measured now. The Forest, Bracken and Snow jackets are ghillie jackets underneath and get the full set, a few new vests and plate carriers hide the chest, and Tarkov's reworked female Kirasa now hides the chest for women too.

Nothing else that already had helpers changed.

Multiplayer - the helper data changed, so update the server and players together.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.2.1 - Vests and a roll call

Small one. Two fixes and a note to myself in the log.

- The two Zamazon vests, blue and orange, get a helper now, so the belly of the vest shows clean instead of half vest, half fur. They cover exactly what the game's own waistcoats cover, so they look the same on you. That also means your chest fur still patches through if you wear one with nothing under it. Throw a T-shirt under it and the whole thing is clean.
- If you run Random Gear Modifiers with its clothing modifiers turned on, the hidden helpers could roll one. You'd pull on a T-shirt and get a message about some hidden item being Swift, and it really did come with the bonus. Helpers are left out of that now, and any that already got a modifier are swapped for a clean one.
- The mod writes one line to the log at start now with its version, and a warning if Anthro Survivors or MauzyMice changed a fur this patch ships a copy of.

Multiplayer - the helper scripts changed, so update the server and players together.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).
