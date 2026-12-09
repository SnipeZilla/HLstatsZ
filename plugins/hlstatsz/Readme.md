# Plugins for the HLstatsZ daemon

A plugin is one Perl file in this folder (`plugins/hlstatsz/`, next to `hlstats.pl`). The daemon loads every
`*.plib` it finds here when it starts. A plugin asks to be called when something happens on a game server (a
**hook**) or every so many seconds (a **timer**), and gets a few functions to work with the servers, the players
and the database.

The match mode is a plugin: [Match.plib](Match.plib). So is what a server says to its players and asks of them
(timed messages, welcomes, a minimum of hours in the game, a Steam group, a maximum ping): [Advertisement.plib](Advertisement.plib),
which is set up on the website (Admin > Plugins > Advertisement). And so is the ELO ladder of each game, where every map played on a
rated server is a match: [Elo.plib](Elo.plib), set up on the website too (Admin > Plugins > ELO).

- [Running plugins](#running-plugins)
- [Writing a plugin](#writing-a-plugin)
- [Hooks](#hooks)
- [Functions](#functions)
- [Servers and players](#servers-and-players)
- [Your own tables](#your-own-tables)
- [With a side on the website](#with-a-side-on-the-website)
- [Lines from your own game-server plugin](#lines-from-your-own-game-server-plugin)
- [Good to know](#good-to-know)

---

## Running plugins

| To | Do this |
|---|---|
| **Add** a plugin | Put its `.plib` file in this folder and restart HLstatsZ. |
| **Take one off** | Move its file out of the folder (or rename it, e.g. `Match.plib.off`) and restart HLstatsZ. |
| **Start without any** | `Plugins 0` in `hlstats.conf`. A quick way to see whether a problem comes from a plugin. |

What the daemon guarantees, with any plugin:

- **No plugin, no difference.** An empty folder, no folder, or `Plugins 0`: the daemon does exactly what it did
  before there were plugins.
- **A plugin cannot stop the daemon.** A plugin that does not load is left out. An error in a plugin is printed with
  its name, and the daemon goes on with the next log line. A plugin with 10 errors in a minute is switched off
  until the next restart.
- **A plugin does not change what the daemon counts** by being called: the daemon does not use what a hook returns.
  A plugin can ask for one thing, and says so in the output of the daemon: that nothing counts on a server while it
  has something of its own going on there ([the ranking of a server](#the-ranking-of-a-server)).

With `DebugLevel 1` the daemon prints what it loaded:

```
PLUGIN: Match 1.0.0 loaded (Match.plib: 11 hook(s), 1 timer(s))
PLUGIN: Plugin API 1, 1 of 1 plugin(s) loaded from ./plugins/hlstatsz
```

A plugin that failed to load, an error in a plugin and a plugin that is switched off are printed whatever the
`DebugLevel` (on the error output when the daemon prints nothing else).

---

## Writing a plugin

`Hello.plib`: greets the players and counts the headshots of the map.

```perl
package HLZ::Plugin::Hello;    # a package of your own: your subs cannot collide with the daemon's

use strict;
use warnings;

HLZ::plugin(
    name        => 'Hello',
    version     => '1.0.0',
    api         => 1,
    author      => 'You',
    description => 'Greets the players and counts the headshots of the map',
);

my %headshots;    # server address => Steam ID => headshots on this map

HLZ::on(player_enter => sub {
    my ($e) = @_;
    return if $e->{player}{is_bot};
    HLZ::tell($e->{player}, "Welcome $e->{player}{name}! Type !hs for your headshots on this map.");
});

HLZ::on(kill_counted => sub {
    my ($e) = @_;
    $headshots{ $e->{addr} }{ $e->{killer}{uniqueid} }++ if $e->{headshot};
});

HLZ::on(chat => sub {
    my ($e) = @_;
    return unless $e->{message} =~ /^\/?hs$/i;    # "!hs" comes without its "!"
    my $n = $headshots{ $e->{addr} }{ $e->{player}{uniqueid} } || 0;
    HLZ::tell($e->{player}, "$n headshot" . ($n == 1 ? "" : "s") . " on this map");
});

HLZ::on(map_change => sub {
    my ($e) = @_;
    delete $headshots{ $e->{addr} } if $e->{stage} eq 'started';
});

HLZ::every(300 => sub {
    HLZ::say($_, "Headshots are counted here: type !hs") foreach HLZ::servers();
});

1;
```

How it works:

1. **The file is run once**, when the daemon starts: its database is connected and its configuration is read.
   What is at the top level of the file is your start-up code.
2. **`HLZ::plugin(...)` comes first.** `name` and `api` (the version of the plugin API you wrote it for: `1`)
   are needed; `version`, `author`, `description` and `url` are welcome. Two plugins cannot have the same name.
3. **`HLZ::on(hook => sub { ... })`** asks for a hook. Your code gets one argument, the **event**: a hash reference
   with what happened. Several plugins can ask for the same hook: they are called in the order they were loaded.
4. **`HLZ::every(seconds => sub { ... })`** asks for a timer.
5. The file ends with `1;`.

Everything a plugin uses is in the package `HLZ`: the hooks and the functions below. That is the **plugin API**,
version `HLZ::API_VERSION()`. Hooks, fields and functions are added to it, never renamed, changed or taken away:
a plugin written for version 1 keeps working.

---

## Hooks

Every event has these fields, and the ones of its hook:

| Field | |
|---|---|
| `event` | The name of the hook. |
| `server` | The game server it happened on: [a server object](#servers-and-players). `undef` for `config_reload` and `shutdown`. |
| `addr` | Its address, `"ip:port"`: what tells two servers apart. |
| `time` | When it happened (Unix time). |

A `player`, `killer` or `victim` is [a player object](#servers-and-players), bots included (`is_bot`).
`properties` is a hash reference of what the log line has in brackets: `(level "3") (kills "12")` is
`{ level => 3, kills => 12 }`.

### What the game server logged

Fired for every such line, **before** the daemon handles it and **whatever it does with it**: also when it counts
nothing because there are not enough players, because a bot is involved or the players have only bots against
them, because a plugin has the ranking off, or because it does not know the action.

| Hook | When | Fields |
|---|---|---|
| `line` | Every log line of a tracked server. | `line`: the line, without its date and time |
| `player_connect` | A player connected. | `player`, `address` |
| `player_enter` | A player entered the game. | `player` |
| `player_leave` | A player is gone: he disconnected, or the daemon took him off (he is not on the server any more, a bot at a map change). | `player` |
| `player_team` | A player joins a team. He is still on the old one: `$e->{player}{team}`. | `player`, `team` |
| `player_role` | A player changes role (class). | `player`, `role` |
| `player_name` | A player changes name. He still has the old one: `$e->{player}{name}`. | `player`, `name` |
| `chat` | A player (not a bot) typed in chat. | `player`, `message` (a leading `!` is taken off), `type`: `say`, `say_team` or `say_squad` |
| `kill` | A player killed another: any kill line, team kills included. | `killer`, `victim`, `weapon`, `headshot` (1 or 0), `properties` |
| `suicide` | A player killed himself. | `player`, `weapon`, `properties` |
| `player_action` | `"player" triggered "action"`. Also the actions the daemon makes of other lines (`headshot`, `kill_streak_3`, ...). | `player`, `action`, `properties` |
| `player_player_action` | `"player" triggered "action" against "victim"`. | `player`, `victim`, `action`, `properties` |
| `team_action` | `Team "team" triggered "action"`. | `team`, `action`, `properties` |
| `world_action` | `World triggered "action"`: `Round_Start`, `Round_End`, ... | `action`, `properties` |
| `map_change` | The game server loads a map, then has started it. | `map` (can be empty at `started`: `$e->{server}{map}` has it), `stage`: `loading` or `started` |

A plugin that counts something of its own from these hooks, and wants it to count when the daemon counts, asks
the daemon: `return if HLZ::not_counted($e->{server}, $e->{killer}, $e->{victim});`. See
[What counts](#what-counts).

### What the daemon counted

Fired **after** the daemon counted something for the ranking, with the points it gave or took. None of them is
fired on a server whose ranking a plugin has off: nothing is counted there.

| Hook | When | Fields |
|---|---|---|
| `kill_counted` | A kill that counts. | `killer`, `victim`, `weapon`, `headshot`, `killer_points`, `victim_points` (negative) |
| `teamkill_counted` | A team kill that counts. | `killer`, `victim`, `weapon`, `points` (negative) |
| `suicide_counted` | A suicide that counts. | `player`, `weapon`, `points` (negative) |
| `points` | Points for anything else: the reward of an action, a team bonus. | `player`, `points`, `action`, `reason`: `action` or `team` |

### The daemon itself

| Hook | When | Fields |
|---|---|---|
| `server_up` | The daemon starts tracking a game server: at its first log line after the daemon started or re-read its configuration. | |
| `server_down` | The daemon lets go of a game server that has been silent. | |
| `config_reload` | The daemon re-read its configuration (**Reload** in the admin panel). It tracks no server any more: each comes back with `server_up`. | |
| `shutdown` | The daemon stops. The last chance to write what is in memory. | |

### What another plugin tells

A plugin can tell the others that something happened in it, with `HLZ::announce()`. They hear it as a hook named
after the plugin and its event: `Match.end`.

```perl
HLZ::announce(end => (match => 12, winner => 1));         # in Match.plib

HLZ::on('Match.end' => sub { my ($e) = @_; ... });        # in any other plugin
```

- **The daemon has nothing to do with it.** Nothing is added to HLstatsZ for a new event of a plugin, and the
  ranking does not change.
- **The event** has the fields the plugin gave, and with them `event` (`Match.end`), `plugin` (`Match`), `server`,
  `addr` and `time` as every hook. A plugin that tells from a timer gives the server itself
  (`server => $server, addr => ...`), or `server => undef` when it is about no game server.
- **Asking for the hook of a plugin is never an error.** Without that plugin it is never fired, and yours runs all
  the same: the daemon says so once when it starts (`DebugLevel 1`). The order the files are loaded in does not
  matter.
- **An error in a plugin that listens is its own**: it is printed under its name, and the plugin that tells goes on.
- The event name: lower-case letters, digits and `_`. A daemon older than this does not have it:
  `HLZ::on('Match.end' => \&code) if defined &HLZ::announce;`.

What the Match plugin tells:

| Hook | When | Fields |
|---|---|---|
| `Match.end` | A match the daemon was running is over. Its result is written. | `match` (its id), `title`, `game`, `result`, `winner`, `ranked`, `tournament`, `teams`, `points`, `maps_won`, `players`, `substitutes` |

| Field of `Match.end` | |
|---|---|
| `result` | `finished`, `forfeit` (a team of a tournament did not come) or `cancelled` (the match has no result). |
| `winner` | `1` or `2`, the side that won. `0` for a draw, and for a match without a result. |
| `ranked` | 1 when the match counts for the ranking of HLstatsZ. |
| `tournament` | The id of its tournament, or 0. |
| `teams`, `points`, `maps_won` | For each side: `$e->{teams}{1}` and `$e->{teams}{2}` are the names, `points` the score of the match (its match points: a kill is one, a suicide or a team kill one less), `maps_won` the maps. |
| `players` | The players of the two sides as the match ends. Each one: `steamid` (as the daemon keeps it: `1:234`), `playerid` (`undef` for one who never came), `team` (1 or 2), `kills`, `deaths`, `headshots`, `suicides`, `teamkills`, `best_streak`, `points` (his match points), `ranking` (the points of the ranking of HLstatsZ he won or lost in the match; 0 in a match that does not count, whose server counts nothing while it is played), `seconds` (played). |
| `substitutes` | The same for those on the bench, and for a player whose place was taken. |
| `server` | The server it was played on. `undef` when the daemon lost it. |

A rating of your own, moved by the result of each match while HLstatsZ counts its points as always:

```perl
package HLZ::Plugin::Elo;

use strict;
use warnings;
use List::Util ();

HLZ::plugin(name => 'Elo', version => '1.0.0', api => 1, description => 'A rating moved by the result of each match');

HLZ::db_update(1 => sub {
    HLZ::execute("
        CREATE TABLE IF NOT EXISTS hlstats_Elo_Players (
            playerId int(10) unsigned NOT NULL,
            game varchar(32) NOT NULL,
            elo int(11) NOT NULL default '1000',
            matches int(10) unsigned NOT NULL default '0',
            PRIMARY KEY (playerId, game)
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci
    ");
});

HLZ::on('Match.end' => sub {
    my ($e) = @_;
    return unless $e->{result} eq 'finished';    # not a forfeit, not a match without a result

    # the rating of a side: the average of its players (1000 for a first match)
    my (%side, %elo);
    foreach my $p (grep { $_->{playerid} } @{ $e->{players} }) {
        my $sth = HLZ::query("SELECT elo FROM hlstats_Elo_Players WHERE playerId = ? AND game = ?", $p->{playerid}, $e->{game});
        my ($elo) = $sth ? $sth->fetchrow_array : ();
        $sth->finish if $sth;
        $elo{ $p->{playerid} } = $elo // 1000;
        push @{ $side{ $p->{team} } }, $p->{playerid};
    }
    return unless $side{1} && $side{2};
    my %average = map { my $team = $_; ($team => List::Util::sum(map { $elo{$_} } @{ $side{$team} }) / @{ $side{$team} }) } 1, 2;

    # what side 1 was expected to score, what it scored (1 a win, 0.5 a draw, 0 a loss), and 25 points at most
    my $expected = 1 / (1 + 10 ** (($average{2} - $average{1}) / 400));
    my $scored   = $e->{winner} == 1 ? 1 : $e->{winner} == 2 ? 0 : 0.5;
    my $change   = int(25 * ($scored - $expected) + ($scored >= $expected ? 0.5 : -0.5));

    foreach my $team (1, 2) {
        my $points = $team == 1 ? $change : -$change;
        foreach my $playerid (@{ $side{$team} }) {
            HLZ::execute("
                INSERT INTO hlstats_Elo_Players (playerId, game, elo, matches) VALUES (?, ?, 1000 + ?, 1)
                ON DUPLICATE KEY UPDATE elo = elo + ?, matches = matches + 1
            ", $playerid, $e->{game}, $points, $points);
        }
    }
    HLZ::say($e->{server}, sprintf("ELO: %s %+d, %s %+d", $e->{teams}{1}, $change, $e->{teams}{2}, -$change)) if $e->{server};
});

1;
```

---

## Functions

| Function | |
|---|---|
| `HLZ::plugin(name => ..., version => ..., api => 1, ...)` | Who the plugin is. First line of the file. `site => 'folder'` when its side on the website is a folder of another name than its own in lowercase. `settings => { ... }`: its settings, said once for both sides, see [Settings](#settings). |
| `HLZ::on(hook => \&code)` | Asks for a hook. Several at once: `HLZ::on([qw(kill suicide)] => \&code)`. |
| `HLZ::every(seconds => \&code)` | Calls the code every so many seconds (1 at least). Returns an id. |
| `HLZ::after(seconds => \&code)` | Calls the code once, after so many seconds. Returns an id. |
| `HLZ::cancel(id)` | Stops a timer. |
| `HLZ::log(text)` | A line in the output of the daemon, under the name of the plugin. `HLZ::log(text, 3)`: only at `DebugLevel 3`. `HLZ::log(text, 1, server)`: with the address of the game server the line is about in front of it, as the daemon's own lines have it. |
| `HLZ::servers()` | The game servers the daemon is tracking. |
| `HLZ::server()`, `HLZ::server("ip:port")` | The server of the line being handled, or the one at that address. `undef` when there is none. |
| `HLZ::players(server)` | The players on a server, bots included. |
| `HLZ::player(server, steamid)` | The player with that Steam ID (`STEAM_0:1:234`, `[U:1:469]` or `1:234`), or `undef`: he is not there, or the server is not. |
| `HLZ::is_admin(player)` | Whether the player is an admin of the game server he is on: one of the Admins in the settings of the server. |
| `HLZ::say(server, text)` | A line of chat to everybody on the server. |
| `HLZ::tell(player, text)` | A line of chat to one player. |
| `HLZ::show(server or player, where, text)` | A text in the `chat`, the `center` of the screen, the `hint` box or a `menu`, with colours. See [Showing a text](#showing-a-text). |
| `HLZ::can_show(server or player, where)` | Whether `HLZ::show()` shows a text there (`center`, `hint`, `menu`) on that server, and not in the chat instead. See [Showing a text](#showing-a-text). |
| `HLZ::colors(server, text)` | The colours of a text (`{green}`, `{red}`, `{default}`...) the way the game of the server writes them. See [Showing a text](#showing-a-text). |
| `HLZ::pings(server => \&code)` | Asks the game server for the pings of its players, without waiting: each player then has his in `ping`. See [The pings](#the-pings). |
| `HLZ::rcon(server, command, ...)` | A console command on the game server, or several at once. Sent without waiting for the answer. See [Asking a game server](#asking-a-game-server). |
| `HLZ::ask(server, command => \&code)`, `HLZ::ask(server, command)` | A console command whose answer you need (the value of a cvar), without the daemon waiting for it: to your code, or as a promise. See [Asking a game server](#asking-a-game-server). |
| `HLZ::kick(player, reason)` | Takes a player off his game server, with the reason he reads. See [Taking a player off a server](#taking-a-player-off-a-server). |
| `HLZ::steamid64(player)` | His Steam ID the way the pages and the Web API of Steam write it: `76561197960266197`. Also from `STEAM_0:1:234`, `[U:1:469]` or `1:234`. `""` for a bot. |
| `HLZ::http_get(url => \&code)` | Asks a web address, without the daemon waiting for the answer. See [Asking the web](#asking-the-web). |
| `HLZ::json_decode(text)` | The data of an answer that is JSON; `undef` of one that is not. |
| `HLZ::can_https()` | Whether this Perl can ask an `https://` address (it needs the module IO::Socket::SSL). |
| `HLZ::give_points(player, points)` | Gives ranking points to a player on a server, or takes them (negative). `HLZ::give_points(playerid, points)`: to a player who may not be playing (a season is over), on the server he is on, else in the database. |
| `HLZ::player_action(player, code, ...)` | Writes that a player did an action of the plugin: it is with his actions, and an award of the game can count it each day. See [Awards](#awards). |
| `HLZ::add_action(game, code, ...)` | Adds an action of the plugin to a game before a player does it, with its award: the award is on the award pages of the game from the start. See [Awards](#awards). |
| `HLZ::give_award(game, code, [[playerid, count], ...], ...)` | An award the plugin gives itself (the end of a season): the first winner holds it. See [Awards](#awards). |
| `HLZ::add_award(game, code, ...)` | Adds an award the plugin gives itself to a game before it is first given: it is on the award pages of the game from the start. See [Awards](#awards). |
| `HLZ::daily_award(game, code, day => sql, total => sql, ...)` | A daily award counted from the tables of the plugin: `hlstats-awards.pl` gives it each day to the best of the day, from its query. See [Awards](#awards). |
| `HLZ::daily_award_off(code)` | Nobody gets that daily award any more, in any game. |
| `HLZ::add_ribbon(game, award, count, ...)` | A ribbon of the game for the players who won an award of the plugin so many times. See [Awards](#awards). |
| `HLZ::ranking_off(server)`, `HLZ::ranking_off(server, seconds)` | Nothing counts on that server until `HLZ::ranking_on(server)`, or for so many seconds. See [The ranking of a server](#the-ranking-of-a-server). |
| `HLZ::ranking_on(server)` | The server counts again. |
| `HLZ::ranking_is_off(server)` | True while a plugin has the ranking of the server off. Without a server: the one of the line being handled. |
| `HLZ::not_counted(server, players...)` | Why the daemon counts nothing on the server right now: `plugin`, `players`, `bots`, `bonus_round`, or `bot` for a kill of or by a bot. `''` when it counts. See [What counts](#what-counts). |
| `HLZ::min_players(server, players)`, `HLZ::min_players(server)` | MinPlayers of the server for as long as the plugin says, then its own again: a match counts whatever the number of its players. See [What counts](#what-counts). |
| `HLZ::keep_name(server)`, `HLZ::keep_name(server, 0)` | The server keeps its name while its game server goes by another one (a match names it after itself), then takes it again. See [Servers and players](#servers-and-players). |
| `HLZ::kill_points(points, name[, victim_points])` | From a `kill` hook: what the players are told that kill is worth. See [The points of a kill](#the-points-of-a-kill). |
| `HLZ::kill_score(points, name, killer_score, victim_score)` | From a `kill` hook: the kill told in a score of the plugin's own, `Ann (23) got 1 match point for killing Bob (2)`. See [The points of a kill](#the-points-of-a-kill). |
| `HLZ::kill_note(text)` | From a `kill` hook: something to add to the line of a kill the daemon counts, after its points. See [The points of a kill](#the-points-of-a-kill). |
| `HLZ::announce(event => fields...)` | Tells the other plugins that something happened in this one: they hear the hook `Plugin.event`. See [What another plugin tells](#what-another-plugin-tells). |
| `HLZ::query(sql, values...)` | A `SELECT`. Returns a statement: `fetchrow_array`, then `finish`. `undef` when it failed. |
| `HLZ::execute(sql, values...)` | An `INSERT`, `UPDATE` or `DELETE`. Returns the number of rows. |
| `HLZ::execute_cached(id, sql, values...)` | The same, for a statement you run often: prepared once, under an id of your choice. |
| `HLZ::option(keyname)` | An option of HLstatsZ itself (the table `hlstats_Options`), read from the database. `undef` when there is none. |
| `HLZ::settings()` | The settings of the plugin: a hash reference. The ones it declared are always there, each between what it can be; the others as its page on the website saved them. See [Settings](#settings). |
| `HLZ::settings(\&code)` | Calls the code now with the settings and whether the plugin is on, and again each time one of the two changed. See [Settings](#settings). |
| `HLZ::enabled()` | Whether an admin switched the plugin on, on the website. |
| `HLZ::problem(text)` | Says what keeps the plugin from working, for the website to show; `HLZ::problem('')` when nothing does any more. |
| `HLZ::db_update(1 => \&code, 2 => \&code)` | Makes and changes the tables of the plugin when it is loaded: see [Your own tables](#your-own-tables). |
| `HLZ::has_table(table)`, `HLZ::has_column(table, column)` | Whether the database has the table, and the table the column. |
| `HLZ::importing()` | True while the daemon reads a log file (`--stdin`) and not the game servers. |
| `HLZ::has_hook(hook)`, `HLZ::hooks()` | Whether this daemon has a hook; all of them. |
| `HLZ::plugins()` | The plugins that are loaded: `name`, `site`, `version`, `author`, `description`, `url`, `file`, `disabled`. |
| `HLZ::API_VERSION()`, `HLZ::daemon_version()` | The version of the plugin API, and of HLstatsZ. |

### The ranking of a server

A plugin that has something of its own going on a server (a training against bots, a warm-up, a game mode that
should not count) switches the ranking of that server off, and on again when it is over:

```perl
HLZ::on(world_action => sub {
    my ($e) = @_;
    HLZ::ranking_off($e->{server}) if $e->{action} eq 'training_begin';
    HLZ::ranking_on($e->{server})  if $e->{action} eq 'training_end';
});
```

- **While it is off the daemon counts nothing** of what happens on that server, as when it has too few players: no
  points, no kills, no deaths, no actions, no team bonus. The other servers count as usual.
- **Your hooks are fired all the same** for what the game server logs (`kill`, `player_action`, ...). The hooks of
  what the daemon counted (`kill_counted`, `points`, ...) are not: it counts nothing.
- **`HLZ::ranking_off(server, seconds)`** switches it off for so many seconds at most, then it is on again by
  itself. Call it again and the seconds start again. It is the one to use when your game-server plugin tells you
  every minute that it is still going: ask for 180 seconds each time, and a game server that tells nothing any more
  (it crashed, your plugin was taken off) gets its ranking back without you.
- **Each plugin switches for itself.** The ranking is on when no plugin has it off: `HLZ::ranking_on()` gives back
  what your plugin asked, not what another one did.
- **It cannot stay off by accident for long**: a plugin that is switched off (too many errors) has given it back, and a
  game server the daemon lets go of (`server_down`, a reload of the configuration) comes back with its ranking on.
  Ask again at `server_up` if your plugin is still at it.
- **The players are not told** that the ranking is off: say what your plugin is doing (`HLZ::say`). A kill is told
  to them with your points ([the points of a kill](#the-points-of-a-kill)), or with `0 points`.
- In the output of the daemon (`DebugLevel 1`): `PLUGIN: Training: the ranking is off`, and what it leaves aside is
  printed as `(IGNORED) PLUGIN Training: ...`.
- A daemon older than these functions does not have them: `HLZ::ranking_off($server) if defined &HLZ::ranking_off;`.

### What counts

The daemon does not count everything a game server logs, and the hooks of
[what the game server logged](#what-the-game-server-logged) are fired all the same. A plugin that keeps a count of
its own (a ladder, a rating, an award) follows the daemon with one line:

```perl
HLZ::on(kill => sub {
    my ($e) = @_;
    return if HLZ::not_counted($e->{server}, $e->{killer}, $e->{victim});
    ...
});
```

`HLZ::not_counted(server)` says why nothing counts on the server right now, `''` when it counts:

| | |
|---|---|
| `plugin` | A plugin has its ranking off (`HLZ::ranking_off()`). |
| `players` | It has fewer players than its MinPlayers. A player counts once he is in a team; a bot too where it counts as a player (IgnoreBots 0). |
| `bots` | Its players have nobody but bots against them, and it ignores bots (IgnoreBots). |
| `bonus_round` | A round is over and the next one has not started, on a server that ignores that time (BonusRoundIgnore). |
| `bot` | Only when you give players too: one of them is a bot, on a server that ignores bots. |

- **In that order.** The first three say that nothing of the server counts for now; `bonus_round` and `bot` that
  this moment or this kill does not. To know whether the server itself counts (the time played, a round won):
  `my $why = HLZ::not_counted($server); my $off = $why && $why ne 'bonus_round';`
- **For any server, from a timer too.** Without a server: the one of the line being handled.
- **The "counted" hooks need none of it**: `kill_counted`, `teamkill_counted`, `suicide_counted` and `points` are
  fired only for what the daemon counted.
- **A plugin that brings its own players** (a match of one against one, on a server whose MinPlayers is six) has
  the daemon count whatever their number: `HLZ::min_players($server, 0)` as it starts, `HLZ::min_players($server)`
  when it is over, and the server has its own MinPlayers again. Each plugin asks for itself, and the server has the
  lowest number asked while several do. A plugin that is switched off has given it back, and a game server the
  daemon lets go of (`server_down`, a reload of the configuration) comes back with its own: ask again at
  `server_up`. In the output of the daemon: `PLUGIN: Match: MinPlayers is 0 for now (its own: 6)`.
- A team kill is the plugin's to tell: the daemon takes points for one, and counts it as a kill where the server's
  game type is deathmatch (`$server->{game_type}`).

### The points of a kill

With every kill the daemon tells the killer and the victim what it was worth: `Ann (1,005) got 5 points for
killing Bob (995)`. A kill it does not count is told with `0 points` and the reason:

| The players read | When |
|---|---|
| `got 0 points for killing Bob (995) (Ignored: needs 2 players)` | The server has fewer players than its `MinPlayers`. |
| `got 0 points for killing Bob (995) (Ignored: Round over)` | The round is over, on a server that ignores what is done until the next one. |
| `got 0 points for killing Bob (995) (Ignored: Bots)` | One of the two is a bot, on a server that ignores bots. While its players have nobody but bots against them, nothing counts there at all: no bonus either. |
| `got 0 points for killing Bob (995)` | A plugin has the ranking of the server off: it says why itself. |

A plugin that has points of its own, or its own name for them, says so from a `kill` hook:

```perl
HLZ::on(kill => sub {
    my ($e) = @_;
    # a kill the daemon does not count: "got 3 training points for killing" where it would tell "got 0 points"
    HLZ::kill_points(3, 'training points') if $e->{victim}{is_bot} && !$e->{killer}{is_bot};
});
```

- `HLZ::kill_points(points, name)`: the points of the plugin, for a kill the daemon does **not** count. They are
  told in the place of `0 points` and its reason. A kill it counts is told with its own points, whatever the plugin
  said.
- `HLZ::kill_points(points, name, victim_points)`: the same, with what the kill does to the points of the victim
  when it is not just the opposite. `HLZ::kill_points(0, 'training points', -2)` is told as
  `got 0 training points [-2] for killing`, the way the daemon tells its own.
- `HLZ::kill_points(undef, name)`: a name for the points of the daemon, for a kill it **does** count:
  `got 5 match points for killing`. A kill it does not count stays `0 points`.
- Only what the players read changes: the ranking counts what it counted.
- It does something from a `kill` hook only, for the kill of that hook. When several plugins call it, the last one
  is told. The name: letters, digits, spaces, `_` and `-`, 32 at most.
- A daemon older than this function does not have it: `HLZ::on(kill => \&code) if defined &HLZ::kill_points;`.

A plugin with a score of its own, the same for every player (a match, a duel), tells the kills in that score:

```perl
HLZ::on(kill => sub {
    my ($e) = @_;
    my $k = my_player($e->{killer}) or return;    # your players, with their score
    my $v = my_player($e->{victim}) or return;
    $k->{score}++;
    HLZ::kill_score(1, 'match point', $k->{score}, $v->{score});    # "Ann (23) got 1 match point for killing Bob (2)"
});
```

- `HLZ::kill_score(points, name, killer_score, victim_score)`: the two read the score of the plugin after the kill
  where they would read their points of the ranking, and the points the kill is worth in it.
- For every kill, counted by the daemon or not: the daemon counts what it counts, and only what the players read
  changes. No reason why a kill is not counted is told; the notes of `HLZ::kill_note` are, after it.
- Your plugin knows the sides of its score: don't call it for a kill of a team mate. A kill the daemon takes for a
  team kill is told as one, as always.
- From a `kill` hook only, for the kill of that hook. With `HLZ::kill_points` on the same kill, the last one said is
  told. A daemon older than this function does not have it: `if defined &HLZ::kill_score`.

A plugin that keeps something of its own next to the points of the daemon (a rating, a streak) adds it to the line
of the kills that count:

```perl
HLZ::on(kill => sub {
    my ($e) = @_;
    HLZ::kill_note(sprintf("ELO %+d", my_change($e->{killer}, $e->{victim})));    # "... for killing Bob (995) (ELO +12)"
});
HLZ::on(kill_counted => sub {
    my ($e) = @_;
    my_count($e->{killer}, $e->{victim});    # fired for the kills the daemon counted only
});
```

- `HLZ::kill_note(text)`: told after the points of the daemon, which are told and counted as always:
  `Ann (1,005) got 5 points for killing Bob (995) (ELO +12)`.
- It is for a kill the daemon **does** count. A kill it does not count has its reason or the points of a plugin, and
  no note. So say it in `kill`, and count it in `kill_counted`.
- From a `kill` hook only, for the kill of that hook. Several plugins: their notes follow each other,
  `(ELO +12, streak 5)`, 48 characters in all. The text: letters, digits, spaces and `+ - _ . , : /`, 32 at most.
- A daemon older than this function does not have it: `if defined &HLZ::kill_note`.

### Showing a text

```perl
HLZ::show($e->{server}, 'chat', "{green}Double points{default} this weekend on {gold}$e->{server}{name}");
HLZ::show($e->{player}, 'center', "Welcome back, $e->{player}{name}!<br>You were missed.");
```

`HLZ::show(server or player, where, text[, seconds])` shows a text to everybody on a server (not the bots) or to one
player, where the game plugin of the server can show it:

| `where` | |
|---|---|
| `chat` | The chat, with colours. |
| `center` | The middle of the screen. For one player: his hint box. |
| `hint` | The hint box. |
| `menu` | A menu that stays, `seconds` long (10 without). |

- A game plugin that cannot show it there, and a server without a game plugin, show it in the chat. It returns where
  the text was shown (`chat`, `center`, `hint`, `menu`), `""` when there was nobody to show it to.
- `HLZ::can_show(server or player, where)` says beforehand whether it is shown there. For a text you say in the chat
  anyway: `HLZ::show($server, 'menu', $text, 15) if HLZ::can_show($server, 'menu');`
- `<br>` starts a new line: a new line of chat, of the menu, and of the middle of the screen in Counter-Strike 2; a
  space elsewhere.
- **Colours** are a word in braces, and what follows has that colour until the next one: `{default}` `{team}` (the
  colour of the team of who reads it) `{white}` `{grey}` `{silver}` `{bluegrey}` `{red}` `{darkred}` `{lightred}`
  `{orange}` `{yellow}` `{lightyellow}` `{gold}` `{green}` `{lime}` `{olive}` `{blue}` `{lightblue}` `{darkblue}`
  `{purple}` `{lightpurple}` `{magenta}`. They are for the chat, and are taken out elsewhere. Each game writes them
  its own way, which the daemon knows from the settings of the server:

  | The game | What it shows |
  |---|---|
  | Counter-Strike 2, Global Offensive | Its own 16 colours: yellow is gold there, silver and bluegrey are grey. |
  | Counter-Strike: Source, Team Fortress 2, Day of Defeat: Source, Half-Life 2 Deathmatch (SourceMod) | All of them. |
  | The other Source games with colours (SourceMod), Counter-Strike 1.6 (AMX Mod X) | `{default}`, `{team}`, and one colour for all the others: the one the daemon writes its own messages with. `{olive}` too in Source. |
  | Fortress Forever | `{default}`, and red, blue, yellow or green for the others. |
  | A server without a game plugin that shows colours | None: the words are taken out. |

- `HLZ::colors(server, text)` gives the text with its colours written that way, for `HLZ::say()` and `HLZ::tell()`,
  which send a text as it is. Braces around another word (`{name}`) are left alone. `HLZ::colors(undef, text)` takes
  the colours out.
- A daemon older than these functions does not have them: `if defined &HLZ::show`.

### The pings

A player has his ping in his field `ping`, but the daemon asks the game server for it now and then only. A plugin
that needs the pings of now asks for them:

```perl
HLZ::pings($server => sub {
    my ($server) = @_;
    HLZ::log("$_->{name}: $_->{ping} ms") foreach grep { !$_->{is_bot} } HLZ::players($server);
});
```

- The daemon does not wait for the game server: your code is called when it answered, and each player has the ping
  it said by then (the one he had before when it did not say).
- It returns 1 when it asked. 0 when it did not, and your code is not called: while a log is imported, and for a
  server the daemon cannot send commands to.
- Not more often than you need them: every 20 seconds is plenty.

### Asking a game server

`HLZ::rcon()` sends a command and does not look at what the game server answers. When a plugin needs the answer
(the value of a cvar, the next map), it asks, and its code is called when the game server answered:

```perl
HLZ::ask($server, 'sm_nextmap' => sub {
    my ($server, $answer) = @_;
    return unless defined $answer;    # (it did not answer)
    HLZ::log("next map on $server->{name}: $1") if $answer =~ /"sm_nextmap" = "([^"]*)"/;
});
```

- **Several commands: give them all to one `HLZ::rcon()`**, each as its own argument:
  `HLZ::rcon($server, 'bot_quota_mode normal', 'bot_quota 5')`. A Source or Counter-Strike 2 server gets them in one
  packet, a GoldSrc server one after the other, and the daemon waits for none of them.
- **A `;` is taken out of a command**, in `HLZ::rcon()` and `HLZ::ask()` alike: `"bot_quota_mode normal; bot_quota 5"`
  as one text reaches the game server as one broken command. From a text an admin typed:
  `HLZ::rcon($server, split /\s*;\s*/, $text)`.
- **Without code, `HLZ::ask()` gives a promise** of the answer (a `Mojo::Promise`), to chain and to gather:

  ```perl
  HLZ::ask($server, 'bot_quota')->then(sub {
      my ($answer) = @_;                  # undef: it did not answer, or could not be asked
      HLZ::log("bots: $1") if defined $answer && $answer =~ /"bot_quota" = "(\d+)"/;
  });

  # two answers, when both are there
  HLZ::Promise->all(map { HLZ::ask($server, $_) } qw(mp_timelimit mp_maxrounds))->then(sub {
      my ($time, $rounds) = map { $_->[0] } @_;
  });
  ```

  It is never rejected: no answer is `undef`. What you give to `then()`, `catch()` and `finally()` runs like a hook:
  as your plugin, with a `die` caught and printed under its name (the chain then goes on with nothing).
- **Nothing is sent** to a server without an Rcon password in HLstatsZ, or while the option Rcon is off: `HLZ::rcon()`
  then does nothing, without an error. `HLZ::ask()` tells (it returns 0).
- The daemon does not wait for the game server: it goes on with its log lines meanwhile.
- The answer is the text the game server wrote, as it wrote it. `undef` when it wrote none in time.
- It returns 1 when it asked. 0 when it did not, and your code is not called: while a log is imported, and for a
  server the daemon cannot send commands to.
- A daemon older than this function does not have it: `if defined &HLZ::ask`.

### Asking the web

A plugin can ask a web address (the Web API of Steam, a service of your own) for something. The daemon does not
wait for the answer: it goes on with its log lines, and your code is called when the answer came, or did not.

```perl
my ($addr, $steamid) = ($e->{addr}, $e->{player}{uniqueid});
HLZ::http_get("https://api.example.com/player/" . HLZ::steamid64($e->{player}) => sub {
    my ($res) = @_;
    return HLZ::log("no answer: $res->{error}") unless $res->{ok};
    my $data   = HLZ::json_decode($res->{body}) or return;
    my $player = HLZ::player(HLZ::server($addr), $steamid) or return;    # he may be gone by now
    HLZ::tell($player, "Welcome back, level $data->{level}") if $data->{level};
});
```

Your code gets one hash reference:

| | |
|---|---|
| `ok` | 1 for a good answer (HTTP 200 to 299). |
| `status` | The HTTP status: 200, 403, 429... 0 when there was no answer at all. |
| `body` | What was answered, `""` when nothing was. `HLZ::json_decode()` makes its data when it is JSON. |
| `error` | Why there is no good answer: `Connect timeout`, `403 Forbidden`... `""` when `ok`. |

- **It is called once, later**: a moment later or seconds later. The player the question was about may have left:
  keep the address of his server and his Steam ID, and look him up again, as above.
- **How long the answer is waited for**: 10 seconds, or what you give as a third argument (60 at most):
  `HLZ::http_get($url => \&code, 5)`. No answer by then is an error like another.
- **It returns 1 when it asked**, and your code will be called. 0 when it did not, and your code will not be: while
  a log is imported, for an address that is not `http://` or `https://`, and while the plugin is waiting for 20
  answers already. A plugin with many questions asks them one after the other: a web service that is asked too fast
  stops answering.
- **`https://` needs the Perl module IO::Socket::SSL.** An HLstatsZ installed the way [INSTALL.md](../../INSTALL.md)
  says has it: it comes with Strawberry Perl, and with the GeoIP2 module on Linux (otherwise, on Debian and Ubuntu:
  `apt install libio-socket-ssl-perl`). `HLZ::can_https()` tells; without it your code gets the error and nothing is
  sent. The certificate of the other side is checked.
- **The address is never printed** by the daemon: it often holds a key. Do not print it either.
- **One thing the daemon does wait for**: the system looking up the name of the host, a few milliseconds each time a
  connection is made. (Mojolicious does that without waiting too when the Perl module Net::DNS::Native is
  installed.)
- An answer bigger than 2 MB is an error. A redirection is followed, twice at most.
- A daemon older than these functions does not have them: `if defined &HLZ::http_get`.

### Taking a player off a server

```perl
HLZ::tell($player, "This server is for members of the group. You will be disconnected in 20 seconds.");
my ($addr, $steamid) = ($e->{addr}, $player->{uniqueid});
HLZ::after(20 => sub {
    my $player = HLZ::player(HLZ::server($addr), $steamid) or return;    # he left by himself
    HLZ::kick($player, "This server is for members of the group");
});
```

- `HLZ::kick(player, reason)` tells the game server to disconnect the player; he reads the reason as he goes. The
  reason is one line of 120 characters at most, without `"` and `;`.
- A player reads the reason of a kick for a moment only, and not in every game. So tell him first, in chat, and
  kick some seconds later.
- Not a bot. It returns 1 when the game server was told to, and it is printed in the output of the daemon under
  the name of the plugin: `PLUGIN: Advertisement: kicked Ann (This server needs 100 hours of ...)`.
- A daemon older than this function does not have it: `if defined &HLZ::kick`.

### Awards

Every day `hlstats-awards.pl` gives each award of a game to the player who did the most of something the day before,
and the players keep them (their page, the ribbons). A plugin has three ways in.

**Something a player does, counted each day.** Write it as an action of his:

```perl
# The MVP of a map: the award KAST MVP goes each day to the player who was MVP most often
HLZ::player_action($player, 'kast_mvp', name => 'KAST MVP', award => 'KAST MVP', verb => 'MVPs');
```

- It is written the way the daemon writes an action of the log (`hlstats_Events_PlayerActions`): it is with his
  actions on his page and on the pages of the actions, and the award counts it like any Plyr Action award.
- The first time in a game, the action is added to the actions of the game (Game Settings > Actions), and with
  `award => ...` the award to its Plyr Action Awards. They are the admin's then: he renames them or takes them off,
  and they are not added again.
- `code`: lower-case letters, digits and `_`, 64 at most, the same in every game. Not a bot.
- A player who left: `HLZ::player_action($server, $playerid, 'kast_mvp', ...)`.
- It gives no points: give yours with `HLZ::give_points()` and pass them, `points => 5`, to be written with it. The
  reward an admin sets on the action is not given.
- Its time is the one of the line being handled: while a log is imported, the one written in it.
- Until a player did it in a game, the award is not there: not on the Daily Awards of the game, not in its Plyr
  Action Awards. For it to be there from the start, with no winner yet, add the action before, with the same code and
  options: `HLZ::add_action('css', 'kast_mvp', name => 'KAST MVP', award => 'KAST MVP', verb => 'MVPs')`. It is added
  the same way, once: an action the game has is not touched, and its award is not added again. A game of the database
  (`hlstats_Games`); it returns 1 when the game has the action. KAST adds it to each game it is counted on.

**Something your tables count, the best of each day.** Give `hlstats-awards.pl` your queries, and it gives the award
each day with the others:

```perl
# KAST Assists: the most assists of the day, and since the start
HLZ::daily_award($game, 'kast_assists', name => 'KAST Assists', verb => 'assists',
    day   => "SELECT playerId, SUM(assists) AS n FROM hlstats_Kast_Daily
              WHERE game = :game AND day BETWEEN :first AND :last GROUP BY playerId ORDER BY n DESC LIMIT 10",
    total => "SELECT playerId, assists AS n FROM hlstats_Kast_Players WHERE game = :game ORDER BY n DESC LIMIT 10");
```

- `day`: the players of a day, the best first, with their count. `:game` is the code of the game, `:first` and
  `:last` the days counted (`2026-12-02`: yesterday, or the last days of `hlstats-awards.pl --numdays`). The first
  player it lists who is on the rankings of the game (not hidden, seen on a server), with a count above 0, gets the
  award of that day: on the Daily Awards page, with his awards, in the ribbons that count it. The count is rounded to
  a whole number: `92 ADR`.
- `total`: the same since the start, with `:game`: who leads on the Global Awards page. Without it, nobody does.
- A query is one `SELECT` that reads: no `;`, no `?`. The same in every game (`:game` says which). The daemon keeps
  them with the settings of the plugin (`award.kast_assists.day`, `award.kast_assists.total`), where
  `hlstats-awards.pl` reads them: it runs them while the plugin is switched on (Manage Plugins). A query that fails
  there is printed, and nobody gets the award that day: run `hlstats-awards.pl --awards` to see yours at work. Given
  again with other queries (a setting of yours changed), the new ones are kept.
- The first time in a game, the award is added to it, of its own kind (`awardType` `D`), with its `name` and `verb`
  (what the count is). The admin renames it or takes it off in Game Settings > Plugin Awards; one he took off is added
  again when HLstatsZ starts again. Give your plugin a setting for each, and when it is off,
  `HLZ::daily_award_off('kast_assists')`: nobody gets it any more, in any game. It stays on the award pages with the
  days it was won, as long as the admin leaves it there.
- Call it for each game it is for, whenever your plugin reads its settings: it writes nothing when nothing changed. A
  game of the database (`hlstats_Games`); it returns 1 when the game has the award. `code`: lower-case letters, digits
  and `_`, 48 at most. KAST counts four this way: KAST Assists, KAST ADR, KAST % and KAST Trades.

**Something the plugin decides.** A season is over, a tournament has a winner: the plugin gives the award itself.

```perl
# Season 3 is over: its first holds ELO Gold, with his ELO
HLZ::give_award('cs2', 'elo_1', [[$playerid, 2150]], name => 'ELO Gold', verb => 'ELO', time => $end - 1);
```

- `[playerid, count]` for each winner: it goes with his awards for the day of `time` (now by default), `2150 ELO`.
  The first one holds it on the Global Awards page until the plugin gives it again. No winner, `[]`: nobody holds it
  any more.
- Given again for the same day, the winners of that day are the ones of the last call: give it again without harm
  (when your plugin starts, in case it stopped before).
- These awards are of their own kind (`awardType` `Z`): `hlstats-awards.pl` leaves them alone, the Daily Awards do not
  show them, and the admin renames them or takes them off in Game Settings > Plugin Awards. One he took off comes
  back the next time it is given: give your plugin a setting to stop giving it. Ribbons can count them like any award.
- Until it is first given in a game, the award is not there: not on its Global Awards page, not in its Plugin Awards.
  For it to be there from the start, with nobody holding it yet, add it before, with the same code and options:
  `HLZ::add_award('cs2', 'elo_1', name => 'ELO Gold', verb => 'ELO')`. An award the game has is not touched. One the
  admin took off is added again, as `HLZ::give_award` adds it again: the setting that stops your plugin giving its
  awards stops adding them too. A game of the database (`hlstats_Games`); it returns 1 when the game has the award.
  ELO adds its three to each game of a rated server.

**Ribbons** go to the players who won an award so many times (Bronze AK47: the award of the AK47 won 5 times). Add
those of your awards:

```perl
# KAST MVP won 5, 10 and 25 times
HLZ::add_ribbon($game, 'kast_mvp', 5,  name => 'Bronze KAST MVP');
HLZ::add_ribbon($game, 'kast_mvp', 10, name => 'Silver KAST MVP');
HLZ::add_ribbon($game, 'kast_mvp', 25, name => 'Gold KAST MVP');
```

- Each day `hlstats-awards.pl` gives it to the players who won the award of that code (`kast_mvp`) that many times:
  a daily award, the award of an action, one your plugin gives itself.
- Added once, as an award: the admin renames it, gives it another picture or takes it off (Game Settings > Ribbons);
  one he took off is added again when HLstatsZ starts again. Give your plugin a setting to stop adding them.
- `name`: 50 characters at most. `image`: its picture, `kast_mvp_5.png` by default (the code and the count). A game
  of the database; it returns 1 when the game has the ribbon (added now, or one of that award and count before).

**Pictures.** The icon of an award is a file of the same code in the folder of the plugin on the website,
`awards/kast_mvp.png`: one for every game (64×64), unless a game has its own for that award
(`hlstatsimg/games/<game>/dawards/o_kast_mvp.png`, `gawards/z_elo_1.png`: the type of the award and its code). The
picture of a ribbon is the file of its `image` in `ribbons/` there (`ribbons/kast_mvp_5.png`, 64×64), unless the game
has one of that name (`hlstatsimg/games/<game>/ribbons/`).

A daemon older than these functions does not have them: `if defined &HLZ::give_award`, `if defined &HLZ::add_action`,
`if defined &HLZ::add_award`, `if defined &HLZ::daily_award`, `if defined &HLZ::add_ribbon`.

In the SQL of `HLZ::query()` and `HLZ::execute()`, write `?` for every value and pass the values after the statement,
never inside it:

```perl
HLZ::execute("UPDATE hlstats_Hello SET headshots = headshots + ? WHERE playerId = ?", $n, $player->{playerid});

my $sth = HLZ::query("SELECT headshots FROM hlstats_Hello WHERE playerId = ?", $player->{playerid});
my ($headshots) = $sth ? $sth->fetchrow_array : ();
$sth->finish if $sth;
```

---

## Servers and players

They are the daemon's own objects. These fields are there to read:

| A server | |
|---|---|
| `id` | Its id in the database (`hlstats_Servers.serverId`). |
| `name`, `address`, `port` | Its name, IP address and port. |
| `publicaddress` | The address its players connect to (`ip:port` or a name), when the settings of the server give one. `''` otherwise. |
| `game` | The code of its game: `tf`, `css`, `cs2`, ... |
| `realgame` | The code of its real game: `css` for a server of your game `css-dm`. What tells the games apart, whatever a site named its own. |
| `map` | The map it is on. |
| `numplayers` | How many players it has, bots included. |
| `num_trackable_players` | How many of them count towards MinPlayers: in a team, and not a bot unless IgnoreBots is 0. |
| `maxplayers` | Its player slots, as the game server shows them. 0 until it is known. |
| `minplayers` | Its MinPlayers: with fewer players, nothing counts. |
| `ignore_bots` | Its IgnoreBots. `1`: what a bot does, or what is done to one, is not counted. `0`: a bot counts as a player: kills of and by bots count, and bots count towards MinPlayers. `-1` (any other value of the setting): kills of and by bots count, but bots do not count towards MinPlayers. Whatever it is, a bot is never ranked. |
| `game_type` | `1` for deathmatch: every player is on his own, and a kill of a team mate is a kill. `0` otherwise. |
| `mod` | The admin mod its game plugin runs under, as its settings say: `SOURCEMOD`, `AMXX`, `MANI`, `BEETLE`, `MINISTATS`, or `''`. |
| `hlstats_url` | The address of the website, as its settings have it (HLStatsURL). |

| A player | |
|---|---|
| `name` | His name. |
| `playerid` | His id in the database (`hlstats_Players.playerId`). |
| `uniqueid` | His Steam ID as the daemon keeps it: `1:234` for `STEAM_0:1:234`. A bot: `BOT:...`. |
| `plain_uniqueid` | His Steam ID as the game server writes it. |
| `userid` | His number on the game server. |
| `team`, `role` | His team and his role (class). |
| `is_bot` | 1 for a bot. |
| `skill` | His ranking points. |
| `total_kills` | His kills since his first day. |
| `session_start_pos` | His rank when he connected. 0 or less: he had none. |
| `flag` | The code of his country (`FR`, `US`), `''` while it is not known. |
| `ping` | His ping in milliseconds, as the game server last said it: see [The pings](#the-pings). |
| `session_kills`, `session_deaths`, `session_headshots`, `session_skill` | Since he connected. |
| `map_kills`, `map_deaths`, `map_headshots` | On this map. |

A server keeps the name it has in the database, or takes the name of its game server (UpdateHostname in its
settings). A plugin that has the game server renamed for a time, as a match that names it after itself, keeps the
name of the server meanwhile: `HLZ::keep_name($server)`, then `HLZ::keep_name($server, 0)`. Each plugin for itself,
and a game server the daemon lets go of comes back with nothing kept: ask again at `server_up`.

A plugin runs inside the daemon, so it can read and call the rest of it as well (its other fields, its functions,
its globals). The rest is not part of the plugin API: it can change from one release of HLstatsZ to the next. The
plugins that come with HLstatsZ use the API alone.

---

## Your own tables

A plugin that keeps something makes its tables itself, when it is loaded: nothing to run by hand, nothing to add
to the website. `HLZ::db_update()` takes numbered steps; each one is run once, in order, and the database
remembers which step the plugin is at.

```perl
HLZ::plugin(name => 'Training', version => '1.1.0', api => 1);

HLZ::db_update(
    1 => sub {    # the first release
        HLZ::execute("
            CREATE TABLE IF NOT EXISTS `hlstats_Training_Sessions` (
              `sessionId` int(10) unsigned NOT NULL auto_increment,
              `playerId` int(10) unsigned NOT NULL default '0',
              `level` tinyint(3) unsigned NOT NULL default '0',
              `kills` int(10) unsigned NOT NULL default '0',
              `endedAt` int(10) unsigned NOT NULL default '0',
              PRIMARY KEY  (`sessionId`),
              KEY `playerId` (`playerId`,`endedAt`)
            ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci
        ");
    },
    2 => sub {    # release 1.1.0 keeps the accuracy too
        HLZ::execute("ALTER TABLE hlstats_Training_Sessions ADD COLUMN `accuracy` tinyint(3) unsigned NOT NULL default '0'")
            unless HLZ::has_column('hlstats_Training_Sessions', 'accuracy');
    },
);
```

- **Put it right after `HLZ::plugin()`**, before the hooks: the tables are there when the first line comes in.
- **A new release that needs a change adds a step**; the steps already there are never edited. A database that is
  at step 1 runs step 2; a new one runs 1 then 2.
- **A statement that fails stops the update**: the plugin is not loaded, and the daemon prints why
  (`Training.plib is not loaded: its database update stopped at step 2: ...`). The rest of the daemon runs as usual.
  The step is run again at the next start, so write it to run twice without harm: `CREATE TABLE IF NOT EXISTS`,
  `HLZ::has_column()` before `ADD COLUMN`, `INSERT IGNORE`.
- **Name your tables `hlstats_<YourPlugin>_...`** and write in those only: the tables of HLstatsZ are read, never
  written (the points of a player go through `HLZ::give_points()`).
- **The database user of the daemon** (`DBUsername` in `hlstats.conf`) must be allowed to create and alter tables,
  as it is in a standard install.
- Where each plugin is at is on its line of the table `hlstats_Plugins` (`dbversion`, `version`), which HLstatsZ
  keeps for every plugin. The website reads it too.

---

## With a side on the website

A plugin can have a page and settings on the website too: a folder in `plugins/hlstatsz/` there (its guide is
`plugins/hlstatsz/Readme.md` of the website). Both sides go by the name of that folder: the plugin's own name in
lowercase (`Training` is `training`), or what it says with `site`:

```perl
HLZ::plugin(name => 'Match', site => 'matches', version => '1.1.0', api => 1);
```

```perl
my ($on, $level);
HLZ::settings(sub {
    (my $set, $on) = @_;                   # its settings, and whether an admin switched it on
    $level = $set->{level};
    HLZ::problem($on && !$set->{key} ? 'no key: Admin > Plugins > Training on the website' : '');
});
```

- **`HLZ::settings(\&code)`** calls your code when the plugin is loaded, and again each time a setting or the
  switch changed: the daemon looks once a minute, for all the plugins together. It is the place to read the
  settings into your own variables: a hook then reads those, not the database.
- `HLZ::settings()` and `HLZ::enabled()` give the same two at any time. They read the database at each call: not
  for every kill.
- `HLZ::problem()` is shown to the admin on the card of the plugin in **Manage Plugins**, and above its settings
  when the `plugin.json` of its side there names this file (`"daemon": "Training.plib"`). That the daemon side is
  running is written by the daemon every minute, for every plugin, with its version: the card says "running", or
  when it last was.
- HLstatsZ keeps all of that in `hlstats_Plugins` and `hlstats_Plugin_Settings`, which a plugin does not write
  itself.

### Settings

What a setting is before one is saved, and what it can be, is said **once**, here, for both sides of the plugin:

```perl
HLZ::plugin(
    name     => 'Training',
    version  => '1.0.0',
    api      => 1,
    settings => {
        level    => [2, 1, 5],       # a number: what it is when nothing was saved, the least, the most
        bots     => [1, 0, 1],       # a switch is a number that is 0 or 1
        factor   => [1.5, 0.5, 4],   # not whole: one of the three is not
        greeting => 'Welcome',       # a text, and what it is when nothing was saved
        key      => '',
    },
);
```

- **`HLZ::settings()` always has them**, each between what it can be: `$set->{level}` is 2 until an admin saves
  another, 5 when he saved 9, and 2 again when what is saved is no number. No default and no bounds anywhere else
  in your code.
- **The website reads the same list.** The daemon writes it to the database when it loads the plugin, and the pages
  of the plugin use it: `pluginSetting($plugin, 'level')` is the same number, `pluginSettingInput($plugin, 'level')`
  is its field in a form (a number box from 1 to 5, a tick box for a switch) and
  `pluginSettingsSave($plugin, $_POST)` saves what the form posted, between the same bounds. So the settings of a
  plugin show on the website once its daemon side has started.
- **A setting that is not in the list** is given as it was saved, and is not there before it is: a list of servers,
  some JSON the page of the plugin keeps. Declare it as a text (`servers => ''`) to have it there always.
- A name is lowercase letters, digits and `_`. A mistake in the list (a default that is not between its bounds, a
  number without them) keeps the plugin from loading, and says which setting.

---

## Lines from your own game-server plugin

A plugin for SourceMod, AMX Mod X or CounterStrikeSharp can tell the daemon anything: it writes a line in the log
of the game server, and your daemon plugin gets it. Nothing has to be added to the daemon or to the admin panel.

Write it the way the game writes an action, and it comes in `player_action`, with its player and its properties.
With SourceMod and `loghelper.inc` (in `plugins/sourcemod/scripting/include`):

```sourcepawn
// "Alice<2><[U:1:1000]><Blue>" triggered "training_session" (level "3") (kills "12") (seconds "600")
char properties[128];
Format(properties, sizeof(properties), " (level \"%d\") (kills \"%d\") (seconds \"%d\")", level, kills, seconds);
LogPlayerEvent(client, "triggered", "training_session", false, properties);
```

```perl
HLZ::on(player_action => sub {
    my ($e) = @_;
    return unless $e->{action} eq 'training_session';
    my $p = $e->{properties};
    HLZ::execute_cached('session',
        "INSERT INTO hlstats_Training_Sessions (playerId, serverId, map, level, kills, seconds) VALUES (?, ?, ?, ?, ?, ?)",
        $e->{player}{playerid}, $e->{server}{id}, $e->{server}{map}, $p->{level}, $p->{kills}, $p->{seconds});
    HLZ::tell($e->{player}, "Training saved: $p->{kills} kills at level $p->{level}");
});
```

The daemon does not know the action `training_session`, so it gives no points for it: the hook is fired all the
same, with one player on the server or twenty. `World triggered "..."` and `Team "..." triggered "..."` come in
`world_action` and `team_action` the same way. A line of any other shape comes in `line`.

---

## Good to know

- **One thing at a time.** The daemon handles one log line at a time, and waits for your code. Keep a hook short:
  no `sleep`, no slow query for every kill. Count in memory and write from a timer, or at `shutdown`. A call that
  takes more than a second is printed. To see what your plugin costs, set `Profile 1` in hlstats.conf: the
  profiler times each hook, timer and answer of every plugin (the Plugins panel of
  `profile/hlstatsz_profile_viewer.html`).
- **A package of your own** (`package HLZ::Plugin::YourName;`) keeps your subs and variables apart from the
  daemon's and from the other plugins'. A file without a `package` line is in the daemon's own package.
- **Errors.** `die` in a hook or a timer is caught and printed: `PLUGIN: Hello: hook chat failed: ...`. A mistake
  in `HLZ::on()` or `HLZ::plugin()` (a hook that does not exist, a missing name) keeps the plugin from loading,
  and says at which line.
- **Importing a log** (`--stdin`): hooks are fired, timers are not (there is no clock), and nothing is sent to a
  game server. `time` is the time written in the line.
- **Restart to reload.** A plugin is loaded when the daemon starts, not when its configuration is reloaded.
- **Bots.** Player hooks are fired for bots too: look at `is_bot`.
