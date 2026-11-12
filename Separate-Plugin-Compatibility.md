# Overview
ServerLevels has built-in support for several plugins, allowing you to add more methods for your players to gain experience and more options to control those methods.

Every listed plugin has its own compatibility file inside the `Compat` folder which is inside the plugin folder (`plugins/ServerLevels/Compat/`). Each file is generated automatically when ServerLevels detects the other compatible plugins, so if you don't see a file for a plugin, make sure that plugin is installed and restart your server.

Just like mobs.yml and milestones.yml, every compatibility file is split up by level system first, using the same name as the system in levelsystems.yml. A level system that isn't listed in a compatibility file won't gain any exp from that plugin (with one exception for Mythic Mobs, explained below). After changing any of these files, run `/sl reload` to apply your changes.

| Plugin | What it adds |
|--------|--------------|
| Nouveau Enchanting | Exp for enchanting items |
| Mythic Mobs | Exp for killing specific Mythic Mobs |
| Project Korra | Exp for using bending abilities and damaging/killing with them |
| LuckPerms | Permission rewards in milestones.yml |
| PlaceholderAPI | Placeholders for other plugins, and placeholders in Server Levels' messages |

# Nouveau Enchanting
With NouveauEnchanting, you can now grant players experience for using the enchanting system and customize how much exp they recieve per-enchantment, per-level, and per-system. Here is an example:

```yaml
default:
  exp-gain:
    on-enchant: 0.4
  enchantments:
    sharpness:
      2: 0.6
      3: 0.8
      4: 1.0
      5: 1.2
```
`on-enchant` is the default amount of exp the player gains for every enchantment they apply. The `enchantments` section lets you override that amount for specific enchantments and enchantment levels. In the example above, applying Sharpness II gives 0.6 exp, Sharpness V gives 1.2 exp, and anything else (including Sharpness I, since it isn't listed) gives the default 0.4.

Enchantments are written using their Minecraft names, like `sharpness`, `fire_aspect`, or `silk_touch`. If you misspell an enchantment, the plugin will log a warning and skip it. Setting an enchantment level to 0 will make it use the `on-enchant` amount, just like leaving it out.

# Mythic Mobs
With MythicMobs, you can tell the plugin exactly how much exp a player should gain when they kill any of your specified mobs. Here's an example:

```yaml
default:
  on-mobkill: 0.1
  mobs:
    SkeletalKnight: 1.2
```
`on-mobkill` is the amount of exp the player gains for killing any Mythic Mob in this system, and the `mobs` section lets you set a specific amount for individual mobs. The mob names are the internal names you gave your mobs in your Mythic Mobs config files, and they are case sensitive.

Mythic Mobs are handled completely separately from mobs.yml, so a Mythic Mob based on a zombie will use the amounts in this file, not the amount for `ZOMBIE` in mobs.yml.

If a level system isn't listed in this file at all, Mythic Mobs will give that system's normal `on-mobkill` amount from levelsystems.yml. If the system **is** listed, any Mythic Mob that isn't in its `mobs` section will give the `on-mobkill` amount from this file instead, or nothing if you leave it out.

# Project Korra
With Project Korra, you can allow players to gain experience for damaging mobs, damaging players, killing mobs, killing players, and using their bending abilities. Here is an example with all of these options configured:

```yaml
default:
  exp-gain:
    bending-kill-player: 0.8
    bending-kill-mob: 0.6
    bending-damage-player: 0.04
    bending-damage-mob: 0.02
    bending-use-ability: 0.1

  abilities-use:
    EarthSmash: 1.0
    Lightning: 2.0
    AvatarState: 2.0
    Illumination: 0.0
    AirAgility: 0.0
    Tremorsense: 0.0

  abilities-kill-player:
    EarthSmash: 0.1
    Lightning: 0.4
  abilities-kill-mob:
    EarthSmash: 0.1
    Lightning: 0.4

  abilities-damage-player:
    EarthSmash: 0.1
    Lightning: 0.4
  abilities-damage-mob:
    EarthSmash: 0.1
    Lightning: 0.4

  kill-mobs:
    ENDERMAN: 0.1
    MANNEQUIN: 0.7
  damage-mobs:
    ENDERMAN: 0.1
    MANNEQUIN: 0.1
```

## exp-gain
The `exp-gain` section sets the default amount of exp for each type of action:
- `bending-use-ability`: Using any ability. This is counted when the ability goes on cooldown, so abilities without a cooldown won't give exp.
- `bending-damage-player` / `bending-damage-mob`: Damaging a player or mob with an ability.
- `bending-kill-player` / `bending-kill-mob`: Killing a player or mob with an ability.

## Per-ability exp
The `abilities-use`, `abilities-damage-player`, `abilities-damage-mob`, `abilities-kill-player`, and `abilities-kill-mob` sections let you override the default amounts for specific abilities. Ability names aren't case sensitive. Any ability that isn't listed uses the default from `exp-gain`.

Setting an ability to 0 means it gives **no** exp at all, which is useful for passive abilities like `Illumination` or `AirAgility` that would otherwise give exp constantly.

## Per-mob exp
The `kill-mobs` and `damage-mobs` sections give **extra** exp for killing or damaging specific mobs with bending. Unlike the ability sections, these are added on top of the ability exp instead of replacing it. In the example above, killing an Enderman with EarthSmash gives 0.1 (EarthSmash's kill-mob exp) + 0.1 (the Enderman's kill-mobs exp) = 0.2 exp.

Mob names use the same entity type names as mobs.yml. If you also have Mythic Mobs installed, you can use your Mythic Mobs' internal names here as well.

Keep in mind that killing a mob or player with bending **also** counts as a normal kill, so the player will also receive the `on-mobkill`/`on-playerkill` exp (or the amount from mobs.yml) from levelsystems.yml on top of the amounts in this file.

# LuckPerms
With LuckPerms installed, your milestones can give players permissions when they reach certain levels. There is no separate config file for this. Instead, you add a `permissions` list to your milestones in milestones.yml. See the [[Level-Up Rewards|Level‐Up-Rewards-(milestones.yml)]] page for details.

# PlaceholderAPI
With PlaceholderAPI installed, you can show players' levels, exp, and progress in any plugin that supports placeholders, and use placeholders from other plugins inside of Server Levels' messages and milestone commands. There is no separate config file for this either. See the [[Placeholder API Integration|Placeholder-API-Integration]] page for every placeholder and how to use them.
