# Overview
This section of the Wiki will guide you through setting up custom rewards for when players level-up using the milestones.yml file.

In Server Levels, a reward for reaching a specific level is called a **milestone**. Each milestone can run commands, send the player messages, and give the player permissions, and every level system has its own set of milestones.

# Enabling milestones for a level system
Before a level system will give out any rewards, it has to be told to use milestones. In levelsystems.yml, make sure your system has `use-milestones` set to true:
```yaml
mining:
  enabled: true
  use-milestones: true
  # ... the rest of your system's settings
```
If a system has `use-milestones: true` but doesn't have any milestones in milestones.yml, the plugin will log a warning when it loads to let you know.

# Format
Here is the default milestones.yml file that the plugin ships with:
```yaml
default:
  5:
    commands:
      - 'give %player% diamond 1'
    messages:
      - '<green>You''ve earned a diamond for reaching level 5!</green>'
  10:
    commands:
      - 'give %player% diamond 1'
    messages:
      - '<green>You''ve earned a diamond for reaching level 10!</green>'
  15:
    commands:
      - 'give %player% diamond 1'
    messages:
      - '<green>You''ve earned a diamond for reaching level 15!</green>'
  20:
    commands:
      - 'give %player% diamond 1'
    messages:
      - '<green>You''ve earned a diamond for reaching level 20!</green>'

mining:
  20:
    commands:
      - 'give %player% diamond_pickaxe 1'
    messages:
      - '<green>You''ve earned a Diamond Pickaxe for reaching mining level 20!</green>'
```
The file is split up by level system first, using the exact same name as the system in levelsystems.yml. Inside each system, you list the levels you want to give rewards for, and inside each level you list the rewards.

Let's create some milestones for our mining system from the [[Custom Level Systems|Custom-Level-Systems-(levelsystems.yml)]] page. We start by adding the system's name, and then the level we want to give a reward at. Let's start with level 5:
```yaml
mining:
  5:
```
The level must be a whole number, and you only need to add the levels that actually have rewards. Any levels that aren't listed simply won't give anything.

# Running commands
The most flexible type of reward is running commands. Any commands listed under `commands` will be run by the console when the player reaches that level:
```yaml
mining:
  5:
    commands:
      - 'give %player% iron_pickaxe 1'
      - 'xp add %player% 100'
```
Put `%player%` anywhere in the command and it will be replaced with the player's name. Don't include the `/` at the start of the commands.

Since the commands are run by the console, they can do anything the console can, which means you can use them to give rewards from other plugins too, like economy money or crate keys.

# Sending messages
To send the player a message when they reach the level, add a `messages` list:
```yaml
mining:
  5:
    commands:
      - 'give %player% iron_pickaxe 1'
      - 'xp add %player% 100'
    messages:
      - '<green>You reached mining level 5!</green>'
      - '<gray>You''ve earned an iron pickaxe and 100 exp.</gray>'
```
Each line in the list is sent as its own message. Just like the level up message, these use the MiniMessage format for colors and formatting. Click [HERE](https://www.mcgic.com/text/minimessage/) for a nice generator that should help you create the text in the proper format. You can also use `%player%` in messages.

Notice the `''` in `You''ve`. Since the message is wrapped in single quotes, any apostrophes inside of it have to be doubled, otherwise the file won't load properly.

These messages are sent in addition to the system's `levelup-message`, so you don't need to repeat "You leveled up!" here.

# Giving permissions
If you have [LuckPerms](https://luckperms.net) installed, milestones can also give the player permissions by adding a `permissions` list:
```yaml
mining:
  5:
    commands:
      - 'give %player% iron_pickaxe 1'
      - 'xp add %player% 100'
    messages:
      - '<green>You reached mining level 5!</green>'
      - '<gray>You''ve earned an iron pickaxe and 100 exp.</gray>'
    permissions:
      - 'essentials.repair'
      - 'myplugin.mining.tier2'
```
These permissions are given to the player permanently through LuckPerms. They are **not** taken away if the player later loses the level, so if you need that, you'll have to remove them yourself.

If LuckPerms isn't installed, the `permissions` list is simply ignored. If you want to give permissions without LuckPerms, you can use a command from your permissions plugin in the `commands` list instead.

# PlaceholderAPI
If you have PlaceholderAPI installed, you can use any PlaceholderAPI placeholder in both the commands and messages of your milestones, and they'll be filled in for the player who leveled up. See the [[Placeholder API Integration|Placeholder-API-Integration]] page for more details.

# When milestones are given
- A milestone is given every time a player levels up **into** that level by gaining exp. This includes exp gained from gameplay, from other plugins, and from `/sl exp add` or `/sl exp set`.
- If a player gains multiple levels at once, they receive the milestones for **every** level they passed, in order.
- Changing a player's level directly with `/sl level set` or `/sl level add` does **not** give milestones. If you want the player to receive their rewards, give them exp instead.
- Milestones are only given to players who are online when they level up.
- If a player loses levels and then levels back up, they will receive the milestones again. Keep this in mind if you have systems where players can lose levels.
- After editing milestones.yml, run `/sl reload` to apply your changes.
