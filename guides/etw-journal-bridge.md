# Father Maow's ETW Journal Bridge

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3847414106) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 1.2.1, for Build 42

---

Three hundred and sixty hours. Cat Eyes from creeping through dark houses, Outdoorsman from sleeping in the rain, Gym Rat from an ungodly number of push-ups. Then one bad fence, one bite, and you wake up somewhere new with a journal that smells faintly of blood. You read it. Your skills come back. Your traits... don't.

Skill Recovery Journal carries skills, recipes and kills. Evolving Traits World keeps everything you earned about traits in its own data, SRJ carries none of it, and ETW has no journal support, so it all evaporates when you die. I looked for a patch and found fuck all, so I made one.

This mod writes your ETW traits and progress into the journal and gives them back to whoever reads it next. Enable ETW (and its requirements), SRJ and this, then transcribe and read like you always do.

## What gets saved

Every transcription also stores -

- **Your ETW traits**, out of the 111 traits ETW can gain or lose. Injured, Burn Ward Patient and Broken Leg are left out on purpose - those describe the new body's own starting wounds. Traits your profession gave you are left out too (1.2.0), so a lumberjack's Axe Man doesn't follow every character you ever make after that.
- **All pending traits** from the Delayed Traits System, with their remaining odds.
- **32 counters and 10 system values** behind ETW's trait systems - repairs, trees chopped, Pain Tolerance, pages read, carry weight, Olympian, Outdoorsman, the fears, sleep, smoking, Bloodlust and a pile more.
- **Exercise regularity** per exercise type, which ETW's Gym Rat / Gym Hater system reads every hour.
- **Kills per weapon type** from Kill Count (1.2.0), when you run it. ETW's weapon traits count those (Axe Thrower, Blade Enthusiast, the Prowess traits, Gun Enthusiast and a dozen more), and Kill Count starts every new character at zero.

## How restoring works

It all comes back the moment a new character starts reading, before the first chunk of skill XP, so a trait like Fast Learner counts for every bit of it.

- **Traits** - you end up with the writer's set. Missing ones are added, extra ones removed (losses first, then gains), including traits picked at character creation.
- **Pending traits** join your Delayed Traits list. Same entry on both sides? The better odds win.
- **Counters** that only ever climb (trees chopped, pages read, pain) keep whichever is larger, yours or the journal's. The ones that swing both ways (sleep, fears, weather, smoking, Gym) are set to the journal's.
- **Exercise regularity** is raised to the writer's (never lowered) and the 16-hour Gym workout grace starts over, so restored Gym progress doesn't drain away. Only while ETW's Gym Traits System is on.
- **Weapon kills** are raised to the writer's, never lowered. Kills you made before reading stay.
- Gained traits bring their recipes and XP boosts, as ETW hands them out. A removed trait gives its creation XP boost back. ETW's own notice pops for each one.
- Hoarder, Pack Mouse and Pack Mule count toward your carry weight right away, not at the next in-game hour.

### The rules

- Profession traits are never removed, and neither is an Axe Man, Burglar or Desensitized you earned yourself.
- Two traits that exclude each other only both come back if the old character had both. ETW hands out Adrenaline Junkie and Brave right next to Claustrophobic, so if you had the lot, you get the lot.
- ETW's trait-lock sandbox options apply. (so, if positive traits can't be lost, a positive creation pick stays, and if negative ones can't be gained, the old character's Smoker stays in the grave. On my server both are set that way.)
- A journal applies once per character, never to the one who wrote it, and never when it's older than the newest ETW data you already have.
- A new character can't overwrite the old character's ETW data before reading it. Transcribe first and the old data stays, with the halo text "ETW traits not saved - read this journal first". **Read first, then transcribe.**
- Moment-to-moment stuff stays yours (sleep schedule, wounds, cooldowns, withdrawal). You don't inherit a dead guy's nicotine shakes.

## The tooltip

Hover a journal for an "Evolving Traits World" box - whether reading it changes anything for you (1.2.1), how many traits and pending traits it holds, its weapon kills, then the names, pending ones marked + or -. Stacks with SRJ's and my Beyond Ten bridge's boxes.

## For admins (1.2.0)

A read went wrong (an old bug, the wrong journal)? Right-click the journal in your own inventory, "Apply this journal's ETW data to (admin)", and pick a player near you or yourself, and say yes when it asks. It applies again just like a first read. Wrong journal, wrong guy? "Undo the last ETW apply on (admin)" puts them back to right before it (up to 5 applies, one at a time), and whatever they earned in between goes too. Undo the wrong one before applying the right one. Admins only, and the server log names who did what to whom.

## Updates

- **1.2.1** - reading late never costs you progress, earned profession traits stay, and the admin option asks first and can be undone.
- **1.2.0** - weapon kills, profession traits left out, the admin option.
- **1.1.0** - transcribing before reading wiped the old character's data (a 10-hour character wiped a 361-hour one. Fuck).

