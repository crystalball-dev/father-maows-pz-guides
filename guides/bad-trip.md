# Father Maow's Bad Trip - the full guide

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3624765239) - [All guides](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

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

N&amp;C writes all three into the same counter, so Bad Trip notes which one you took at the moment you eat or take it (LSD, either mushroom item, MDMA). Anything it doesn't recognise, or a trip already running when you load a save, gets the LSD look.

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

**Narcan** - clearing an opioid overdose snaps the tunnel open in about a second of real time, with one cold flash (never a flicker) and a hard heartbeat at the edges. Narcan only clears opioids.

**Fatal overdose** (sandbox, off by default) - N&amp;C never kills you on an overdose. With this on, staying over the line for the set number of game minutes (default 30, anywhere from 5 to 240) kills the character. The tunnel closes over the whole allowed time, narrowing to a pinhole on your character, and the screen goes fully black for the last fifth. (so, at the default 30, that's the last 6 minutes in the dark.)

- Narcan resets the clock for opioids, but only when no other drug is over its line. Speedballing your way past the safety net doesn't work.
- The clock keeps running while you sleep.
- It survives a reload mid-overdose.
- An overdose you stop feeding clears by itself in roughly 20 to 30 game minutes, so at the default 30 only a sustained binge kills you.
- 30 game minutes is about 75 real seconds at normal speed. Not a lot of time to find the Narcan.

## Psychedelics make you drunk

Sandbox, off by default. While LSD, mushrooms or MDMA are active, the game's normal drunkenness is held at a floor that follows the high - 90 deep in it, then 70, 40 and 20 as it runs down. You get the drunk walk and the bad driving, and N&amp;C's own benzo and opioid effects react to it too. It's checked every game minute, not while you're asleep.

## Sandbox options

Page - Father Maow's Bad Trip. All three are gameplay and run on the server.

| Option | Default | Choices | What it changes |
| --- | --- | --- | --- |
| Psychedelics also make the character drunk | Off | On / Off | Holds drunkenness at 90 / 70 / 40 / 20 following the high on LSD, mushrooms or MDMA |
| Overdoses can be fatal | Off | On / Off | Staying over the overdose line for the minutes below kills the character. Narcan resets the clock for opioids |
| Game minutes over the overdose line before death | 30 | 5 to 240 | How long you get. The screen goes fully black in the last fifth |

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
- On each player's end - every visual, the Mod Options, and the note of which psychedelic you took. Everyone picks their own intensity, coverage and switches.
- On the server (or in single player) - the fatal overdose clock and the drunk floor. Players' games never write stats in multiplayer, the server does.
- The visuals read your own copy of N&amp;C's counters, which N&amp;C syncs itself. Once a game hour the server logs its own view of the counters for anyone with something in their system, so drift can be compared in the logs.
- With fatal overdose on, the server logs when it's armed, the overdose clock (first minute, then every 5 minutes), resets and deaths. Admins, that's your paper trail.
- Sandbox options are the server's call.
- Split screen - only player 1 gets the effects.

## Compatibility

- Requires [N&amp;C's Narcotics](https://steamcommunity.com/sharedfiles/filedetails/?id=3404956403). Loads after it. Doesn't override or replace any of its files.
- Loads after Moodle Framework if you have it, but doesn't need it.
- It reads N&amp;C's counters and addiction traits by name. If N&amp;C renames them, the affected effects stop showing and the log says so.
- It hooks the end of the normal take-pill and eat-food actions to note which psychedelic you took. The original action always runs, so other mods hooking the same thing are fine.
- The world blur borrows the foraging effect and gives way to foraging and to any other mod using it.
- The base game only changes if you turn on one of the two sandbox options (death on overdose, drunkenness).
- Other mods can switch individual Bad Trip layers off - narcotics, trip, weed, stimulants, bloodshot, opioids, benzos, hangover, overdose, steroids and withdrawal.
- About three game hours into a session, the console log says whether N&amp;C's counters and addiction traits were found, and which effects can't show if not. If something's missing, send me that bit.

## Memory and size

About 40 MB to download. Trip art loads the first time it's needed and stays in video memory until you quit - up to 192 MiB for LSD, 192 for mushrooms, 128 for MDMA, 16 for weed. Everything in one session is about 528 MiB. On an older graphics card, maybe pace yourself instead of taking every drug in Kentucky in one sitting.

## Coming from 1.x

The old version was 319 MB of sprite sheets the game couldn't animate, and it only covered psychedelics. 2.x is about 40 MB, actually moves, and covers every drug. A trip already running when you load a save shows the LSD look, and saves from before 2.0.13 have their stored drug names converted on their own.

---

That's everything. Stay safe out there... or don't, it's your character.
