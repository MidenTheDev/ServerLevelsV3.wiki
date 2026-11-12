Welcome to the ServerLevelsV3 wiki!

Server Levels lets you create your own leveling and progression systems, completely separate from Minecraft's existing exp system. You can create as many level systems as you want, and each one has its own levels, exp requirements, ways of gaining exp, and rewards.

See the Table of Contents on the right side of this page for guides on how to configure each of the plugin's config files, or use the links below.

# Pages
- [[Custom Level Systems (levelsystems.yml)|Custom-Level-Systems-(levelsystems.yml)]]: Creating your own level systems, and configuring mobs.yml and blocks.yml.
- [[Level-Up Rewards (milestones.yml)|Level‐Up-Rewards-(milestones.yml)]]: Rewarding players with commands, messages, and permissions when they reach certain levels.
- [[Separate Plugin Compatibility|Separate-Plugin-Compatibility]]: Gaining exp through other plugins like Project Korra, Nouveau Enchanting, and Mythic Mobs.
- [[Placeholder API Integration|Placeholder-API-Integration]]: Showing players' levels in other plugins, and using placeholders in Server Levels' messages.
- [[API|API]]: Using Server Levels from inside your own plugin.

# Getting Started
Server Levels requires a [Paper](https://papermc.io) server running Minecraft 26.1 or newer. To install it, just drop the jar into your server's `plugins` folder and start the server.

On the first start, the plugin will create the following files inside the `plugins/ServerLevels` folder:

| File | What it's for |
|------|---------------|
| `config.yml` | General plugin settings, like how player data is stored. See below. |
| `levelsystems.yml` | Where you create and configure your level systems. This is where most of your setup will happen. |
| `milestones.yml` | Rewards for reaching specific levels. |
| `mobs.yml` | How much exp each type of mob gives in each level system. |
| `blocks.yml` | How much exp breaking and placing each type of block gives in each level system. |
| `Compat/` | A config file for each supported plugin you have installed. These are only created when the other plugin is detected. |
| `boosters.yml` | Created once you start an exp booster. Keeps track of active and queued boosters so they survive restarts. You shouldn't need to edit it. |

The plugin ships with two example systems, `default` and `mining`, which show off how level systems are set up. Feel free to edit them, disable them, or delete them entirely once you've created your own.

After making changes to any of the config files, run `/sl reload` to load them without restarting the server.

# config.yml
The config.yml file holds the plugin's general settings:
```yaml
data-format: 'h2'

mysql:
  host: "127.0.0.1:3306"
  database: 'sldatabase'
  username: example
  password: elpmaxe

debug-mode: false

check-for-updates: true

autosave-interval: 5m

config-version: 2.1
```

## data-format
How player data is stored. There are 3 options:
- `h2` (default): Stores everything in a `database.mv.db` file inside the plugin folder. No setup required.
- `sqlite`: Stores everything in a `database.db` file inside the plugin folder. Also requires no setup.
- `mysql`: Stores everything in a MySQL database. Use this if you want to share player data between servers, or you already have a database server running. Fill in the `mysql` section with your database's address (including the port), database name, username, and password.

Changing this setting does **not** move your existing player data over to the new format, so it's best to choose one before your players start leveling up.

## check-for-updates
When set to true, the plugin will check Modrinth for a newer release when the server starts and log a message in the console if one is available.

## autosave-interval
How often player data is saved to the database. You can combine days (`d`), hours (`h`), minutes (`m`), and seconds (`s`), for example `1d5h4m2s`, `30m`, or `45s`. Player data is also always saved when a player logs off and when the server stops, so this mostly protects against progress being lost if the server crashes.

## debug-mode
Turn this on if you find a bug, try to cause the bug again, and include your logs when you report it on GitHub or Discord.

## config-version
Used by the plugin to update your config.yml when new options are added. **Don't change this.**

# Commands
All commands can be run as either `/sl` or `/ls` where noted.

| Command | Permission | Description |
|---------|------------|-------------|
| /sl **exp** [set/add/remove] [player] [amount] [system] | serverlevels.commands.[set/add/remove] | Adjusts the exp of the given player in the given system. |
| /sl **level** [set/add/remove] [player] [amount] [system] | serverlevels.commands.[set/add/remove] | Adjusts the level of the given player in the given system. |
| /sl **addSystem** [player] [system] | serverlevels.commands.addsystem | Adds the player to the specified system, if they aren't already in it. |
| /sl **removeSystem** [player] [system] | serverlevels.commands.removesystem | Removes the player from the specified system, **deleting their progress**. |
| /sl **setMultiplier** [player] [multiplier] [system] | serverlevels.commands.setMultiplier | Sets a personal exp multiplier for the player in the given system. |
| /sl **progress** [system] | serverlevels.commands.progress | Shows your progress to the next level in the given system. |
| /sl **progress** [system] [player] | serverlevels.commands.progress.other | Shows another player's progress in the given system. |
| /sl **pause** [player] [system] | serverlevels.commands.pause | Pauses the player's exp gains in a system without deleting their progress. |
| /sl **unpause** [player] [system] | serverlevels.commands.pause | Unpauses the player's exp gains in a system. |
| /sl **reload** | serverlevels.commands.reload | Reloads all of the plugin's config files and the database connection. |
| /sl OR /ls **booster** [system] **add** [multiplier] [duration] | serverlevels.commands.booster | Starts a global, temporary exp booster for the system. If one is already running, the new one is queued to start after it. |
| /sl OR /ls **booster** [system] **list** | serverlevels.commands.booster | Lists the system's active and queued boosters. |
| /sl OR /ls **booster** [system] **cancel** [position/all] | serverlevels.commands.booster | Cancels the booster at the given position in the list, or all of them. |
| /ls **create** [system] | serverlevels.commands.create | Creates a new, blank level system with the given name. |
| /ls **set** [system] [setting] [value] | serverlevels.commands.editsystem | Changes a setting of a level system without editing the configs. |
| /ls **save** [system] | serverlevels.commands.savesystem | Saves any changes made with /ls to levelsystems.yml. |

Every permission defaults to OP only, except `serverlevels.commands.progress`, which every player has by default.

## A few things to know about the commands
- **Exp set/add/remove:** `/sl exp add` is affected by multipliers and boosters, just like normally gained exp is, and works even while the player is paused. `/sl exp remove` ignores multipliers. Both will level the player up or down as needed, sending level up messages and running milestones.
- **Level set/add/remove:** Changing a player's level directly sets their exp to the minimum required for the new level. This **does not** send the level up message or run milestones for the levels in between. If you want players to receive their milestone rewards, give them exp instead.
- **Pausing:** While a player is paused, they won't gain any exp in that system from gameplay, but admins can still change their exp and level with the commands above.
- **Boosters:** Durations use the same format as `autosave-interval`, for example `/sl booster default add 2 1h30m` starts a double exp booster lasting an hour and a half. Boosters only count down while the server is online.
- **/ls set:** Changes made with `/ls set` take effect immediately, but are lost on the next reload or restart unless you run `/ls save`. The same is true for systems made with `/ls create`. The settings you can change are: `maxLevel`, `expGainMultiplier`, `baseExpRequirement`, `expRequirementMultiplier`, `scalarType`, `expOnChat`, `expOnMobKill`, `expOnPlayerKill`, `expOnBlockBreak`, `expOnBlockPlace`, `autoAddPlayers`, `useMilestones`, `showExpGain`, `expGainMessage`, `sendLevelUpMessage`, `levelUpMessage`, `broadcastBoosters`, `boosterStartMessage`, and `boosterEndMessage`. See the [[Custom Level Systems|Custom-Level-Systems-(levelsystems.yml)]] page for what each of these do.
