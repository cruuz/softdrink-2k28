# SOFTDRINK 2K28

SOFTDRINK 2K28 turns your own copy of ESPN NFL 2K5 (USA, original Xbox) into a 2026 season disc: teams, rosters, uniforms, faces and coaches, modern stadiums and today's TV look. It is a free, unofficial fan mod. You install it with the free [2K5 Mod Studio](https://github.com/cruuz/2k-football-mod-tools).

The current version is **v0.10.1**. It goes with **2K5 Mod Studio beta 81.1 (1.0 RC117)**.

[Download the Studio](https://github.com/cruuz/2k-football-mod-tools/releases/tag/beta-81.1) · [Full release notes](https://github.com/cruuz/2k-football-mod-tools/releases/tag/beta-81.1) · [Game files of v0.10.1](https://github.com/cruuz/softdrink-2k28/releases/tag/v0.10.1) · [Start here, step by step](START_HERE.txt)

## Full or LITE

| Edition | File | Made for |
| --- | --- | --- |
| **Full (128 MB, recommended)** | `SOFTDRINK-2K28-v0.10.1.2k5patch` (Redskins: `SOFTDRINK-2K28-Redskins-v0.10.1.2k5patch`) | xemu with **System Memory at 128 MiB** and the **Complex 4627** BIOS as Flash ROM. It also starts in xbased with Console memory set to 128 MB (debug kit). |
| **LITE (64 MB)** | `SOFTDRINK-2K28-v0.10.1-LITE-64MB.2k5patch` (Redskins: `SOFTDRINK-2K28-Redskins-v0.10.1-LITE-64MB.2k5patch`) | Machines with the original 64 MB of memory: xbased at 64 MB, an original Xbox or an Android emulator. We have not tested it on a real Xbox or on Android. |

Full is the complete game, with the rosters, depth charts and injuries of December 31, 2026. LITE has this season's teams in the original roster size, with the rosters and depth charts of December 31, 2026 and no injuries. It leaves out what needs more memory, among it the new menus, MyCareer, the new 3D faces and the 2-Minute Drill. [What LITE leaves out](https://github.com/cruuz/2k-football-mod-tools/blob/beta-81.1/docs/mod_editor/2k5_mod_studio_faq.md#what-is-the-difference-between-full-and-lite)

LITE replaces the 64 MB pack of v0.9.

## What you need

- Your own unmodified ESPN NFL 2K5 USA disc image for the original Xbox, dumped from a disc you own, as one image file (`.iso` or `.xiso`). A raw (redump) dump or a rebuilt (repacked) image is fine. A disc someone already modded is refused. An extracted game folder is not an image file: turn it into an xiso first. Your image is never changed.
- [2K5 Mod Studio beta 81.1](https://github.com/cruuz/2k-football-mod-tools/releases/tag/beta-81.1) for Windows, Linux, Steam Deck or macOS. The Studio downloads the game patch for you.
- At least 10 GB of free space for the disc and 2 GB for the download. The finished disc is about 7.3 GB for Full and 6.1 GB for LITE.
- An emulator such as [xemu](https://xemu.app). It needs its own BIOS files, which this project does not supply. [xemu's required files](https://xemu.app/docs/required-files/)

## Install

1. Install and open 2K5 Mod Studio.
2. On **Home** press **Install SOFTDRINK 2K28** and choose your untouched disc image. Use the original image for every update, not an older SOFTDRINK disc.
3. Leave **Full** selected or choose **LITE**. For the Redskins, tick **Keep Washington Redskins**. Then press **Download and install**. If the connection breaks, press the button again and it goes on where it stopped.
4. Wait for **Your disc is ready**.
5. In xemu open **Machine, Settings, System**. For Full set System Memory to **128 MiB** and Flash ROM to **Complex 4627**. For LITE use **64 MiB**. Close xemu completely and open it again after a change. Then choose **Machine, Load Disc** and pick the new image.
6. In the game, start a new franchise. The new players are already on the disc.

Did you download the `.2k5patch` file yourself? Press **I already have the SOFTDRINK download** on **Home** and choose it as it is. Do not unzip it.

More help: [install guide](https://github.com/cruuz/2k-football-mod-tools/blob/beta-81.1/docs/mod_editor/install_softdrink_2k28.md) and [recommended xemu settings](https://github.com/cruuz/2k-football-mod-tools/blob/beta-81.1/docs/mod_editor/recommended_xemu_settings.md).

## Before you play

- Start a new franchise. A franchise from an older version will not have everything and may not work correctly. If you still want to load one, copy the save first and turn **Auto Save** off before you play or simulate.
- If you have played an older version, your saved settings win over the new defaults. [START_HERE.txt](START_HERE.txt) says how to get the new ones.
- A franchise saved on the Full edition shows as **Damaged** in LITE. Don't delete it. It still loads on the Full edition.
- The Build tab can update a copy of a v0.9 disc, for xemu only and only in part. For everything new, install v0.10.1 from your original disc.

## Make your own version

Press **Customize** on **Home**, then **SOFTDRINK 2K28 (recommended)** under **Starting point**. Every option starts as in the release. Change what you like and press **Make my disc**. The Studio downloads the editable files for this (about 410 MB). A full build needs about 35 GB of free space for a while.

The same from a source checkout of [2k-football-mod-tools](https://github.com/cruuz/2k-football-mod-tools), with your own file names:

```sh
python tools/nfl2k5_modpack.py check SOFTDRINK-2K28-v0.10.1.2k5patch --image "your disc.iso"
python tools/nfl2k5_modpack.py apply SOFTDRINK-2K28-v0.10.1.2k5patch --source "your disc.iso" --out "SOFTDRINK 2K28 v0.10.1.iso"
python tools/nfl2k5_modpack.py extract SOFTDRINK-2K28-v0.10.1.2k5patch --out "SOFTDRINK files" --customize --sources-file SOFTDRINK-2K28-Sources-v0.10.1-editable-optional.2k5sources
python tools/nfl2k5_modpack.py build-sources --recipe "SOFTDRINK files/SOFTDRINK-build-recipe.json" --source "your disc.iso" --out "My version.iso"
```

`check` changes nothing. `apply` installs the ready-made disc. `extract` writes the editable files into a new folder, and `build-sources` builds a disc from them.

## Versions

- **v0.10.1**: a hotfix of v0.10 with the rosters, depth charts and injuries of December 31, 2026 (LITE without injuries), fairer ratings for receivers, running backs, tight ends and every regular starter, challenges and replay reviews that no longer give the points to the wrong team, signing after a release, the coin toss notice, the SportsCenter TRADES card, the sprint ring, GameCast Jump In, and a Redskins version of Full and LITE.

- **v0.10**: new full screen menus in 16:9, a new TV look in the game, a true 16:9 picture, trades with up to three players and three picks a side, Injured Reserve and Practice Squad pages, a new draft, the MyCareer Hub with First Person Football, the 2-Minute Drill, 2,368 players with their own 3D head, 700 uniforms from this season's photos, twelve stadium models of our own, new playbooks for all 32 teams and many fixes for crashes and freezes. Most of the big parts are in Full only. LITE has 628 uniforms and its own list. See the [full release notes](https://github.com/cruuz/2k-football-mod-tools/releases/tag/beta-81).

- **v0.9**: fixes the bugs players reported after v0.8 (the same rookie name in almost every draft class, starters retiring in their prime, CPU teams signing and cutting the same players all season, injured reserve players on no team, cornerbacks with tackles before week 1, League Leaders showing the wrong pass rushers, the Team Card on the original rosters, MyCareer freezing at a punt when you play only your snaps, the MyCareer camera on defense, the 2021 Rams showing STL, kickers taken early in drafts and more), and adds 2026 ratings, play calling and the generic announcer line for all 32 head coaches; a TEAM HISTORY screen on ESPN.com with the real 2002 to 2025 history of every team, records, all time leaders, awards and the Hall of Fame, box scores from the Schedule, and division, conference, home and road records on Team Standings; CPU quarterbacks that throw on time and check down, quicker deep and rollout throws, modern CPU clock management and man defenders that stop spinning on curls; L and R slide protection calls in the audible menu with a button legend, and the ball spot on the play-call screen; League Leaders that rank pressures and QB hits correctly with an Offensive Line tab and simulated seasons tuned for 17 games; the punt camera, weekly Player Progress views, 49 more real headshots, sideline kit fixes and startup screens that say what to change. See the [v0.9 release notes](https://github.com/cruuz/softdrink-2k28/releases/tag/v0.9) for the full scope and limits.

- **v0.8**: a 4,096-player roster with 450-prospect draft classes every year, undrafted players at every position, retirement by age and a smarter 53-man cut with a preseason warning; MyCareer creates a player again; real season history, years pro and real official headshots for the created free agents; CPU defenses that call their real 2025 coordinators' fronts, coverages and blitzes, coverage-only defensive audibles and modern books in Situation mode; pass rush and pass blocking by the ratings, and new stats (pressures, QB hits, sacks allowed, targets); equal catch odds for human and CPU, CPU quarterbacks who read by their ratings, and star charge-ups for every star; a Super Bowl champion and MVP notice, a champions history page that starts with every real Super Bowl from XXXIX to LX, and modern award voting; realistic simulated rushing with running back injuries, NFL pass and run balance and simulated overtime under the 2025 rule; realistic draft prospects and headshots with real bust and steal rates; the real Super Bowl, network and team-season logos, rebuilt sideline uniforms for 63 kits, a tighter Broadcast camera and kicks shown from behind the kicker, and new-profile defaults of 7-minute quarters, 15-minute sim quarters and Chop Block on. See the [v0.8 release notes](https://github.com/cruuz/softdrink-2k28/releases/tag/v0.8) for the full scope and limits.

- **v0.7**: 533 real unsigned NFL players join free agency on a bigger roster, with CPU teams restructuring contracts, keeping their stars and staying at 50 players; NFL-like aging and retirement by position, weekly progression, rookie stars, stars earned and lost over a career, and a working Player Progress screen; 3,569 new rookie faces that follow each prospect, rarer names and suffixes, a broadcast-paced draft and a very rare gray alien prospect; CPU clock management that kneels, calls timeouts and goes for it late, better third-down and short-yardage calls, and runners who stay in bounds; pass protection, kick coverage, the modern force-out rule, simulated games at NFL pace, higher Throw Power and a mid-game Choose Side that no longer crashes; scorebug, SportsCenter, stadium board, play clock, turf and crowd cutaway fixes, team-colored sleeves, dreads and locs with hair over the top, real suffixes, corrected colleges and announcer names, and scanned faces for all 32 head coaches; the Crib cut down to a Trophy Room, and the 2006 Sarasota Seamen as a classic team. It fixes the reported Contracts and Free Agents freeze, MyCareer with a custom name, the Studio Build tab, trades through Week 9 and the two-minute warning. See the [v0.7 release notes](https://github.com/cruuz/softdrink-2k28/releases/tag/v0.7) for the full scope and limits.

- **v0.6.1**: fixes the defensive play-call menu freeze, the MyCareer Fast Forward crash and the MyCareer depth chart freeze, and adds rebuilt playbooks with about 1.76 times the original game's plays per team book, accurate short throws and longer run blocking, 149 classic teams, new 25th Anniversary moments with 105 more face scans, the 2026 head coaches and officials, 2026 fans, and a rebuilt U.S. Bank Stadium exterior. See the [v0.6.1 release notes](https://github.com/cruuz/softdrink-2k28/releases/tag/v0.6.1).

- **v0.6**: adds rebuilt 32-team modern offense and defense books with team packages, Modern 2 CPU decisions, stars-only player abilities, letter grades and a franchise honors page, corrected experience and higher Throw Power, plus Anniversary menu, uniform and venue corrections, primary, alternate and throwback uniform work, modern goalposts, retuned rain and an Allegiant Stadium rebuild. Its editable source recipe was not certified to rebuild the disc. See the [v0.6 release notes](https://github.com/cruuz/softdrink-2k28/releases/tag/v0.6).

- **v0.5**: commentary uses available surnames or jersey numbers; the dated free-agent pool grows to 377 players, including 18 quarterbacks; the refreshed roster starts with 155 vacant records for historical imports and Create Player; modern facemasks gain cage clearance; selected uniform fonts, crowd joins, field art and end-wall play-clock digits are corrected. Anniversary has 51 chronological moments, including the Unc Bowl. The incomplete Practice Squad screen is removed. Passing and ordinary ball-carrier input changes have offline native checks and still need a gameplay check. New player ratings are estimates, appearances are generic and no new individual headshots are added. See the [v0.5 release notes](https://github.com/cruuz/softdrink-2k28/releases/tag/v0.5) for the full scope and limits.

- **v0.4**: normal and shotgun/spread personnel use the lead running back; SPECIAL PWRB has a separate order; 236 affected free agents use the native no-photo fallback instead of a repeated wrong portrait; and 135 modern stadium crowd variants have corrected spacing and billboard heights. MetLife is unchanged. The installed image matches the desktop test disc and retains its Anniversary and kickoff corrections. Load the disc roster and start a fresh franchise for the roster changes; existing saves retain their stored players and depth charts.

- **v0.3**: fixes the release of both teams on onside kicks with dynamic kickoffs enabled; corrects portraits, reviewed skin tones and star icons in the 25 added Anniversary moments; corrects the starting situations for the Tyree, Holmes and Butler moments; and includes the frozen 2 October 2026 roster update described below.
- **v0.2**: lowers the flight of deep balls while leaving throws up to 40 yards unchanged; removes the blocks of color behind end-zone lettering at Chicago, Kansas City, Washington and Cleveland; and makes the ESPN scorebar's timeout marks dim as each team uses its timeouts.
- **v0.1**: the first release.

The roster snapshot included in v0.3 moves J.J. McCarthy from Minnesota to the Giants and places Claudin Cherelus, Odell Beckham and KhaDarel Hodge in free agency, alongside depth-chart adjustments. This describes the supplied snapshot dated 2 October, rather than a live roster feed.

Anniversary content retains the earlier portrait and star corrections. Some period field details, unavailable venues and the Unc uniforms remain documented approximations; the two new 2025 teams include 32 labeled template appearances among 106 players.

## Testing and limits

Nobody has played the finished v0.10.1 disc from start to finish with a controller yet. It was checked in the xemu emulator, in games the computer played against itself, and by running the game's own code outside the game. The [full release notes](https://github.com/cruuz/2k-football-mod-tools/releases/tag/beta-81.1) say what was seen in the running game and list the known issues.

## Report a problem

Open **Help, Check my SOFTDRINK disc…** in the Studio, choose the disc you played and press **Copy report**. Add your edition, emulator and graphics card, the teams, the week and what you pressed last. If it depends on a save, attach the save with all its files. For a disc you built yourself, add **Copy Build summary**.

[Game bug reports](https://github.com/cruuz/softdrink-2k28/issues) · [Questions and answers](https://github.com/cruuz/2k-football-mod-tools/blob/beta-81.1/docs/mod_editor/2k5_mod_studio_faq.md) · [Discord](https://discord.gg/FkNSKRAKch)

## What is in the files

The patch contains the changes of the mod. The installer reads the unchanged game data from your own disc. The download is not a game you can play by itself. The editable files are a separate, optional download.

This is an unofficial fan project, not affiliated with or endorsed by the NFL, the NFLPA, ESPN, 2K or any team. Team, league and broadcast names and marks belong to their owners.

Prepared by Claude on Noah's behalf.
