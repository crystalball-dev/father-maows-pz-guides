# Father Maow's Bad Trip - the full guide

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3624765239) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 2.1.2, for Build 42

---

Everything the Workshop page couldn't fit. Every effect, every timing, every number, and the fine print on dying. If you just want to get fucked up and look at pretty colours, the main page is enough. If you want to know exactly HOW fucked up, read on.

**Photosensitivity, again** - moving patterns, pulsing colour and the odd bright flash. Flicker stays at 3 Hz or less. Reduced motion turns off jitter, flashes and warping and leaves only slow fades. If flashing is a problem for you, skip this mod.

## How it works under the hood (no code, promise)

- Bad Trip reads N&amp;C's own per-player drug counters, not the moodles, and builds the visuals from them. Moodle Framework is not needed.
- N&amp;C's own static overlays are switched off on your end at game start (after remembering what the server actually set) and redrawn as flat tints at their original strength. No N&amp;C file is overridden or replaced, so N&amp;C updates don't break this.
- Effects draw after the world and before the UI. HUD, inventory and menus stay on top and readable.
- Coverage cap - all the full-screen washes get scaled down together if they would cover more than your cap (default 45%). Vignettes and eyelids count at half weight. The overdose tunnel ignores the cap, because it's supposed to be scary.
- The build-up, peak and fade follow game time, so they stay in step with N&amp;C's counters at any speed, fast-forward and sleep included. The motion (tremor, shimmer, heartbeat, blinks) follows real time, so fast-forward doesn't turn it into a strobe light.
- On death every layer fades out over 1.5 seconds so the death screen is clean. A respawned character starts clean.
- If N&amp;C's server setting turns screen effects off, Bad Trip's effects are off too.

## The trips - LSD, mushrooms, MDMA

N&amp;C writes all three into the same counter, so Bad Trip notes which one you took at the moment you eat or take it (LSD, either mushroom item, MDMA). On a server the server notes it and tells your game, and it's kept with your character, so it sticks through a reload or a reconnect. Anything it doesn't recognise gets the LSD look.

### The timeline

N&amp;C's counter starts at 65 on the dose and drops by 1 every 10 game minutes. From that -

1. **Onset**, about the first 1.5 game hours. You'll notice something within about 20 minutes.
1. **Peak**, at full strength by about the second hour, then easing off.
1. **Comedown**, over about four game hours.
1. **Afterglow**, faint, for the last 20 game minutes.
1. Then N&amp;C's hangover. Good morning.

Phases crossfade into each other instead of cutting. Inside a phase, the look changes every 18 to 35 seconds with a 4-second crossfade - another loop, or the same one mirrored, flipped, zoomed, hue-shifted, faster, slower or reversed. A long peak never shows the same picture twice. Bursts (one-off moments) fade in and out over 1.5 seconds and never repeat the same burst twice in a row when there's a choice.

### LSD

Neon geometry creeps in on the onset. The peak cycles four loops (neon fractal hexagons, a neon hexagon tunnel, an interference lattice, a sliced box mandala) plus two bursts, one of them a rainbow checker tunnel. Breathing outlines on the comedown. The strongest colour cycling of anything here.

### Mushrooms

Slower and more organic than LSD. Four peak loops - earthy marbled flow, a mossy ripple field, flowing wood grain and a soft petal mandala, in violet, teal, magenta and amber. Two bursts. The meltiest of the three - the walls sag the most.

### MDMA

Not many patterns, mostly light - warm glow, light streaks, a glowing ring tunnel, swirling light streams, bloom and a soft pulse. The eye wiggle is a 1 to 2 pixel shake at about 10 times a second, strongest at the peak. Drains to grey as it wears off, which is, honestly, accurate.

## Everything else

### Weed and edibles

A slow, soft, colourful pastel haze at low opacity and faint red eyes. Scales with N&amp;C's weed counter. (Weed that builds up gradually, like through True Smoking, fades the haze in with it.)

### Stimulants - meth, speed, cocaine, crack

Glare, a shaky strained screen (the shake picks a new direction 8 to 14 times a second) and bloodshot eyes that pulse with your heartbeat.

- **Meth** - long, cold, harsh light. The strain grows as it runs down.
- **Cocaine** - short and sharp. Glitter that jumps three times a second, and a soft flash on the dose that fades over about 1.5 seconds.
- Binging toward N&amp;C's overdose warning line makes all of it worse.

