# Overview
ServerLevels has built-in support for several plugins, allowing you to add more methods for your players to gain experience and more options to control those methods.

Every listed plugin has its own compatibility file inside the Compats folder which is inside the plugin folder. Each file is generated automatically when ServerLevels detects the other compatible plugins.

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

# Mythic Mobs
With MythicMobs, you can tell the plugin exactly how much exp a player should gain when they kill any of your specified mobs. Here's an example:

```yaml
default:
  on-mobkill: 0.1
  mobs:
    SkeletalKnight: 1.2
```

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