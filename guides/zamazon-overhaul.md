# Father Maow's Zamazon Overhaul

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3850466632) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 1.2.7, for Build 42

---

*Formerly Father Maow's Zamazon Drone Drops. Same mod, same subscription - it just outgrew the name.*

You hit BUY on the scanner and step out onto the porch. The street is quiet, the air smells of wet asphalt and something long dead, and for a moment it's almost peaceful. Then you hear it - a rotor roar coming in low over the rooftops, and a landing alarm beeping like a truck backing into a loading dock. Every zombie for blocks turns its head. Your hammer lands thirty tiles away in the middle of a parking lot.

Was it worth it? Probably.

This is an overhaul for ZAMAZON TRADING [B42]. It turns Zamazon into what it should be at the end of the world - a desperate measure, not a replacement for looting. Drone orders come down loud, only to buyers who are outside, every bit of comfort costs extra, and you get three things per restock.

## What it does

- Four ways to ship, from free and loud to silent and at your feet.
- 3 purchases per player every 3 in-game days, and only 1 of them can be a gun, a car or anything else expensive.
- Buy prices per shop category, up to 100x.
- Jewelry is worth 10% of Zamazon's price. Who's buying gold rings in the apocalypse?
- Keeps Zamazon's extras honest - Gambling, the slot machine, contracts and deals.
- Die and your next character keeps 75% of your shop balance.

## Shipping

| Tier | Where it lands | Noise | Fee |
| --- | --- | --- | --- |
| Standard | 15-40 tiles out, marked | Loud | Free |
| Precision | At your feet | Loud | +50% (at least $250) |
| Silent | 15-40 tiles out, marked | Quiet | +150% (at least $1,000) |
| Silent precision | At your feet | Quiet | +300% (at least $2,500) |

You pick in Zamazon's "Are you sure?" window, four buttons with the fee on each, greyed out if you can't cover it. The fee goes on top of what you paid, and is refunded with a delivery that failed. Vehicles still come by Zamazon's airdrop. Everything flies to you and is priced where you stand, danger surcharge included - no saved-address shortcut.

**Be outside** - your order gets packed and waits until you step out. A building, a basement or a car doesn't count, balconies and roofs do. Duck back inside while a precision drone is on its way and it hovers at your door for 40 seconds, then gives up and flies home. The order waits for you and the fee isn't charged twice.

**Loud** - on the way in zombies hear it from 60 tiles every 2 seconds. Over the drop spot it hovers 6 seconds with the alarm going, and they hear it from 150 tiles every second. For scale, a Build 42 pistol shot is 100 and a shotgun is 200. The silent tiers make no noise zombies can hear - no roar, no alarm, just Zamazon's own little hum. Zamazon's member silent delivery doesn't quiet this drone, the Silent tiers do.

**Finding it** - a standard drop shows on your map and minimap as INCOMING, then ZAMAZON when it lands, with an orange circle on the ground, an arrow at the edge of your screen and a "landed 27 tiles northeast" message. It clears when you walk up to it, and it never lands in somebody else's safehouse. With the shop open, a YOUR ORDERS panel beside it shows each order - waiting for you outside, flying (with an ETA) or landed.

## Three things per restock

Every player can buy 3 things every 3 in-game days - 3 boxes of ammo, or a gun and 2 boxes of ammo. Only 1 of the 3 can be high value - a weapon, a car, or anything Zamazon prices at $500 or more. Ammo, magazines and crafting materials never count as high value. A Gambling box is one purchase too, and so is an Item Gambling win (no room left, no bet). The item page shows what's left and when it restocks. It's counted by username, so a fresh character doesn't get a fresh allowance. Nice try.

## Prices

Every shop category gets its own buy price, 1x to 100x, cars and trailers apart from parts. Selling pays what it always did. A category's Gambling box costs its multiple and still holds what Zamazon meant it to, and the Low, Mid, High and VIP cases average the categories they draw from. Jewelry is worth 10% both ways and skips Zamazon's midnight bonus (weapons keep theirs).