## Options

None of its own. Besides the trait locks, it respects -

- ETW's Gym Traits System off - regularity and the Gym grace aren't touched.
- ETW's "disable all dynamic traits" on - traits and pending traits aren't restored, counters still are.
- ETW's Delayed Traits System off - pending traits aren't merged.
- SRJ's "ModData to track" - do **not** add Evolving Traits World there. That copies ETW's whole table, old body and all.

## Multiplayer

Server and every client. The server stores and applies everything, clients only show the tooltip. After a restore it all syncs to your client, Kill Count included. After an update everyone needs the same version or you get kicked at join.

It's been running on my server since 28 November 2026, and the fixes come straight out of live play there.

## Compatibility

- Build 42 only, game 42.20.1 or newer.
- Requires [Evolving Traits World](https://steamcommunity.com/sharedfiles/filedetails/?id=2914075159) and [Skill Recovery Journal](https://steamcommunity.com/sharedfiles/filedetails/?id=2503622437) (its 42.20.1 files). Loads after both. No files replaced.
- Kill Count is optional. Without it, weapon kills just aren't saved.
- Works with [Father Maow's Beyond Ten Journal Bridge](https://steamcommunity.com/sharedfiles/filedetails/?id=3843929808).

## Good to know

- Journals transcribed before you added this have no ETW data. Transcribe again while alive.
- A journal written before 1.2.0 still carries whatever profession traits it already had. Write a fresh one.
- 71 automated tests on the game's own Lua engine, on top of running on my server.
- Console lines start with [FatherMaowsETWJournal]. Anything with "error" or "WARNING" in it, send it to me on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

## Credits

Evolving Traits World by its author, who did the hard part. Skill Recovery Journal by Chuckleberry Finn. Kill Count by its author. Bridge by ojinyx.

---

## Change notes

### 1.2.1 - Are you sure about that?

- **The admin apply asks first.** "Apply this journal's ETW data to (admin)" used to go off on one click, with your own name at the top of the list. Now it names the journal and the player and waits for a yes, and you're at the bottom.
- **And it can be undone.** "Undo the last ETW apply on (admin)" puts a player back to what they had right before it - traits, pending traits, trait progress, weapon kills, the lot. Whatever they earned in between goes too, so do it soon. It goes back up to 5 applies, one at a time, so the wrong journal you buried under the right one comes out as well.
- **It tells you the order.** Undo a wrong apply before you do the right one, or its bigger numbers stay. Let the player read their own older journals before you apply a newer one. And if they transcribed between the apply and the undo, have them transcribe again.
- **Reading late doesn't cost you progress.** Chop 300 trees, then read an old journal that says 120? You keep your 300. Counters that only ever climb keep the larger number. The ones that swing both ways (sleep, fears, weather, smoking, Gym) still come from the journal.
- **Earned means earned.** An Axe Man, Burglar or Desensitized you got from ETW yourself stays when you read a journal that doesn't have it. Only mattered where positive traits can be lost.
- **Know before you read.** The box now tells you whether this journal changes anything for *you* - not read yet, already read, written by you, or older than what you have. Same check the reading itself uses.
- **The ETW box stays put.** Random Gear Modifiers puts its own tooltip back every two seconds or so, and that threw this one out right after you joined. Now the box sits where RGM leaves it alone.
- **It speaks up when something's missing.** If an update to Skill Recovery Journal, ETW or the game takes away something this mod needs (a renamed trait counts), the server's log and yours get one WARNING line at start that names it. Without it, journals would just quietly lose your traits.

Server and every player need the update, then restart the server. If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.2.0 - Kills, careers and an admin button

- **Weapon kills ride the journal.** With Kill Count on, your kills per weapon type are saved and the next character gets them back (raised, never lowered). That's what ETW's weapon traits count - Axe Thrower, Blade Enthusiast, the Prowess traits, Gun Enthusiast and a dozen more - so they stop starting over from zero every life.
- **Profession traits stay with the profession.** A lumberjack's Axe Man, a burglar's Burglar, a veteran's Desensitized - those aren't saved into the journal anymore, so they stop piling up on every character you make after. Earn one through ETW without the profession and it's still saved. Journals written before this keep what they already have, so write a fresh one.
- **Admins can apply a journal again.** Right-click the journal in your own inventory, "Apply this journal's ETW data to (admin)", pick the player. Works exactly like a first read, counters and all, so it's for fixing a read that went wrong.
- Restored traits show up in ETW's recent trait history, Hoarder, Pack Mouse and Pack Mule count toward carry weight right away instead of at the next in-game hour, and restored exercise regularity reaches your screen.

Server and every player need the update, then restart the server. If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).
