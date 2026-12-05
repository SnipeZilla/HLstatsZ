# HLstatsZ

**Real-time player stats and rankings for GoldSrc, Source and Counter-Strike 2 servers.**

HLstatsZ is the HLstatsX you know, kept alive and brought up to date. Players get their rank, points after each
kill, daily awards, and a website with their whole history: a reason to come back to your server. You get one
small daemon that never needs watching.

It is the only active HLstatsX fork with ***native*** **Counter-Strike 2 support**, and it still runs every
GoldSrc and Source game HLstatsX:CE did. Hosting companies, internet cafés and gaming communities use it around
the world.

| | |
| --- | --- |
| **[INSTALL.md](INSTALL.md)** | Install on Windows or Linux, step by step, with every command to copy and paste. |
| **[GUIDE.md](GUIDE.md)** | The settings worth knowing: add a server, configure it, bans. |
| **[HLstatsZ Web](https://github.com/SnipeZilla/hlstatsz-web)** | The website that shows the stats, with its installer for the database. |
| **[HLstatsZ Plugins](https://github.com/SnipeZilla/hlstatsz-plugins)** | ELO, KAST, Matches, Advertisement, bans: ready to use. |
| **[Amxmodx Sourcemod Cssharp](https://github.com/SnipeZilla/hlstatsz-plugins)** | in game plugins. |

## Why HLstatsZ

- **Already on HLstatsX:CE? Keep everything.** Point the daemon at your database: same players, same history,
  same plugins on the game servers.
- **One daemon for all your servers.** CS 1.6, TF2 and CS2 side by side, on one port.
- **Set it up and forget it.** It starts with the machine, restarts and reconnects by itself, and runs the daily
  awards and bans without cron.
- **Light on your game servers.** Run it next to the database, not on a game server: a game server only sends
  its log lines. Windows or Linux, MariaDB or MySQL.

## Plugins

Plugins run in the daemon, not in your game servers. They work from what HLstatsZ knows (every player, every kill
and where it happened), the logs of the game, RCON, the web and more.

- **A plugin cannot crash the daemon.** Its errors are caught: one that fails to load is left out, one that
  keeps failing is switched off, and the daemon goes on.
- **It does what an in-game plugin can't.** e.g. Our Training plugin makes bots move like human players on any map,
  with no navigation mesh: the daemon works out where they go from thousands of real kills. Too much calculation
  for a game server, which only gets the result via RCON.
- **It is future proof.** Most plugins need nothing in game: they print to the player, so a game update has nothing to
  break.

Ready to use: **ELO** (a FACEIT-like ladder), **KAST** (round-by-round impact), **Matches** (clan challenges and
tournaments), **Advertisement** and **HLZBans**, in
[HLstatsZ Plugins](https://github.com/SnipeZilla/hlstatsz-plugins). Or [write your own](plugins/hlstatsz/Readme.md).

## Under the hood

Perl + [Mojolicious](https://mojolicious.org): one non-blocking event loop.

- **Async I/O.** UDP (GoldSrc, Source) and HTTP (CS2) logs on one port, each in its own queue: a busy server
  never holds back the others.
- **Promises.** The daemon and its plugins ask a game server or a website and go on: the answer is handled when
  it comes.
- **Batched writes.** A few big inserts, not thousands of small ones.
- **Hardened.** `use strict` everywhere, no `eval` on database settings, log bytes always decoded.

## Measure it: the profiler

Stats daemons have a reputation of being heavy. Measure this one: set `Profile 1` in `hlstats.conf`, restart, let
it run while your servers are busy, then open `profile/hlstatsz_profile_viewer.html` and drop
`hlstatsz_profile.log` (same folder) on it. For *your* machine, it shows:

- how busy the daemon is at your peak hour, and **how many game servers it can handle**;
- what it waits for: the database, RCON, a slow query, the processor;
- **what each plugin costs**, hook by hook.

The viewer works offline: your log is read in your browser and goes nowhere. It never takes more than about
10 MB.

## Also from SnipeZilla

**[SZM, SnipeZilla Server Manager 2](https://github.com/SnipeZilla/szm)**: your game servers installed, updated
and started again after a crash, from a web page. It also installs SourceMod, AMX Mod X and CounterStrikeSharp,
which the HLstatsZ plugins need. One file to run, on Windows and Linux. SZM keeps the servers up, HLstatsZ keeps
the score.

## Lineage

```
HLstats (Simon Garner)
  └─ HLstatsX (Tobias Oetzel)
       └─ ELstatsNEO (Malte Bayer)
            └─ HLstatsX:CE (Nicholas Hastings)
                 └─ HLstatsZ (SnipeZilla) ← now you are stuck here
```

## Credits

Based on HLstatsX:CE 1.6.19  
Maintained and modernized by [SnipeZilla](https://github.com/SnipeZilla)  
Validation and help by [ghost-](https://github.com/ghostt187)

Help and news: [snipezilla.com](https://snipezilla.com)

Licensed under the GNU General Public License v2 or later.