### Opioids

The screen dims to warm amber. The world itself blurs, with only the area right around you in focus (the clear circle closes to about 3 tiles). Your eyes drift shut and open again on a slow 10-second cycle. At a strong high you nod off for about 2.5 to 6 seconds every 20 to 50 seconds. Hope you weren't driving.

### Benzos

A grey soft blur (clear circle of about 7 tiles), heavy eyelids, a slow sway, and micro-sleeps of about 0.6 to 1.4 seconds every 25 to 60 seconds. Full strength at N&amp;C's heaviest band, just a trace below it.

### Steroids

A red flush around the edges with every heartbeat, and a faint throbbing flush in the eyes.

### The real blur

The opioid and benzo blur uses the game's own foraging search-mode effect. It only touches the world, not the UI. It steps aside while you forage, and stays off if another mod already has that effect switched on.

### Withdrawal

Only for characters with N&amp;C's addiction trait, and not while you're high on that same drug.

- **Opioids** - light hurts and your eyes water. Held off while methadone is active.
- **Benzos** - the room slowly tilts.
- **Stimulants and MDMA** - everything looks drained and heavy.
- **Steroids** - a dull, tired crash.
- **Weed** - nothing. N&amp;C doesn't have weed withdrawal.

Strength follows N&amp;C's withdrawal tiers. Opioids, cocaine, meth and steroids start after 1 day without. Benzos and MDMA after 3 days. It fades as the trait is about to go away.

### Hangover

A throbbing headache (a dark edge pulsing about once a second), glare and slow heavy blinks.

## Overdose, Narcan, and dying

N&amp;C's overdose lines are its own amount counters, out of 1440 -

| Drug | Overdose line |
| --- | --- |
| Cocaine, opioids, steroids | 1410 |
| Benzos, meth, MDMA | 1420 |

**Overdose** - past the line, tunnel vision closes in over about 12 game minutes, with flooded bloodshot eyes and a racing pulse.

**Narcan** - clearing an opioid overdose snaps the tunnel open in about a second of real time, with one cold flash (never a flicker) and a hard heartbeat at the edges. With Reduced motion on there's no flash and no jolt - the tunnel just fades out at its own pace. Narcan only clears opioids.

**Fatal overdose** (sandbox, off by default) - N&amp;C never kills you on an overdose. With this on, staying over the line for the set number of game minutes (default 30, anywhere from 5 to 240) kills the character. The tunnel closes over the whole allowed time, narrowing to a pinhole on your character, and the screen goes black over the last quarter, fully black about a game minute before the end. (so, at the default 30, it starts going dark around minute 22.)

- The server decides which drugs can kill, one switch each - benzos, cocaine (and crack), meth (and speed and Ritalin), MDMA, opioids, steroids. All six by default. A drug that can't kill still gets N&amp;C's tunnel, just never the blackout.
- One dose before a deadly line your character says "One more of these and I'm done...". It counts by the dose you just took - pill, sniff, line, pipe or needle. Heroin hits twice as hard as oxy, so that warning comes after the fourth one, not the ninth.
- Past the line your character says it out loud, with a red "Overdosing" halo, at the first minute over the line, halfway, and when it starts going dark (minutes 1, 15 and 21 at the default 30). That comes from the server, so you get it even with every screen effect off. The server can switch the warnings off.
- Narcan stops the clock when opioids were the only deadly drug over the line. If something else is still over its line, the clock keeps going, so speedballing your way past the safety net doesn't work. Unless the server turns on **Narcan restarts the overdose clock** - then Narcan always gives you the full time again.
- The clock is the server's. Your game gets the count every game minute, and the tunnel and blackout follow it, so the screen is black before you die, not after. Reconnect halfway through and it carries on from the server's count, not from zero.
- It survives a reload or a reconnect mid-overdose.
- A full overdose keeps the clock running for 30 to 40 game minutes after your last dose, the same for all six drugs. So at the default 30, one proper overdose kills you, unless it's opioids and you've got Narcan on you (N&amp;C's Narcan only works on whoever uses it, so a friend can't jab you). Barely slip over the line and stop right there, and it can still clear in time.
- Want stopping to save people? Set the minutes above 40 (45 is a nice number). Then only the ones who keep dosing die.
- It counts game minutes, so sleeping through it doesn't buy you anything. Sleep just gets you there faster.
- The death screen tells you what got you ("You overdosed on heroin."), and so does the server log. If two drugs were over the line, it names the one the clock was running for.
- At the wheel counts too. You die, the seat is free, and your friends get to explain the car to the next guy.
- Characters in god mode don't overdose to death, and their clock doesn't run.
- 30 game minutes is about 75 real seconds on a server with 1-hour days, just under 2 minutes with 1.5-hour days. Not a lot of time to find the Narcan.
- Buckling a seat belt, moving your hotbar around or relogging doesn't reset it. Other mods can't either.

