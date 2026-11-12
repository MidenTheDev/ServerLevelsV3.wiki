# Overview
This section of the wiki will guide you through using Server Levels from inside your own plugin. Using the API you can read and change players' levels and exp, create your own methods of gaining exp, react to players leveling up or down, create and edit level systems entirely through code, and control the plugin's exp boosters.

We'll start by getting the API loaded into your project, go over how the plugin is structured, and then go through everything you can do with it step by step. At the end of the page there is a reference listing every class and method you're likely to use.

# Loading the API
## Maven
For maven, first add the Jitpack repository to your repositories if you haven't already:
```xml
<repository>
      <id>jitpack.io</id>
      <url>https://www.jitpack.io</url>
</repository>
```
And add the following in your dependencies:
```xml
<dependency>
      <groupId>com.github.MidenTheDev</groupId>
      <artifactId>ServerLevelsV3</artifactId>
      <version>LATEST-RELEASE</version>
      <scope>provided</scope>
</dependency>
```

## Gradle
For Gradle, you first have to add the Jitpack repository in your settings.gradle file at the end of your repositories:
```gradle
	dependencyResolutionManagement {
		repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
		repositories {
			mavenCentral()
			maven { url 'https://www.jitpack.io' }
		}
	}
```
Then add the following in your dependencies:
```gradle
dependencies {
	        compileOnly 'com.github.MidenTheDev:ServerLevelsV3:LATEST-RELEASE'
	}
```
In both cases, replace `LATEST-RELEASE` with the tag of the release you want to build against, for example `1.1.0`. You can find every release tag on the [Releases page](https://github.com/MidenTheDev/ServerLevelsV3/releases).

Make sure to use the `provided` (Maven) or `compileOnly` (Gradle) scope. Server Levels will already be installed on the server, so you should never shade it into your own plugin.

## Declaring the dependency
Server Levels is a Paper plugin, so your plugin has to tell the server that it depends on Server Levels. Otherwise your plugin won't be able to see Server Levels' classes at runtime. Add the following to your `paper-plugin.yml`:
```yaml
dependencies:
  server:
    ServerLevels:
      load: BEFORE
      required: true
      join-classpath: true
```
`load: BEFORE` makes sure Server Levels has finished starting up before your plugin does, so all of the level systems are registered by the time your `onEnable` runs. If Server Levels is only an optional feature of your plugin, set `required` to `false` and check that it's installed with `Bukkit.getPluginManager().getPlugin("ServerLevels") != null` before using any of its classes.

If your plugin still uses a regular `plugin.yml`, add `depend: [ServerLevels]` (or `softdepend`) instead.

## Getting the plugin instance
A few parts of the API (the registry, boosters, and the database) are reached through the main plugin class. You can get it like this:
```java
ServerLevels serverLevels = ServerLevels.getPlugin(ServerLevels.class);
```

# How Server Levels is structured
Before we start changing anything, it's worth knowing how the plugin's pieces fit together. Server Levels is built around four main classes:

| Class | Package | What it represents |
|-------|---------|--------------------|
| `LevelSystem` | `us.to.midensthings.serverLevels.systems` | One level system from levelsystems.yml. Holds all of its settings (max level, exp gains, exp requirements, messages) and the cache of player data for that system. |
| `LeveledPlayer` | `us.to.midensthings.serverLevels.systems` | One player's progress in **one** level system: their exp, level, personal exp multiplier, and whether they're paused. A player in 3 systems has 3 separate `LeveledPlayer` objects. |
| `LevelSystemRegistry` | `us.to.midensthings.serverLevels.data` | The list of every loaded level system, looked up by name. |
| `Registries` | `us.to.midensthings.serverLevels.data` | A small static shortcut for getting a level system by name. |

There are also a few supporting classes that you'll use less often: `PlayerCache` (the online players of a system), `BoosterManager` (temporary exp boosters), `DatabaseManager` (player data storage), and the two events, `LevelUpEvent` and `LevelDownEvent`.

## Where player data lives
When a player joins the server, Server Levels loads their data for every system they're in and stores it in each system's **player cache**. While they're online, every change you make to their `LeveledPlayer` happens in memory, and the plugin saves it to the database automatically:
- every `autosave-interval` (set in config.yml, 5 minutes by default),
- when the player logs off,
- and when the server stops.

Offline players aren't cached. When you look up an offline player you get a fresh copy loaded straight from the database, and any changes you make to it **are not saved unless you call `save()` yourself**. We'll go over this in more detail below.

## How exp works
A player's exp in Server Levels is a **running total**. It doesn't reset to 0 when they level up. Instead, each level has a total amount of exp required to reach it, and the player's level is simply the highest level whose requirement their total exp meets.

For example, with the default system (`base-exp-req: 8.0`, `exp-req-multiplier: 1.1`, `EXPONENTIAL`), level 1 requires 8 total exp, level 2 requires 16.8 total exp (8 + 8.8), level 3 requires 26.48 (8 + 8.8 + 9.68), and so on. Keep this in mind whenever you read or set exp values through the API.

# Getting a level system
The easiest way to get a level system is through the `Registries` class, using the system's name exactly as it's written in levelsystems.yml:
```java
LevelSystem mining = Registries.getLevelSystem("mining");
if (mining == null) {
    // There is no enabled level system called "mining"
}
```
This will return `null` if the system doesn't exist or is disabled, so always check for that.

If you want to go through every level system on the server, use the registry directly:
```java
for (LevelSystem system : serverLevels.getLevelSystemRegistry().getAllSystems()) {
    getLogger().info(system.getSystemName() + " has a max level of " + system.getMaxLevel());
}
```

**Don't hold on to `LevelSystem` objects for a long time.** When someone runs `/sl reload`, every level system is recreated from the config files, so a system you stored in a field would be left with the old settings. Look the system up again each time you need it. The lookup is just a map access, so it's cheap.

# Getting a player's data
Once you know which system you want, you can get a player's data in it with `LeveledPlayer.fromPlayer`:
```java
LeveledPlayer lp = LeveledPlayer.fromPlayer(player, "mining");
if (lp == null) {
    // The player isn't in the mining system (or the system doesn't exist)
    return;
}
int level = lp.getLevel();
double exp = lp.getExp();
```
You can also get it straight from the level system, which does exactly the same thing:
```java
LeveledPlayer lp = Registries.getLevelSystem("mining").getLeveledPlayer(player);
```
Both of these return `null` if the player isn't in that system, so you should always check before using the result.

## Offline players
If you only have a UUID, or the player might be offline, use `fromUuid` or `fromUuidAsync` instead:
```java
LeveledPlayer lp = LeveledPlayer.fromUuid(uuid, "mining");
```
For online players this comes straight from the cache, just like `fromPlayer`. For offline players it has to load their data from the database, and `fromUuid` **waits for the database to answer**. Calling it on the main thread for an offline player will freeze the server until the database responds, so for offline players you should use `fromUuidAsync` instead:
```java
LeveledPlayer.fromUuidAsync(uuid, "mining").thenAccept(lp -> {
    if (lp == null) {
        // Not in the system
        return;
    }
    // This runs on the database thread! Hop back to the main thread before using most of the Bukkit API
    Bukkit.getScheduler().runTask(myPlugin, () -> {
        lp.setLevel(10);
        lp.adjustExp();
        lp.save(); // Offline players aren't cached, so this is required
    });
});
```
Remember: offline players' data is a copy that the plugin doesn't keep track of. If you change it, you **must** call `save()` or the change will be lost.

# Giving and removing exp
This is the part of the API that you'll most likely use the most. There are three methods for changing a player's exp, and they each behave a little differently:

| Method | Applies multipliers & boosters | Ignored while paused | Shows the exp gain message | Triggers level ups/downs |
|--------|-------------------------------|---------------------|----------------------------|--------------------------|
| `gainExp(amount)` | Yes | Yes | Yes | Yes |
| `incrementExp(amount)` | Yes | No | Yes | Yes |
| `decrementExp(amount)` | No | No | No | Yes |

## gainExp
`gainExp` is meant for exp that the player **earned** by playing. It's what the plugin itself uses for chat, mob kills, block breaking, and all of the compatibility plugins. Use it whenever you're making your own method of gaining exp:
```java
LeveledPlayer lp = LeveledPlayer.fromPlayer(player, "fishing");
if (lp != null) {
    lp.gainExp(1.5);
}
```
The amount you pass in is multiplied by the system's `exp-gain-multiplier`, the player's personal multiplier, and any active exp booster (see [Multipliers](#multipliers) below). If the player is paused in the system, nothing happens and `gainExp` returns `false`.

## incrementExp
`incrementExp` works the same as `gainExp`, except it ignores pauses. It still applies all multipliers and boosters. This is what `/sl exp add` uses.

## decrementExp
`decrementExp` removes exp from the player. It does **not** apply any multipliers, and the player's exp will never go below 0. If the player drops below the requirement for their current level, they will level down. This is what `/sl exp remove` uses.

## Setting exp directly
If you want to set the player's exp to an exact value, use `setExp` followed by `adjustLevel`:
```java
lp.setExp(100);
lp.adjustLevel();
```
`setExp` on its own does **not** change the player's level, which is why `adjustLevel` is needed afterwards. `adjustLevel` looks at the player's exp, moves their level up or down to match, and fires all of the level up/down events, messages, and milestones along the way. This is what `/sl exp set` uses.

# Setting levels
To set a player's level directly, use `setLevel` followed by `adjustExp`:
```java
lp.setLevel(20);
lp.adjustExp();
```
`setLevel` automatically keeps the level between 0 and the system's max level. Since exp is a running total, `adjustExp` is needed to set the player's exp to the minimum amount required for their new level. Without it, the player's exp and level would no longer match, and the next time they gain exp `adjustLevel` would snap their level back to wherever their exp says it should be.

Setting a level this way **does not** fire `LevelUpEvent`/`LevelDownEvent`, send the level up message, or run milestones. If you want all of those to happen, set the exp required for the level instead and let `adjustLevel` do the rest:
```java
LevelSystem system = lp.getSystem();
// getExpRequirement(level - 1) is the total exp needed to reach that level
lp.setExp(system.getExpRequirement(20 - 1));
lp.adjustLevel(); // Fires a LevelUpEvent and runs milestones for every level gained
```

# Reading a player's progress
`LeveledPlayer` has a few methods for finding out how far along a player is:
```java
int level = lp.getLevel();                 // Current level
double exp = lp.getExp();                  // Total exp
double nextLevelExp = lp.getNextLevelExp(); // Total exp needed to reach the next level
double toNext = nextLevelExp - exp;         // Exp left until the next level
double progress = lp.getLevelProgress();    // 0.0 to 1.0, how far through the current level they are
```
`getLevelProgress` returns `1` once the player is at the max level. It's the same value used by `/sl progress` and the `%serverlevels_<system>_progress%` placeholder.

You can also check the exp requirements of a system without a player:
```java
LevelSystem system = Registries.getLevelSystem("mining");
double expForLevel5 = system.getExpRequirement(4); // Total exp needed to reach level 5
```
Note that `getExpRequirement(level)` returns the total exp needed to go from level 0 to `level + 1`, so to get the requirement for level X you pass in X - 1.

# Pausing exp gains
You can pause a player's exp gains in a system, just like `/sl pause` does. While paused, `gainExp` does nothing, but `incrementExp`, `decrementExp`, and the setters all still work, so admins can still adjust the player's progress.
```java
lp.setPaused(true);
lp.save();

if (lp.isPaused()) {
    // ...
}
```
Whether a player is paused is stored in the database, so it stays after they log off and after restarts.

# Multipliers
The amount of exp a player actually receives from `gainExp` and `incrementExp` is calculated like this:
```
exp gained = amount * (system multiplier + player multiplier) * booster multiplier
```
- The **system multiplier** is the system's `exp-gain-multiplier` from levelsystems.yml. It defaults to 0.
- The **player multiplier** is the player's personal multiplier in that system. It defaults to 1.
- The **booster multiplier** is the multiplier of the system's active exp booster, or 1 if there isn't one.

So with all of the defaults, a player gains exactly the amount you pass in. A system multiplier of 0.2 with a default player would give 1.2x exp, and a 2x booster on top of that would give 2.4x.

You can read and change a player's personal multiplier like so:
```java
double multiplier = lp.getExpMultiplier();
lp.setExpMultiplier(1.5); // This player now gains 50% more exp in this system
```
The player multiplier is stored on the player themselves (in their persistent data container), not in the database, so `setExpMultiplier` is only saved for **online** players. Setting it on an offline player's data will only last until that object is thrown away.

# Saving
For online players you usually don't have to think about saving at all, since the plugin autosaves cached players regularly and saves them when they log off. If you want a change written to the database right away (for example before something that might crash), you can save it manually:
```java
lp.save();        // Always saves
lp.saveIfDirty(); // Only saves if something changed since the last save, returns true if it saved
```
Saving never blocks: the save is queued on the plugin's database thread. All database work happens on that single thread in the order it was queued, so a save you queue will always finish before a later load of the same player.

# Adding and removing players from a level system
Players are automatically added to any system that has `auto-add-players: true` when they join. For other systems, they have to be added either with `/sl addSystem` or through the API.

There isn't a single method for this yet, so to add an **online** player to a system you do the same thing the `/sl addSystem` command does: create their record in the database, then load it into the cache.
```java
LevelSystem system = Registries.getLevelSystem("mining");
if (system.getPlayerCache().getLeveledPlayer(player.getUniqueId()) == null) {
    serverLevels.getDatabaseManager().initializePlayer(player.getUniqueId(), "mining");
    PlayerLoader.loadOnlinePlayer(player, List.of(system));
}
```
`initializePlayer` creates the player's record with 0 exp and level 0 (it does nothing if they already have one). `PlayerLoader.loadOnlinePlayer` then loads the record in the background and adds it to the cache. It must be called on the main thread. Because both of these run on the database thread in order, the load will always see the new record. The player won't show up in the cache until the load finishes, which is usually within a tick or two.

To remove a player from a system, which **deletes all of their progress in it**:
```java
system.getPlayerCache().deletePlayer(player.getUniqueId());
serverLevels.getDatabaseManager().removePlayer(player, "mining");
```
`deletePlayer` removes them from the cache *without* saving first (otherwise the autosave would just write their record back), and `removePlayer` deletes their row from the database.

# Creating your own methods of gaining exp
One of the main reasons to use the API is to add new ways for players to gain exp. All you have to do is listen to whatever event you want and call `gainExp`. Here's an example that gives players exp in a "fishing" system whenever they catch a fish:
```java
public class FishingExp implements Listener {

    @EventHandler
    public void onFish(PlayerFishEvent event) {
        if (event.getState() != PlayerFishEvent.State.CAUGHT_FISH) {
            return;
        }

        LeveledPlayer lp = LeveledPlayer.fromPlayer(event.getPlayer(), "fishing");
        if (lp == null) {
            // Player isn't in the fishing system
            return;
        }
        lp.gainExp(2.0);
    }
}
```
That's it! Because we used `gainExp`, this exp source automatically respects pauses, multipliers, and boosters, shows the exp gain message if the system has `show-exp-gain` enabled, and triggers level ups, level up messages, and milestones.

If you want to give exp in every system instead of just one, loop through all of them:
```java
for (LevelSystem system : serverLevels.getLevelSystemRegistry().getAllSystems()) {
    LeveledPlayer lp = system.getLeveledPlayer(event.getPlayer());
    if (lp != null) {
        lp.gainExp(2.0);
    }
}
```
A nice pattern is to read the amounts from your own config file, keyed by system name, the same way the built-in compatibility files work. That way server owners can choose how much exp your feature gives in each of their systems.

# Events
Server Levels has two events that you can listen to just like any other Bukkit event.

## LevelUpEvent
Fired whenever a player gains a level in any level system.
```java
@EventHandler
public void onLevelUp(LevelUpEvent event) {
    LeveledPlayer lp = event.getLeveledPlayer();
    int newLevel = event.getNewLevel();
    Player player = lp.getPlayer(); // null if the player is offline

    if (lp.getSystemName().equals("mining") && newLevel == 10 && player != null) {
        player.sendMessage(Component.text("You can now mine ancient debris!"));
    }
}
```
| Method | Returns |
|--------|---------|
| `getLeveledPlayer()` | The `LeveledPlayer` that leveled up. Use `getSystemName()` or `getSystem()` on it to find out which system. |
| `getNewLevel()` | The level the player reached with **this** level up. |

## LevelDownEvent
Fired whenever a player loses a level in any level system, for example from `/sl exp remove` or `decrementExp`. It has the same two methods as `LevelUpEvent`, where `getNewLevel()` is the level the player dropped down to.
```java
@EventHandler
public void onLevelDown(LevelDownEvent event) {
    getLogger().info(event.getLeveledPlayer().getUuid() + " dropped to level " + event.getNewLevel()
            + " in " + event.getLeveledPlayer().getSystemName());
}
```

## Things to know about the events
- **One event is fired per level.** If a player gains 3 levels at once, you'll get 3 `LevelUpEvent`s, with `getNewLevel()` returning each level in order. However, by the time your listener runs the `LeveledPlayer` will **already be at the final level**, so always use `getNewLevel()` instead of `getLeveledPlayer().getLevel()`.
- **The events always fire on the main thread**, even if the exp was gained from an async event like chat, so it's safe to use the Bukkit API inside your listeners.
- **The events can't be cancelled.** They tell you that a level change happened, they don't let you stop it.
- **They're fired by `adjustLevel()`**, which runs automatically after `gainExp`, `incrementExp`, and `decrementExp`. Using `setLevel()` directly does not fire them (see [Setting levels](#setting-levels)).
- Alongside each `LevelUpEvent`, the system's level up message is sent and its milestone for that level (if any) is run.

# Creating level systems in code
You can create entirely new level systems through the API, which is exactly what `/ls create` does. Start with `LevelSystem.createEmpty`, which creates a system with every setting at 0, `false`, or empty, and the `LINEAR` scalar type:
```java
String name = "woodcutting";

// Names can only contain letters, numbers, and underscores
if (!LevelSystemRegistry.isValidSystemName(name)) {
    return;
}

LevelSystem system = LevelSystem.createEmpty(name);
system.setMaxLevel(50);
system.setBaseExpRequirement(10);
system.setExpRequirementMultiplier(1.15);
system.setScalarType(ScalarType.EXPONENTIAL);
system.setExpOnBlockBreak(0.2);
system.setAutoAddPlayers(true);
system.setShowExpGain(true);
system.setExpGainMsg("<green>+%exp% %system% exp</green>");
system.setLevelUpMsg(true);
system.setLevelUpMsg("<green>Woodcutting level %level%!</green>");

// Create the database table first, then register the system
serverLevels.getDatabaseManager().createTable(name);
serverLevels.getLevelSystemRegistry().registerLevelSystem(system);
```
Make sure to call `createTable` **before** any players are added to the system. It's queued on the database thread, so as long as you call it first, anything you do with the system afterwards is guaranteed to find the table.

A system made this way only exists in memory. It will disappear the next time the plugin is reloaded or the server restarts, unless you save it to levelsystems.yml:
```java
system.saveToConfig();
```
`saveToConfig` writes all of the system's settings to levelsystems.yml in the background. Since you set `auto-add-players`, keep in mind that players who are already online won't be added until they rejoin or the plugin is reloaded.

You should also avoid creating a system whose name matches an existing one with different capitalisation (like `Mining` and `mining`), because some database types don't treat table names as case sensitive, so the two systems would end up sharing their player data.

# Editing level systems in code
Every setting from levelsystems.yml can be changed at runtime through the setters on `LevelSystem`. These changes take effect immediately for every player:
```java
LevelSystem mining = Registries.getLevelSystem("mining");
mining.setMaxLevel(40);
mining.setExpGainMultiplier(0.5); // Everyone gains 50% more mining exp
```
Like with created systems, these changes only last until the next reload or restart. Call `saveToConfig()` if you want to keep them. This is exactly how the `/ls set` and `/ls save` commands work.

Changing the max level or anything about the exp requirements automatically recalculates the system's exp requirement for every level. Players' levels won't change until the next time they gain or lose exp, at which point `adjustLevel` moves them to whatever level their exp now matches.

See the [LevelSystem reference](#levelsystem) at the bottom of this page for every setting you can change.

# Exp boosters
Exp boosters are temporary, global multipliers for a level system, the same ones started with `/sl booster`. Each system has its own queue of boosters. Only the first booster in the queue is active, and when it runs out, the next one starts. Boosters only count down while the server is running, and their remaining time is saved to boosters.yml, so they survive restarts.

You can control boosters through the `BoosterManager`:
```java
BoosterManager boosters = serverLevels.getBoosterManager();

// Add a 2x booster to the mining system for 1 hour
BoosterManager.AddedBooster added = boosters.addBooster("mining", 2.0, Duration.ofHours(1));
if (added.queuePosition() == 0) {
    // Started right away
} else {
    // Queued behind other boosters, starts in added.startsIn()
}

// Check the current booster
double multiplier = boosters.getMultiplier("mining");          // 1 if no booster is active
Duration remaining = boosters.getActiveRemaining("mining");    // Duration.ZERO if no booster is active

// See every booster in the queue, the active one first
for (BoosterManager.BoosterInfo info : boosters.getBoosters("mining")) {
    getLogger().info(info.multiplier() + "x, " + info.remaining() + (info.active() ? " (active)" : ""));
}

// Cancel boosters
boosters.cancelBooster("mining", 0); // Cancels the active booster, the next one starts right away
boosters.cancelAll("mining");        // Cancels every booster for the system
```
If the system has `broadcast-boosters` turned on, the start and end messages are broadcast automatically, just like when using the command.

If you want to parse durations from your own config files or commands in the same format the plugin uses (`1d5h4m2s`, `30m`, `45s`), you can use the `DurationParser` utility:
```java
Duration duration = DurationParser.parse("1h30m"); // null if the text isn't a valid duration
String text = DurationParser.format(duration);     // "1h 30m"
```

# Threading
Most of the API is meant to be used from the main server thread. Here's a quick summary of what's safe where:
- `LeveledPlayer` methods like `gainExp`, `setLevel`, and `adjustLevel` should be called on the main thread. If you do call them from another thread, the level up/down events and milestones are still moved to the main thread for you, but the player's data itself isn't protected against two threads changing it at the same time.
- `LeveledPlayer.fromUuid` and `DatabaseManager.getLeveledPlayer` block until the database answers when the player is offline. Don't call them on the main thread for offline players, use the async versions.
- Futures returned by `fromUuidAsync` and `getLeveledPlayerAsync` complete on the database thread. Use the Bukkit scheduler to get back to the main thread before using the Bukkit API.
- `save()`, `saveIfDirty()`, and the `DatabaseManager` methods that change data are always queued on the database thread, so they never block.
- The `BoosterManager` is safe to use from any thread.

# Class Reference
This is a list of the public methods you're likely to use from each class. Methods marked with `@ApiStatus.Internal` in the source are used by the plugin itself and may change between versions without warning.

## LeveledPlayer
`us.to.midensthings.serverLevels.systems.LeveledPlayer`

One player's data in one level system.

| Method | Description |
|--------|-------------|
| `static fromPlayer(Player, String system)` | Gets an online player's data. `null` if they aren't in the system or the system doesn't exist. |
| `static fromUuid(UUID, String system)` | Gets the player's data, online or offline. Blocks for offline players. |
| `static fromUuidAsync(UUID, String system)` | Gets the player's data without blocking. Returns a `CompletableFuture<LeveledPlayer>`. |
| `getSystemName()` / `getSystem()` | The name of the system this data belongs to, or the `LevelSystem` itself. |
| `getUuid()` / `getPlayer()` | The player's UUID, or the online `Player` (`null` if offline). |
| `getLevel()` / `setLevel(int)` | The player's level. `setLevel` is clamped between 0 and the max level and doesn't change exp. |
| `getExp()` / `setExp(double)` | The player's total exp. `setExp` doesn't change their level. |
| `gainExp(double)` | Gives exp earned through gameplay. Applies multipliers and boosters, does nothing while paused. Returns whether the exp was given. |
| `incrementExp(double)` | Gives exp, ignoring pauses. Applies multipliers and boosters. |
| `decrementExp(double)` | Removes exp without multipliers. Never goes below 0. |
| `adjustLevel()` | Moves the player's level to match their exp, firing events, level up messages, and milestones. |
| `adjustExp()` | Sets the player's exp to the minimum required for their current level. |
| `getNextLevelExp()` | The total exp needed to reach the next level. |
| `getLevelProgress()` | How far through the current level the player is, from 0 to 1. |
| `getExpMultiplier()` / `setExpMultiplier(double)` | The player's personal exp multiplier (default 1). Only saved for online players. |
| `isPaused()` / `setPaused(boolean)` | Whether the player's exp gains from gameplay are paused. |
| `save()` | Queues a save to the database. |
| `saveIfDirty()` | Saves only if something changed since the last save. Returns whether it saved. |
| `isDirty()` | Whether anything changed since the last save. |

## LevelSystem
`us.to.midensthings.serverLevels.systems.LevelSystem`

One level system and all of its settings. Every setter only changes the system in memory until `saveToConfig()` is called.

| Method | levelsystems.yml option |
|--------|--------------------|
| `getSystemName()` | The system's name |
| `getMaxLevel()` / `setMaxLevel(int)` | `max-level` |
| `getExpGainMultiplier()` / `setExpGainMultiplier(double)` | `exp-gain-multiplier` |
| `sendsMsgOnLevelup()` / `setLevelUpMsg(boolean)` | `send-message-on-levelup` |
| `getLevelUpMsg()` / `setLevelUpMsg(String)` | `levelup-message` |
| `showExpGain()` / `setShowExpGain(boolean)` | `show-exp-gain` |
| `getExpGainMsg()` / `setExpGainMsg(String)` | `exp-gain-message` |
| `doAutoAddPlayers()` / `setAutoAddPlayers(boolean)` | `auto-add-players` |
| `usingMilestones()` / `setUsingMilestones(boolean)` | `use-milestones` |
| `broadcastsBoosters()` / `setBroadcastBoosters(boolean)` | `broadcast-boosters` |
| `getBoosterStartMsg()` / `setBoosterStartMsg(String)` | `booster-start-message` |
| `getBoosterEndMsg()` / `setBoosterEndMsg(String)` | `booster-end-message` |
| `getExpOnChat()` / `setExpOnChat(double)` | `exp-gain.on-chat` |
| `getDefaultExpOnMobKill()` / `setDefaultExpOnMobKill(double)` | `exp-gain.on-mobkill` |
| `getExpOnPlayerKill()` / `setExpOnPlayerKill(double)` | `exp-gain.on-playerkill` |
| `getExpOnBlockBreak()` / `setExpOnBlockBreak(double)` | `exp-gain.on-blockbreak` |
| `getExpOnBlockPlace()` / `setExpOnBlockPlace(double)` | `exp-gain.on-blockplace` |
| `getBaseExpRequirement()` / `setBaseExpRequirement(double)` | `exp-requirements.base-exp-req` |
| `getExpRequirementMultiplier()` / `setExpRequirementMultiplier(double)` | `exp-requirements.exp-req-multiplier` |
| `getScalarType()` / `setScalarType(ScalarType)` | `exp-requirements.exp-scalar-type` |

Other methods:

| Method | Description |
|--------|-------------|
| `static createEmpty(String name)` | Creates a new, unregistered system with every setting at its zero value. |
| `saveToConfig()` | Writes the system's settings to levelsystems.yml in the background. |
| `getExpRequirement(int level)` | The total exp needed to go from level 0 to `level + 1`. |
| `getMobKillExp(EntityType)` | The exp for killing that mob, from mobs.yml, or the system's default. |
| `getBlockBreakExp(Material, boolean silkTouch)` | The exp for breaking that block, from blocks.yml, or the system's default. |
| `getBlockPlaceExp(Material)` | The exp for placing that block, from blocks.yml, or the system's default. |
| `getMilestones()` | The levels that have milestones in milestones.yml. |
| `runMilestone(int level, Player)` | Runs the milestone for that level for the player, if there is one. Must be called on the main thread. |
| `sendLevelupMessage(Player, int level)` | Sends the player the system's level up message for that level, if it's enabled. |
| `getLeveledPlayer(Player)` | Same as `LeveledPlayer.fromPlayer(player, systemName)`. |
| `getPlayerCache()` | The system's `PlayerCache`. |

## ScalarType
`us.to.midensthings.serverLevels.systems.ScalarType`

How exp requirements increase per level. `LINEAR` and `EXPONENTIAL` work as described on the [[Custom Level Systems|Custom-Level-Systems-(levelsystems.yml)]] page. There is also a `SQRT` value, but it isn't finished yet and currently works like `EXPONENTIAL`, so don't rely on it.

## Registries
`us.to.midensthings.serverLevels.data.Registries`

| Method | Description |
|--------|-------------|
| `static getLevelSystem(String name)` | Gets a loaded level system by name, or `null`. |

## LevelSystemRegistry
`us.to.midensthings.serverLevels.data.LevelSystemRegistry`, from `serverLevels.getLevelSystemRegistry()`

| Method | Description |
|--------|-------------|
| `getLevelSystem(String name)` | Gets a loaded level system by name, or `null`. |
| `getAllSystems()` | Every loaded level system. |
| `registerLevelSystem(LevelSystem)` | Registers a system you created, like one from `LevelSystem.createEmpty`. |
| `registerLevelSystem(String name)` | Creates and registers a system by reading its settings from levelsystems.yml. |
| `static isValidSystemName(String)` | Whether the name only contains letters, numbers, and underscores. |

The registry is replaced with a new one every time the plugin reloads, so always get it through `serverLevels.getLevelSystemRegistry()` instead of storing it.

## PlayerCache
`us.to.midensthings.serverLevels.data.PlayerCache`, from `levelSystem.getPlayerCache()`

Holds the data of every online player in one level system.

| Method | Description |
|--------|-------------|
| `getLeveledPlayer(UUID)` | The cached player, or `null` if they aren't cached (offline, or not in the system). Never touches the database. |
| `saveAllPlayers()` | Saves every cached player whose data changed. Returns how many were saved. |
| `unloadPlayer(UUID)` / `unloadPlayer(Player)` | Saves the player if needed, then removes them from the cache. |
| `deletePlayer(UUID)` | Removes the player from the cache **without** saving. |

## BoosterManager
`us.to.midensthings.serverLevels.data.BoosterManager`, from `serverLevels.getBoosterManager()`

| Method | Description |
|--------|-------------|
| `addBooster(String system, double multiplier, Duration)` | Adds a booster, starting it right away if none is active. Returns an `AddedBooster`. |
| `getMultiplier(String system)` | The active booster's multiplier, or 1. |
| `getActiveRemaining(String system)` | How long the active booster has left, or `Duration.ZERO`. |
| `getBoosters(String system)` | Every booster for the system as a list of `BoosterInfo`, active first. |
| `cancelBooster(String system, int index)` | Cancels the booster at that position (0 is the active one). Returns the cancelled `BoosterInfo` or `null`. |
| `cancelAll(String system)` | Cancels every booster for the system. Returns how many were cancelled. |

`BoosterInfo` is a record with `multiplier()`, `remaining()`, and `active()`. `AddedBooster` is a record with `startsIn()` and `queuePosition()`.

## DatabaseManager
`us.to.midensthings.serverLevels.data.DatabaseManager`, from `serverLevels.getDatabaseManager()`

You usually don't need to use the database directly, since `LeveledPlayer` handles loading and saving for you. These are the methods that are useful from the outside:

| Method | Description |
|--------|-------------|
| `getLeveledPlayer(UUID, String system)` | Loads the player's data straight from the database. Blocks. Prefer `LeveledPlayer.fromUuid`. |
| `getLeveledPlayerAsync(UUID, String system)` | Same, without blocking. Prefer `LeveledPlayer.fromUuidAsync`. |
| `saveLeveledPlayer(LeveledPlayer)` | Queues a save. Same as `lp.save()`. |
| `initializePlayer(UUID, String system)` | Creates the player's record in the system with 0 exp and level 0, if they don't have one. |
| `removePlayer(Player, String system)` | Deletes the player's record in the system. |
| `createTable(String system)` | Creates the database table for a new level system, if it doesn't exist. |

## LevelUpEvent / LevelDownEvent
`us.to.midensthings.serverLevels.customevents`

| Method | Description |
|--------|-------------|
| `getLeveledPlayer()` | The player's data in the system that changed. |
| `getNewLevel()` | The level reached (or dropped to) with this specific event. |

## Other utilities
| Class | Description |
|-------|-------------|
| `util.DurationParser` | `parse(String)` reads durations like `1d5h4m2s`, `format(Duration)` writes them. |
| `util.MessageFormatter` | `format(OfflinePlayer, String)` fills in PlaceholderAPI placeholders (if installed) and parses MiniMessage into a `Component`, the same way the plugin formats all of its configurable messages. |
| `ServerLevels.enabledCompats` | A list of the names of the compatible plugins that were detected, like `"ProjectKorra"` or `"PlaceholderAPI"`. |
| `ServerLevels.reloadAsync()` | Reloads the plugin the same way `/sl reload` does. Returns a `CompletableFuture` that completes when it's done. Must be called on the main thread. |
