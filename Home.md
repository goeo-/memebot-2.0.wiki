# Welcome to the memebot-2.0 wiki!

memebot is a Tillerino-like osu! beatmap recommendation bot that's designed to 
give you farmier and more recent maps. It's AGPL licensed, and available on the 
Git repository tied to this wiki.

# Usage

memebot runs on the [goeo_](https://osu.ppy.sh/users/6832107) user on osu! as of 
the writing of this wiki page. You can use it by private messaging it commands 
in-game.

## Commands

- [`!recommend` (`!r`)](#recommend-or-r)
- [`/np`](#np-and-pp-osu-now-playing-command)
- [`!pp`](#np-and-pp-osu-now-playing-command)
- [`!reset`](#reset)
- [`!help`](#help)

### `!recommend` (or `!r`)

Recommends a farmy beatmap to play based on your top plays. A number of
arguments can be supplied to filter the recommendations returned. All arguments
are case insensitive.

**Note:** You must have at least 6 plays in your top plays for this command to
work. Non-osu! players should not use this bot.

#### Mod criteria

- `MODS` - A list of mods to require on the recommendation. Supports `EZ`,
  `HD`, `HR`, `DT`, `HT`, `NC`, `FL` and `TD`. **Example**: `HDHR`
- `NOT:MODS` - A list of mods to **not** recommend. `EZ`, `HD`, `HR`, `DT`, 
  `HT`, `NC`, `FL` and `TD`. **Example**: `NOT:HD`
- `NOMOD` - Require that the recommendation has no mods.

#### Beatmap criteria

You can use the `<=`, `>=`, `<`, `>` and `=` operators with all these criteria:

- `creation_date`, `created`, `date` - The date the beatmap was **ranked**, as
  an ISO-8601 date (year-month-day). The month and day are optional. 
  **Example**: `2020-12-06`, `2020-12` or just `2020`.
- `length`, `len` - The length, in seconds, of the beatmap (including breaks).
- `combo` - The maximum combo of the beatmap.
- `bpm` - The beats per minute (BPM) of the beatmap.
- `stars`, `star`, `sr` - The star rating of the beatmap.
- `ar` - The approach rate (AR) of the beatmap.
- `od` - The overall difficulty (OD) of the beatmap.
- `cs` - The circle size (CS) of the beatmap.
- `hp` - The hit point drain (HP) of the beatmap.

All of these criteria are scaled with the specified mods. This means that 
`!r DT len<60` will search for maps that are less than 60 seconds with DT, or
90 seconds nomod.

#### Examples

- `!r` - Plain old farmy recommendation
- `!r NOMOD star<=6` - A nomod map that's at most 6 stars
- `!r DT NOT:HR length<=60 bpm>=200 bpm<=260` - A DT map (and not HRDT) that's 
  shorter than or equal to 60 seconds (TV size), and between 200 and 260 bpm
- `!r HD NOT:HR date>=2013-01 date<=2013-12` - An HD map (not HDHR) from 2013
- `!r DT NOT:HDHR len<=60 ar<=9.7 ar>=9.5 od<=9.5 date>=2019` - Real pleb pp 
  shower mode


### `/np` and `!pp` (osu! now playing command)

![](https://i.imgur.com/cnjfKQB.png)

Gets pp information for a given beatmap. When sending `/np` to
[goeo_](https://osu.ppy.sh/users/6832107) in-game, the bot will respond with
the amount of pp rewarded for 95%, 98%, 99% and 100% accuracy full combos on 
the map. 

To get pp information for more specific scores, you can use the `!pp` command
after running `/np`. There's three types of arguments you can pass to this:

- `+MODS` - The mods used for the play (`+` is optional)
- `XX.XX%` - The accuracy of the play (`%` is optional)
- `XXXXx` - The combo of the play

The pp calculation is performed by 
[oppai](https://github.com/Francesco149/oppai-ng).

#### Examples

- `!pp +HR` - Get the pp for 95%, 98%, 99% and 100% accuracy FCs with HR
- `!pp HDHR 99.8% 440x` - Get the pp for a 99.8% accuracy play, with HDHR, 440x
  combo
- `!pp 100%` - Get the pp for an SS

### `!reset`

Resets your recommendation history, giving you a fresh set of maps. By default,
`!r` will not recommend you any map + mod combination that it recommended you
in the last 6 months. By using `!reset`, you can clear this and receive them 
again.

### `!help`

Links to this page.
