# Extra Anti Lag

![Paper 26.3](https://img.shields.io/badge/Paper-26.3-2563eb)
![Java 25](https://img.shields.io/badge/Java-25-f97316)
![Java + Bedrock](https://img.shields.io/badge/Java%20%2B%20Bedrock-Geyser%20%2F%20Floodgate-16a34a)
![Languages](https://img.shields.io/badge/lang-FR%20%7C%20EN-64748b)

A lightweight anti-lag plugin for Paper servers, made by **[7Core](https://7core.ch)**.
It does three things:

- **Worlds on demand**: empty Multiverse worlds are unloaded to free memory, then reloaded automatically the moment someone needs them.
- **Automatic pregeneration**: chunks are generated ahead of time while nobody is playing, so exploring (especially with elytras) no longer causes lag spikes.
- **`/lag`**: server health for everyone, and tools for admins to find what is causing lag.

🇫🇷 *Version française : [LISEZMOI.md](LISEZMOI.md)*

---

## Features

### 🌙 Worlds on demand

A Multiverse world that has been empty for **10 minutes falls asleep**: it is unloaded with `mv unload`.
It **wakes up by itself** (2–3 seconds) as soon as it is needed:

| Trigger | What happens |
|---|---|
| A player reconnects after logging out in that world | The world is loaded *before* the player spawns, so they appear exactly where they left |
| A player picks the world in [SevenMenu](#sevenmenu-integration) | The menu shows it greyed out as "asleep"; one click wakes it and starts the trip |
| A command mentions the world (`/mvtp world`, `/mv tp player world`, `/execute in …`) | Woken before the command runs, from players or the console |
| A player goes through a Nether or End portal | The matching `<world>`, `<world>_nether` or `<world>_the_end` is woken first |
| A player dies and their bed is in that world | Woken before they press "Respawn" |

Safety rules:

- The **main world, its Nether and its End never sleep** (Multiverse cannot unload the default world anyway).
- A world never sleeps while a player is in it, while it is being pregenerated, or while an online player's bed is in it.
- Worlds listed in `on-demand.never-sleep` never sleep.
- If Multiverse refuses to unload a world, the plugin waits 30 minutes before trying again.

### 🗺️ Automatic pregeneration

- Starts when **nobody has been online for 2 minutes** and generates chunks around each world's spawn: 3000 blocks by default, divided by 8 in the Nether, or the world border if it is smaller.
- Works one world at a time, in a square spiral from the centre outwards, and skips chunks that already exist.
- Sleeping worlds are woken for their pregeneration, then fall asleep again.
- **Pauses as soon as a player joins** and resumes exactly where it stopped, even after a server restart. Progress is saved in `pregen.yml`.
- **Adaptive speed**: the number of chunks generated at once grows while the server has headroom. It is halved when a tick gets too long, and no new chunk is requested while the server is struggling.
- A pregeneration started by hand (`/lag pregen start`) keeps running while players are online, with a stricter tick limit and half the speed.

### 📊 `/lag`

- **Everyone**: TPS (1, 5 and 15 min), milliseconds per tick, their own ping, and a clear status: *smooth*, *busy* or *struggling*.
- **Admins** also see:
  - memory use and worlds awake or asleep;
  - pregeneration progress (speed and time remaining);
  - the **10 heaviest chunks**, scored by entities, block entities and hoppers;
  - a one-command teleport (`/lag tp 1`) straight onto the farm causing the lag. Lines are clickable on Java; Bedrock players type the command.

### 🌍 Java and Bedrock, French and English

- Every message exists in French and English, picked from the player's game language. If [SevenMenu](#sevenmenu-integration) is installed, the language chosen in its menu is used instead.
- Bedrock players (Geyser + Floodgate) are detected and get plain commands instead of clickable text.

---

## Requirements

| | |
|---|---|
| Server | **Paper 26.3** |
| Java | **25** |
| Worlds on demand | **[Multiverse-Core](https://github.com/Multiverse/Multiverse-Core)** (without it, this feature switches itself off and `/lag` says why) |
| Optional | **SevenMenu 1.1.0+**: shows sleeping worlds in the menu |

Pregeneration and `/lag` work without any other plugin.

---

## Installation

1. Download `ExtraAntiLag-1.0.0.jar` from the [Releases](../../releases) page (or [build it](#building-from-source)).
2. Put it in your server's `plugins/` folder.
3. Restart the server.
4. The console should show:
   ```
   Mondes à la demande : actifs ; prégénération : automatique quand le serveur est vide.
   ```
5. In game, type `/lag`.

**First check:** run `/lag dormir <an empty world>` then `/lag reveiller <that world>` to confirm Multiverse loads and unloads it correctly on your server.

---

## Commands and permissions

Aliases: `/extraantilag`, `/eal`, `/antilag`.

| Command | Who | Description |
|---|---|---|
| `/lag` | everyone | Server health (admins see more) |
| `/lag chunks [world]` | admin | The 10 heaviest loaded chunks |
| `/lag tp <number>` | admin | Teleport to one of those chunks |
| `/lag mondes` (`worlds`) | admin | Worlds awake (players, chunks, entities) and asleep |
| `/lag reveiller <world>` (`wake`) | admin | Wake a sleeping world |
| `/lag dormir <world>` (`sleep`) | admin | Put an empty world to sleep now |
| `/lag pregen` | admin | Pregeneration status |
| `/lag pregen start [world] [radius]` | admin | Start or restart a world now (radius in blocks) |
| `/lag pregen pause` · `reprendre` (`resume`) | admin | Pause or resume pregeneration |
| `/lag pregen annuler [world]` (`cancel`) | admin | Cancel a world's pregeneration (generated chunks stay) |
| `/lag reload` | admin | Reload `config.yml` |

| Permission | Default | Grants |
|---|---|---|
| `extraantilag.admin` | op | All admin subcommands and the extra lines in `/lag` |

---

## Configuration

`plugins/ExtraAntiLag/config.yml` (every option is commented). Reload with `/lag reload`.

```yaml
default-language: "en"          # for players whose game is neither French nor English

on-demand:
  enabled: true
  sleep-after-minutes: 10       # minutes empty before a world falls asleep
  never-sleep: []               # e.g. worlds linked by Multiverse-Portals, or with AFK farms

pregen:
  auto: true                    # pregenerate by itself when the server is empty
  start-after-minutes: 2        # minutes with nobody online before starting
  with-players: false           # keep going (slower) when players are online
  radius: 3000                  # blocks around spawn (or the world border if smaller)
  nether-divided: true          # Nether radius = radius / 8
  max-parallel: 6               # max chunks generated at the same time (adapts to lag)
  max-mspt-empty: 45            # tick-time limit (ms) while the server is empty
  max-mspt-players: 30          # tick-time limit (ms) while players are online
  skip: []                      # worlds never to pregenerate
  # worlds:
  #   resources:
  #     radius: 5000            # radius for one specific world
```

All texts can be edited under `messages.fr` and `messages.en` (MiniMessage format).

Files created by the plugin:

| File | Content |
|---|---|
| `players.yml` | Where each player logged out, and the world of their bed (to wake the right world) |
| `pregen.yml` | Pregeneration progress of each world |

---

## Limitations

- **Multiverse-Portals** portals do not notify other plugins before teleporting. Put the worlds they connect in `on-demand.never-sleep`.
- A world with a farm that must keep running with nobody around should also go in `never-sleep`.
- Waking a world takes 2–3 seconds: that is the time Minecraft needs to load it.

---

## SevenMenu integration

With **SevenMenu 1.1.0** or later, sleeping worlds stay in the `/menu` world list, greyed out with "Asleep to keep the server light".
Clicking them (chest menu on Java, native form on Bedrock) wakes the world and starts the usual trip.
The "My bed" button also wakes the bed's world if it is asleep. Without Extra Anti Lag, SevenMenu works as before.

## API for other plugins

These public methods of `ch.sevencore.antilag.ExtraAntiLagPlugin` must be called **on the main thread**:

```java
Map<String, String> sleepingWorlds();      // sleeping worlds: name → environment (NORMAL, NETHER, THE_END)
boolean isSleeping(String world);
World wake(String world);                  // wakes and returns the world (or returns it if already loaded); null if impossible
boolean wakeBedWorld(Player player);       // wakes the world of this player's bed if it is asleep
```

Example without a compile-time dependency, as SevenMenu does it:

```java
Plugin eal = Bukkit.getPluginManager().getPlugin("ExtraAntiLag");
if (eal != null && eal.isEnabled()) {
    World w = (World) eal.getClass().getMethod("wake", String.class).invoke(eal, "resources");
}
```

---

## Building from source

Requires **Java 25**. The Gradle wrapper is included:

```bash
./gradlew build
```

The plugin is written to `build/libs/ExtraAntiLag-1.0.0.jar`.

```
src/main/java/ch/sevencore/antilag/
├── ExtraAntiLagPlugin.java   main class and public API
├── Sleep.java                worlds on demand (sleep and wake)
├── Pregen.java               pregeneration (tasks, speed, resume)
├── Spiral.java               centre-outwards spiral and speed adjustment
├── LagCommand.java           /lag and its subcommands
├── LagListener.java          login, join, quit, death, portal and command hooks
├── Lang.java, Msg.java       French / English messages (MiniMessage)
src/main/resources/
├── plugin.yml
└── config.yml
```

---

Made by **7ka1** · **[7Core](https://7core.ch)**, Swiss IT company: cloud, websites and custom Minecraft plugins.