## Psychedelics make you drunk

Sandbox, off by default. While LSD, mushrooms or MDMA are active, the game's normal drunkenness is held at a floor that follows the high - 90 deep in it, then 70, 40 and 20 as it runs down. It starts when N&amp;C's own effects do, about half an hour after a first dose, not the second it goes down. You get the drunk walk and the bad driving, and N&amp;C's own benzo and opioid effects react to it too. It's checked every game minute, not while you're asleep.

## Sandbox options

Page - Father Maow's Bad Trip. All gameplay, all run on the server.

| Option | Default | Choices | What it changes |
| --- | --- | --- | --- |
| Psychedelics also make the character drunk | Off | On / Off | Holds drunkenness at 90 / 70 / 40 / 20 following the high on LSD, mushrooms or MDMA, from when N&amp;C's effects start |
| Overdoses can be fatal | Off | On / Off | Staying over the overdose line of a deadly drug for the minutes below kills the character |
| Game minutes over the overdose line before death | 30 | 5 to 240 | How long you get. The screen goes black over the last quarter |
| Warn the player during a fatal overdose | On | On / Off | The spoken line and red halo one dose before a deadly line, at the first minute, halfway and when it goes dark |
| Benzo overdoses can kill (Xanax, Valium) | On | On / Off | Whether benzos count toward the clock |
| Cocaine overdoses can kill (cocaine, crack) | On | On / Off | Same for cocaine |
| Meth overdoses can kill (meth, speed, Ritalin) | On | On / Off | Same for meth |
| MDMA overdoses can kill | On | On / Off | Same for MDMA. LSD and mushrooms have no overdose in N&amp;C |
| Opioid overdoses can kill (fentanyl, heroin, oxycodone) | On | On / Off | Same for opioids |
| Steroid overdoses can kill | On | On / Off | Same for steroids. N&amp;C shows no overdose moodle for them, the warnings still come |
| Narcan restarts the overdose clock | Off | On / Off | On, Narcan clearing an opioid overdose always starts the clock over, even with another drug still over its line |

## Mod options

Options &gt; Mod Options &gt; Father Maow's Bad Trip. Every player sets their own, the server can't touch them.

| Option | Default | Choices | What it changes |
| --- | --- | --- | --- |
| Enable screen effects | On | On / Off | Master switch for every Bad Trip effect, the redrawn N&amp;C overlays included |
| Overall intensity, percent | 100 | 0 to 150, steps of 5 | Scales every effect. 100 is how it was designed |
| Maximum screen coverage, percent | 45 | 10 to 80, steps of 5 | Hard cap on how much of the view all the full-screen overlays can cover at once |
| Reduced motion | Off | On / Off | Turns off jitter, flashes and warping, plus blinks, sway, tilt and glitter. Slow fades only |
| Hallucinogen trip (LSD, mushrooms, MDMA) | On | On / Off | Each has its own look, changing from onset to peak to comedown |
| Stimulant tremor (meth, speed, cocaine, crack) | On | On / Off | Shake, glare and strain |
| Bloodshot eyes | On | On / Off | The bloodshot eye layer |
| Weed haze | On | On / Off | Slow, soft, colourful haze plus faint red eyes |
| Opioid nod | On | On / Off | Warm amber dimming, heavy lids and nod-offs, and the Narcan snap |
| Benzo heaviness | On | On / Off | The benzo look |
| Steroid flush | On | On / Off | Red flush with the heartbeat |
| Withdrawal | On | On / Off | Light sensitivity, tilting rooms or a drained, heavy view while an addicted character goes without |
| Real blur for opioids and benzos | On | On / Off | Blurs, greys and dims the world itself. Steps aside while foraging |
| Trip ripple / melt distortion | On | On / Off | Trips flow and sag like a melting wall. Off leaves them flat |
| Narcotics' original overlays (hangover, overdose, brightness, darkness) | On | On / Off | N&amp;C's own overlays, redrawn as flat tints at the original strength |
| Force an effect | Off | Off, or one of 25 effects | Shows that effect at full strength without taking anything. For tuning, leave it Off |
| Show state readout | Off | On / Off | Live counters and phase in the top-left corner (also written to the console every two seconds) |
| Run texture size probe | Off | On / Off | Loads test images and prints their size to the console. Debug, ignore it |

