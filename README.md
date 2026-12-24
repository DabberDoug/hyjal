# Hyjal Summit assignments

Pick your character, pick the boss, and know exactly what to do.

**Open the page: https://dabberdoug.github.io/hyjal/**

This is a raid assignment page for World of Warcraft Forever. For now it is only for raids and pugs run by the guild Notice.

## If you're in the raid

1. Open the link on your phone or computer. There is nothing to install and no sign-in.
2. Tap **Pick yourself** and choose your character. The page remembers you next time.
3. Tap the boss you're about to pull.
4. Read **What matters most** and **your job**, then check **Where to stand**.

**My night** lists your jobs on all 13 bosses. **Roster** shows the groups.

If your name isn't in the list, tell the raid leader. You can still read every boss page without it.

## What each boss page has

- What matters most, and your own job
- A map of where to stand
- How the fight goes, step by step, with a timeline
- Good Comms: what to say when something happens to you
- Every job in the raid, and every ability, most urgent first
- Loot, with who soft reserved each item and what is hard reserved
- Top DPS, once the boss is dead and the log is live

## If you're editing it

The site is one file, `index.html`, with no build step. GitHub Pages publishes whatever is on `main`.

| File | What it is |
| --- | --- |
| `index.html` | The whole site, including the bosses, jobs and roster |
| `logs.json` | Parses from Warcraft Logs, updated automatically on raid nights |
| `softres.json` | Soft and hard reserves, copied from this week's softres.it link |
| `maps/` | Map backgrounds and icons |
| `hero/` | The painted scene at the top, and its depth map for the moving mist and leaves |
| `bosses/` | Boss banners |

The page only runs a script that matches the `sha256` code at the top of `index.html`. If you change the script, update that code too, or no bosses will show.

See the [roadmap](ROADMAP.md) for what's next and the [changelog](CHANGELOG.md) for what's changed.

## Credits

Strategy is from [WoWF Guides](https://wowfguides.com/hyjal-summit/) and [Method](https://www.method.gg/wow-forever/raids/hyjal-summit/bandalar). Loot lists and map backgrounds are from Method. Boss pictures are from [Talents Forever](https://talentsforever.com/raids/hyjal-summit), over Blizzard's Hyjal screenshots. Spec icons are Blizzard's, from Wowhead and Warcraft Logs. Parses are from [Warcraft Logs](https://forever.warcraftlogs.com/). Reserves are from [softres.it](https://softres.it/).

Fan-made, not affiliated with Blizzard.