## Zamazon's extras, and fixes

- Slot machine Item spins cost 10% of the multiplied price, and a win counts as one of your 3 purchases.
- Contracts pay 1.5x the sale price.
- The weekly deal, car of the week and flash deal only open for 3 in-game days every 90.
- The money box shows BANK and BILLS apart. Zamazon added them up, so deposits looked like they ate your cash.
- Single player with Anthro Survivors - Zamazon's messages no longer throw an error.

## Sandbox options

| Option | Default |
| --- | --- |
| Standard drop distance (tiles) | 15-40 |
| Allow precision / allow silent / must be outside | On / On / On |
| Precision / silent / silent precision fee | 50% / 150% / 300%, at least $250 / $1,000 / $2,500 |
| Precision door wait (seconds) / backup landing search (tiles) | 40 / 20 |
| Noise radius (tiles) / landing time (seconds) | 150 (0 = unheard) / 6 |
| Marker lasts (in-game hours) / clears within (tiles) | 24 (0 = until reached) / 2.5 |
| "Step outside" reminder (seconds) | 120 (0 = once) |
| Buy price, one per category (12) | 1x (1x-100x) |
| Jewelry value (%) / midnight bonus | 10 / Off |
| Restock every (in-game days) / purchases / high-value ones | 3 / 3 / 1 (0 = no limit) |
| High value from ($) | 500 |
| Shared stock per item / per car model | Off |
| Contract pay (% of the sale) | 150 (0 = Zamazon's) |
| Deals open for / once every (in-game days) | 3 / 90 (0 = always) |
| Balance kept after death, non-members (%) | 75 (0 = lost) |

## Mod options

Default delivery (any of the four), the roar and alarm, the minimap marker, the arrow and the restock message. Muting the roar and alarm only mutes them for you. The zombies are still listening.

## Multiplayer

Works on hosted and dedicated servers, everybody needs it in their mod list. The server picks the drop spot, charges the fees and keeps everyone's count, so nobody gets around it. Other players see the drone fly to where it's really going and hear every second of it. Your map markers are only yours. Log out with an order pending and it waits for you.

## Compatibility

Requires [ZAMAZON TRADING [B42]](https://steamcommunity.com/sharedfiles/filedetails/?id=3816080102), kept current with its updates. Safe to add to a running save.

## Good to know

- A standard drop is a box sitting in the open, and everyone nearby heard it land. On a server, get there first.
- Die with orders pending and they fall on your corpse, same as in Zamazon.
- Zamazon members get Zamazon's own balance insurance instead of the 75%, set by the server owner per level. Cash in your pockets stays on the body.

If it breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

## Credits

ZAMAZON TRADING [B42] and its delivery drone by PorrisV99. Overhaul by ojinyx. The roar and the alarm were made for this mod, so blame me for those.

---

## Change notes

### 1.2.7 - Honest buttons

Two fixes to the delivery buttons in the "Are you sure?" window.

- The fee on each button is now the fee you actually pay. With a coupon it used to show the fee on the full price. You only ever got charged the smaller one, so nobody lost money - the button was just lying to you.
- A delivery option only lights up when you can really pay for the whole thing - the item, Zamazon's own delivery fee, the danger surcharge when there's a horde around, the coupon, and the option's fee. Before, it could light up, you'd hit Yes, the danger surcharge would eat the money and the drone came standard anyway, loud as hell, with the zombies right there. Or it stayed greyed out when your coupon meant you could afford it fine.
- The delivery buttons always show up now. With a coupon and a danger surcharge (or a delivery fee, or the silent delivery line) Zamazon's window got so tall on smaller screens that there was no room for them, and Yes just quietly used your default. Now they move beside the window when they don't fit under it, and they grow with bigger font sizes instead of cutting the text off.

Nothing new to set. Everybody updates, then restart the server.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.2.6 - Good fences

Zamazon got its Update 3 (furniture! vending machines!), so I went back over everything against it. It all still fits, and I tidied up a few small things on the way.

- New - when Zamazon restocks and the purchases you used are back, a line over your head says so. If it happened while you were away, you hear about it when you join. No more opening the scanner every ten minutes like it's the fridge and something new might be in there. There's a Mod option to turn it off.
- Precision drops respect the neighbours now. Order one at somebody else's fence, or standing in their yard, and the box lands on the nearest open ground on your side of it. If that's a bit of a walk you get a marker on your map and a message telling you where.
- Same goes for orders of several boxes, on every delivery option. They used to spread out a bit on landing, and now and then one of them hopped a fence. Now the drone picks a spot where they all stay on the right side of it, and looks again before it lets go in case somebody claimed the place in the meantime.
- Precision means at your feet, and the server checks that now too. Anything more than 6 tiles off gets put back next to you.
- If nothing you paid for shows up (say the mod that item came from got removed), the delivery fee comes back with the price. Nobody should pay extra for a drone with fuck all under it. It doesn't use up one of your purchases either. If part of the order makes it, you get back the price of what didn't.
- The vaccine goes first. It used to wait politely behind whatever was already packed and waiting for you to step outside, which is a hell of a time to be polite. Now it only waits for a drone that's already out, or one hanging back from a horde.
- If your Zamazon membership renewed at the exact moment you bought something with precision or silent delivery, the free monthly case got charged the delivery fee too. Free means free again.
- An order where nothing landed doesn't leave a marker behind any more. No more hiking across town to admire a parking lot.
- On a server, dying with an order still waiting used to eat the order. Now the boxes land by your body, same as in single player, so at least there's something to go back for. If they can't land there, your next character gets the money back. Platinum members still get their orders sent on to the next character.
- Server owners - the log used to say "death not seen" after perfectly ordinary deaths, and it was right. The game doesn't tell a server about deaths the way it tells single player, so nobody had told Zamazon a damn thing. Now somebody does.

Nothing new to set on the server. Everybody updates, then restart the server.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.2.5 - Closing the loopholes

New name first - this is Father Maow's Zamazon Overhaul now (was Zamazon Drone Drops). Same mod, same subscription, your saves and settings carry on. Then I went through it with a flashlight and found a few holes people could walk right through.

- Item Gambling wins count as one of your 3 purchases per restock, and a gun counts as your high-value one. No room left, no bet, and your item stays in your pocket.
- A saved base or address can't be your drop-off any more. Everything flies to you anyway, so it's priced where you stand too, danger surcharge and all. Picking your base used to dodge the surcharge while the drone still came to your face. Not anymore.
- Zamazon's sale-day flyer stops pretending to be a package. No "step outside", no INCOMING marker, no "landed 27 tiles northeast" for a whole lot of nothing.
- Drops never land in somebody else's safehouse.
- If the drop spot isn't loaded when the drone gets there, the box lands on the nearest open ground by you, not on your head inside or on top of a car.
- When Zamazon refunds a delivery that failed, the delivery fee comes back with it.
- The Silent tiers also keep Zamazon's own drop noise quiet, for servers that turn it on.
- Zamazon members - your membership's silent delivery doesn't quiet this drone, and the checkout says so now. The Silent tiers do.
- New YOUR ORDERS panel beside the shop window. Every order and what it's doing - packed and waiting for you outside, flying with a rough ETA, or landed and how far away.
- Death balance - if the server missed a death and your next character has a different name, the 75% follows you now. It used to get stuck on the dead guy. An admin restoring your character from a backup doesn't count as a death any more either.
- Three new Sandbox options - "Step outside" reminder (120 seconds, 0 = once), backup landing search (20 tiles) and how close you have to get for a marker to clear (2.5 tiles). Defaults are what it did before.
- The old furniture-placing patch is gone. Zamazon fixed that on their end.

Server owners - nothing to set, the defaults match. Everybody updates, then restart the server.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).