The 25 effects you can force -

- LSD, Mushrooms and MDMA - onset, peak and comedown for each (9)
- Stimulant - meth, Stimulant - cocaine dose
- Bloodshot, Weed, Opioid peak, Benzo, Steroids
- Withdrawal - opioid, benzo, stimulant and steroid
- Hangover, Overdose, Overdose - late, Overdose - fatal, Narcan revive

Great for screenshots, terrible for your character's reputation.

Hangover and the overdose tunnel don't have a switch of their own. Only the master switch turns them off, and Reduced motion calms their motion.

## Multiplayer

- Server and players all need the mod.
- On each player's end - every visual, the Mod Options, and the spoken overdose warnings. Everyone picks their own intensity, coverage and switches.
- On the server (or in single player) - the fatal overdose clock, when to warn, the drunk floor, and the note of which psychedelic you took. Players' games never write stats in multiplayer, the server does.
- The server tells your game which psychedelic you took (when you take it, and again when you join or respawn) and the overdose count (every game minute over the line, and when it stops).
- The visuals read your own copy of N&amp;C's counters, which N&amp;C syncs itself. Once a game hour the server logs its own view of the counters for anyone with something in their system, so drift can be compared in the logs. The fatal tunnel doesn't care about drift - it follows the server's clock.
- With fatal overdose on, the server logs when it's armed, the overdose clock (first minute, then every 5 minutes), resets and deaths. Admins, that's your paper trail.
- Sandbox options are the server's call.
- Split screen - only player 1 gets the effects.

## Compatibility

