# Father Maow's Beyond Ten Journal Bridge

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3843929808) - [All mods](../README.md) - [Discord](https://discord.gg/Wvm37bZ3mD) (my @ is ojinyx)

**On the Workshop right now:** 1.2.1, for Build 42

---

The candle is down to a stub and the kitchen smells of wax and cold coffee. You've got Strength 13, a journal in your lap, and the sneaking feeling that every last one of those 1.2 million XP is gone the second something bites you. So you write it all down. Next life, you sit down to read it back, get halfway, the server restarts... and the rest of it is just "I already know that".

This bridge makes Skill Recovery Journal and Beyond Ten's mastery levels 11-15 play nice, on a server most of all.

## Read this first

**Beyond Ten 1.5.2 (22 November 2026) fixed the original bug itself**, where every journal stopped at level 10. Its journal code now reads Skill Recovery Journal's ledger directly. Silver fixed it at the source, credit where it's due.

On a dedicated server there's still a hole, though. Beyond Ten 1.5.3 remembers the exact journal object it last used for the whole server run, and a reconnect or the journal's chunk loading again makes a new one. From then on it refuses that journal until the next restart. That one is fixed here, along with everything below.

## What it does

- **Reloaded journals keep working** (dedicated server). Stopped partway through 768,000 Strength XP, logged out, came back? The rest still reads. Beyond Ten's once-per-life cap on what one character can read stays exactly as it is.
- **Copies say what they are.** A copy of a journal with a new item id (an admin recovery tool makes those) shares the original's pages, but Beyond Ten keeps the mastery tied to the original item. So the copy gives levels 1-10 only. Your character tells you so right away instead of a bare "I already know that" at the end.
- **Admins can move the mastery to a copy** (new in 1.2.0). When the copy is all that's left, an admin right-clicks it in their own inventory and picks "Move Beyond Ten mastery to this journal (admin)". It asks first (1.2.1), then the mastery moves over, all of it, and the old item (if it still exists somewhere) becomes the copy. The move sticks even if the server crashes before its next save. Up to 1.2 million XP for Strength alone, back from the dead.
- **A crash can't ruin a journal** (1.2.1, dedicated server). If the server dies between a journal's first transcription and the next world save, Beyond Ten loses that journal's mastery and refuses it from then on. Here the next transcription just starts it fresh.
- **Mastery box in the tooltip.** Hover a journal and under SRJ's own tooltip you get a gold "Beyond Ten mastery (levels 11-15)" box, one line per skill.
- **Skill names in the halo text** while mastery is written or read, and a mastery-only write no longer ends with "nothing to add", which was flat out wrong.
- **SRJ's skill bar fix.** SRJ's green and red strip under each skill compared journal XP with raw XP, so a boosted skill showed a red chunk you could transcribe forever and never fill. Nothing was ever missing from the journal, the bar just lied. Now it measures the right thing.

## The tooltip

As of 1.2.0 it's about *you*, the character hovering the journal.

- Fresh journal - "Strength - level 12 +45% (500,000 xp)", where the level is where *your* mastery ends up after reading it, on top of what you already have.
- Read some of it this life - "level 12 +45% (300,000 of 500,000 xp left)".
- Read all of it, or wrote it yourself - "already read (500,000 xp)". (SRJ never lets you read your own XP back, so the author always sees this.)
- Got mastery your journal doesn't hold yet? "Strength - 12,000 xp not written yet", one line per skill, so you know when it's time to transcribe again (1.2.1).
- A copy whose mastery belongs to another journal - "A copy - levels 1-10 only", with the original's id, plus a hint for admins.
- XP is shown with your XP multipliers, same as SRJ's own tooltip, and one-time-use journals count what's used up.
- Stacks properly with my ETW Journal Bridge's box, whichever order you install them in, and stays there with Random Gear Modifiers running (1.2.1).

## How it works

Transcribing and reading go the way Beyond Ten describes them - native levels 1-10 first, then mastery, with partial progress, cancel and resume, one-time-use journals and XP multipliers all doing their thing. Mastery only gets read once your native level hits 10.

- If SRJ refuses the action (it's someone else's journal), no mastery record gets made either.
- The admin move only works from the "admin" role, only on a journal in that admin's own inventory, and the server log names who moved what from which item to which.
- Nothing in Beyond Ten or SRJ is replaced or copied. It hands Beyond Ten's journal code the journal data in the shape it expects, only while that code runs, and it doesn't double itself up when Beyond Ten re-checks its hooks every 600 ticks.

## Setup

1. Enable Beyond Ten, Skill Recovery Journal and this mod.
1. Want Strength and Fitness mastery carried? Set SRJ's "Recover passive skills" sandbox option to -1 or a percentage. The default, 0, skips Strength and Fitness entirely, mastery included.
1. Transcribe on a living character with mastery, read on the next one. Native levels come first, then 11 and up.

No options of its own.

## Multiplayer

Has to be on the server and every client. The server keeps the mastery values in Beyond Ten's own server-side store, with only a signed header in SRJ's ledger. Clients get a display copy for the tooltip inside SRJ's own sync, and the server sends each character its own reading progress for the tooltip. After an update, the server and every player need the same version, or you get kicked at join.

It's been running on my server since 21 November 2026, and every fix since came out of live play there.

## Compatibility

- Build 42 only, game 42.20.1 or newer.
- Requires [Beyond Ten - Level 15 Skills](https://steamcommunity.com/sharedfiles/filedetails/?id=3765241705) by Silver (Brek) and [Skill Recovery Journal](https://steamcommunity.com/sharedfiles/filedetails/?id=2503622437) by Chuckleberry Finn (its 42.20.1 files). Loads after both.
- Works with [Father Maow's ETW Journal Bridge](https://steamcommunity.com/sharedfiles/filedetails/?id=3847414106). The tooltip boxes stack.

## Good to know

- A journal written while the level-10 bug was live has no mastery in it. Transcribe it again with a living character.
- If a character died with mastery that never got written down, it's gone. Nothing can bring that back, sorry.
- A copy made before 1.2.0 can show the original's mastery, or none at all, until the server looks at it once (start reading it and stop). After that it says it's a copy and admins get the move option.
- Got Random Gear Modifiers? Put it after Skill Recovery Journal in the mod list, or it takes SRJ's own tooltip box away two seconds after you join.
- 72 automated tests on the game's own Lua engine, on top of running on my server.
- Console lines start with [FatherMaowsBeyondTenJournal]. Anything with "error" or "WARNING" in it, send it my way on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

## Credits

Beyond Ten - Level 15 Skills by Silver (Brek), who also fixed the original bug upstream. Skill Recovery Journal by Chuckleberry Finn. Nothing from either is copied. The bridge is by ojinyx.

---

## Change notes

### 1.2.1 - Ask twice, move once

- **Moving mastery to a journal asks first.** It tells the admin how much XP is about to move, which journal it comes from, and that the other one drops to levels 1-10.
- **A move sticks.** It used to count only from the server's next world save, so a crash right after could quietly take it back. Now it's written down on the spot, and made again the moment the journal is used. Changed your mind and picked the original again? That counts too.
- **A crash can't ruin a journal any more.** If the server died between a journal's first transcription and the next world save, Beyond Ten refused that journal forever. Levels 1-10 only, while your character happily said there was nothing to add. Now the next transcription puts all your mastery back in. (so, transcribe again while you're alive, the crash still ate what was in there.)
- **The tooltip knows what you've read right after login.** It asked the server too early and the question got lost, so a half-read journal looked untouched until you opened it. Now it asks once you're in the world, and keeps asking until it gets an answer.
- **See what isn't written down yet.** Got mastery your journal doesn't hold? The box says so, per skill ("Strength - 12,000 xp not written yet"). Transcribe and the line's gone. Works on a journal with no mastery in it too, as long as it's yours.
- **The mastery box stays put.** Random Gear Modifiers puts its own tooltip back every two seconds or so, and that threw this one out right after you joined. Now the box sits where RGM leaves it alone.
- **It speaks up when something's missing.** If an update to Skill Recovery Journal or Beyond Ten takes away something this mod needs, the server's log and yours get one WARNING line at start that names it. Without it, journals would just quietly stop at level 10.

Server and every player need the update, then restart the server. If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).

### 1.2.0 - Copies, and a tooltip that knows who's holding it

- **Admins can move mastery to a copy.** When a recovered copy of a journal is all that's left, an admin right-clicks it in their own inventory and picks "Move Beyond Ten mastery to this journal (admin)". The whole lot moves over and the copy reads like the original did. The old item, if it's still around somewhere, becomes the copy. Only the "admin" role gets the option.
- **Copies say they're copies.** A copy's tooltip now says it gives levels 1-10 only and names the journal its mastery belongs to, instead of showing mastery it can't hand out. A copy made before this update fixes itself the first time the server looks at it (start reading it and stop).
- **The tooltip is about you now.** The level shown is where *your* mastery ends up after reading, on top of what you already have. Read part of it this life? It shows what's left. Read all of it, or wrote it yourself? "already read".

Server and every player need the update, then restart the server. If anything breaks, hit me up on Discord (my @ is ojinyx, or join the server at [discord.gg/Wvm37bZ3mD](https://discord.gg/Wvm37bZ3mD)).
