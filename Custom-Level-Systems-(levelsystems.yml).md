# Overview
This section of the wiki will guide you through creating your own custom level systems using Server Levels, specifically using the levelsystems.yml file.

Here you will define how players using your system gain exp, how much exp they gain, the message the player is sent when they level up, the max level, and how exp requirements scale with level.

# Format
Here is the default level system that the plugin ships with. It uses every option available to you, and we will start by using it as a base:
```yaml
default:
  enabled: true
  send-message-on-levelup: true
  levelup-message: '<green>You leveled up! New level: %level%</green>'
  max-level: 100
  exp-gain-multiplier: 0.0
  use-milestones: true
  exp-gain:
    on-chat: 0.2
    on-mobkill: 0.4
    on-playerkill: 0.6
    on-blockbreak: 0.01
    on-blockplace: 0.01
  exp-requirements:
    base-exp-req: 8.0
    exp-req-multiplier: 1.1
    exp-scalar-type: 'EXPONENTIAL'
```
When creating our own level system, we start by choosing the name of the system. It is best to keep this internal name all lowercase, and it CANNOT contain spaces or any special characters. Letters, numbers, hyphens, and underscores are all allowed here. For the sake of example, lets create a level system called "mining" that will grant the player experience for breaking blocks in the world:

```yaml
mining:
  enabled: true
```
We start by adding the `enabled: true` line to make sure the plugin knows to load this system instead of skipping it entirely. Having disabled systems in your config can help to serve as a reference when creating new level systems.

# Sending a message on level up
When the player levels up, its good to let them know that they've leveled up. We do this by adding two sections: send-message-on-levelup and levelup-message. send-message-on-levelup tells the plugin whether or not to send a message, and levelup-message tells the plugin what the message should be:
```yaml
mining:
  enabled: true
  send-message-on-levelup: true
  levelup-message: '<green>You leveled up! New mining level: %level%</green>'
```
The levelup-message uses the MiniMessage format for colors and formatting. Click [HERE](https://www.mcgic.com/text/minimessage/) for a nice generator that should help you create the text in the proper format.

By putting %level% in the string, the message will send the new level that the player has reached instead of %level%.

You can also put %player% to include the player's name in the message.

# Setting a max level
To set a max level for the level system, you just add the max-level option to your system like so:
```yaml
mining:
  enabled: true
  send-message-on-levelup: true
  levelup-message: '<green>You leveled up! New mining level: %level%</green>'
  max-level: 20
```
The max level is stored as a 32 bit integer, and therefore cannot be set above 2.14 billion. If you do not specify a max level, it will default to 100.

# EXP Gain Multiplier
Sometimes, for example during a special event, you may want to add a multiplier for how fast players gain exp. To set such a multiplier, simply add the exp-gain-multiplier field to your system:
```yaml
mining:
  enabled: true
  send-message-on-levelup: true
  levelup-message: '<green>You leveled up! New mining level: %level%</green>'
  max-level: 20
  exp-gain-multiplier: 0.20
```
In this configuration, players will receive a 20% boost to their exp gains. Think of this field as writing a percentage as a decimal. If you want a 50% increase to all experience gained, you would set this to 0.5.

This field defaults to 0, meaning if unset all exp gains will remain exactly as specified later in the config.

# Reward players for leveling up (milestones)
If you want your system to reward players for leveling up, you have to specify that your system is using the plugin's Milestones system. To do this, simply add the use-milestones field to your system:
```yaml
mining:
  enabled: true
  send-message-on-levelup: true
  levelup-message: '<green>You leveled up! New mining level: %level%</green>'
  max-level: 20
  use-milestones: true
```
Now that this is enabled, you can switch to the milestones.yml file and add your customized rewards for each level. Details on this are in a separate, dedicated wiki page.

# Gaining EXP
Now that you have the details of your level system all set up, now you have to tell the plugin how exactly players are meant to gain experience. By default, the plugin supports 5 methods of gaining exp: using chat, killing mobs, killing players, breaking blocks, and placing blocks. Before we can add any of thes

## On Chat
If you w

# mobs.yml Configuration
Say, for example, you're creating a traditional RPG leveling system where you kill mobs to level up. In a system like this, it make no sense to have every mob you kill count for the same amount of exp. That's where the mobs.yml file comes in.

In the mobs.yml file, you can configure exactly how much exp any specific mob grants the player for every individual level system.

**For plugins that add custom mobs** you won't configure those custom enemies here. Instead, you will configure those exp gains for your custom enemies in the plugin's dedicated compatibility file (plugins/ServerLevels/compatibility/plugin-name.yml).