- Requires [N&amp;C's Narcotics](https://steamcommunity.com/sharedfiles/filedetails/?id=3404956403). Loads after it. Doesn't override or replace any of its files.
- Loads after Moodle Framework if you have it, but doesn't need it.
- It reads N&amp;C's counters and addiction traits by name. If N&amp;C renames them, the affected effects stop showing and the log says so.
- If an admin changes sandbox options while the server is running, N&amp;C's own overlays stay silenced, and turning N&amp;C's screen effects off or on applies to Bad Trip within a game minute.
- It hooks the end of the normal take-pill and eat-food actions to note which psychedelic you took. The original action always runs, so other mods hooking the same thing are fine.
- The world blur borrows the foraging effect and gives way to foraging and to any other mod using it.
- The base game only changes if you turn on death on overdose or drunkenness in the sandbox options.
- Other mods can switch individual Bad Trip layers off - narcotics, trip, weed, stimulants, bloodshot, opioids, benzos, hangover, overdose, steroids and withdrawal.
- About three game hours into a session, the console log says whether N&amp;C's counters and addiction traits were found, and which effects can't show if not. If something's missing, send me that bit.

## Memory and size

About 40 MB to download. Trip art loads the first time it's needed and stays in video memory until you quit - up to 192 MiB for LSD, 192 for mushrooms, 128 for MDMA, 16 for weed. Everything in one session is about 528 MiB. The game gives mods no safe way to hand that memory back before you quit, so on an older graphics card, maybe pace yourself instead of taking every drug in Kentucky in one sitting.

## Coming from 1.x

The old version was 319 MB of sprite sheets the game couldn't animate, and it only covered psychedelics. 2.x is about 40 MB, actually moves, and covers every drug. Saves from before 2.0.13 have their stored drug names converted on their own. On a server, a trip that was already running when you updated to 2.1.0 shows the LSD look until your next one (2.0.x never noted it there).

---

That's everything. Stay safe out there... or don't, it's your character.

---

## Change notes

### 2.1.2 - Easy on the eyes, like the page says

The Workshop page promises flicker at 3 Hz or less, and that Reduced motion leaves slow fades only. Turns out the heartbeat didn't read that part. Play for an hour, start overdosing, and for most of a minute the red pulse on your veins and the screen was flickering 8 to 16 times a second instead of beating. That's not a trip effect, that's a strobe, and it's fixed.

- The heartbeat beats now, at most 3 times a second, however long you've been playing and however much is in your system. It used to race whenever your pulse sped up or slowed down.
- The heart rate tops out at 3 beats a second. Meth, steroids, an overdose and Narcan all at once used to push it past 4.
- The shimmer on MDMA, meth and cocaine picks a new level 3 times a second instead of 6.
- Reduced motion now covers Narcan too. No flash, no jolt - the tunnel just fades out on its own.
- The trip loops don't jump around anymore when you switch drugs mid-trip, and the breathing doesn't either.
- About one in four trip loops is meant to play backwards. Those never showed up at all - the screen just went quiet for half a minute. Now they play.

Nothing to change on the server. If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 2.1.1 - No more dying halfway

Fatal overdoses had a few holes in them, and one of them was shaped like a car. I sat a test character behind the wheel with way too much heroin in him, and the server called him dead while his own game just, kept going. That's fixed, and so is the fact that most of the drugs were bluffing.

- Overdosing in a vehicle on a server actually kills you now. Before, you turned into a ghost - dead to the server and everyone else, perfectly fine on your own screen until you relogged.
- All six drugs are equally deadly now. Cocaine, benzos, meth and MDMA used to wear off just before the clock ran out, so you got every warning, most of the blackout, and then you were fine. Now a full overdose keeps the clock going 30 to 40 game minutes after the last dose, whatever you took. Opioids and steroids already worked like that, so nothing changes for those.
- New - one dose before a deadly line your character tells you. "One more of these and I'm done..." It works for pills, sniffs, lines, pipes and needles, and it's part of the warnings option.
- New - the death screen says what killed you. "You overdosed on heroin." Tasteful, right? The server log says it too.
- Stopping won't save you at the default 30 minutes. If you want it to, set Game minutes over the overdose line before death above 40, and only the ones who keep dosing die.
- Buckling your seat belt no longer saves you from a heroin overdose. Seat belts, favorites and the hotbar could all reset the clock on a server, so you could walk away from one by accident. The server keeps its own count now, and relogging doesn't shake it either.
- Servers with 5-hour days or longer - overdoses kill there too now. Drugs wear off faster on long days, so nobody ever made it to 30 minutes.
- Sleeping through an overdose counts properly. The clock could run at a third of the speed while everybody slept.
- God mode characters don't overdose to death anymore.
- Turning Bad Trip's master switch off mid-heroin no longer leaves the world blurry until you quit.
- If an admin edits sandbox options while the server is running, N&amp;C's own overlays don't come back on top of mine.
- An old overdose count can't sneak back in when an admin switches fatal overdoses on later.

Server owners - no new options, nothing to change. The server log says which version is running when it starts, and it speaks up if an update breaks the bit that tells LSD, mushrooms and MDMA apart. The server and the players need to update together.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 2.1.0 - The server finally tells you you're dying

On a server, the clock that kills you and the clock that draws your tunnel were two different clocks. Reconnect halfway through an overdose and the server could drop you with barely a flicker of warning. Not anymore, and a couple of other things that only broke in multiplayer got sorted while I was in there.

- Fatal overdose on servers - the server now sends your game its overdose count every game minute, and the tunnel and the blackout follow that one. It's black before you die, not after. Reconnecting mid-overdose picks up from the server's count instead of starting from zero.
- New - your character says it out loud, with a red halo, at the first minute over the line, halfway, and when it starts going dark. Works even with every screen effect off. Sandbox option, on by default.
- New - one sandbox switch per drug for which overdoses can kill (benzos, cocaine, meth, MDMA, opioids, steroids). All on by default, same as before.
- New - Narcan restarts the overdose clock (sandbox, off by default). On, Narcan gives a mixed overdose the full time again. Off is how it's always worked.
- On a server, mushrooms and MDMA showed the LSD look every damn time. The server now remembers what you took and tells your game, and it sticks through a reconnect.
- Psychedelics also make the character drunk now kicks in when N&amp;C's own effects do, about half an hour after the dose, instead of the second it went down.
- The Force an effect list in the Debug section can be translated now.

Server owners - the new options show up on the Bad Trip sandbox page with their defaults. Nothing to change unless you want to.

If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).
