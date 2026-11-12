Server Levels supports [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) in two ways: it adds its own placeholders that you can use in any other plugin (scoreboards, tab lists, chat formats, holograms, etc.), and it lets you use any PlaceholderAPI placeholder inside of Server Levels' own messages and commands.

Both of these are enabled automatically when PlaceholderAPI is installed on your server. You don't need to download an expansion with `/papi ecloud`, as Server Levels registers its expansion by itself.

# Extention
All of Server Levels' placeholders follow this format:
```
%serverlevels_<system>_<placeholder>%
```
where `<system>` is the name of one of your level systems, exactly as it's written in levelsystems.yml. For example, to show a player's level in the `mining` system you would use `%serverlevels_mining_level%`.

## Player placeholders
These show information about the player viewing (or being shown by) the placeholder:

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `%serverlevels_<system>_level%` | The player's current level. | `12` |
| `%serverlevels_<system>_exp%` | The player's total exp. | `153.4` |
| `%serverlevels_<system>_next_level_exp%` | The total exp needed to reach the next level. Shows `MAX` at the max level. | `171.2` |
| `%serverlevels_<system>_exp_to_next%` | How much more exp the player needs to reach the next level. Shows `0` at the max level. | `17.8` |
| `%serverlevels_<system>_progress%` | How far the player is through their current level, as a percent from 0 to 100. Same as the bar in `/sl progress`. | `64` |
| `%serverlevels_<system>_exp_multiplier%` | The player's personal exp multiplier in the system, set with `/sl setMultiplier`. | `1` |
| `%serverlevels_<system>_paused%` | Whether the player's exp gains in the system are paused. Uses PlaceholderAPI's true/false text from its own config. | `no` |

Keep in mind that exp in Server Levels is a running total, so `exp` and `next_level_exp` count all of the exp the player has earned in the system, not just the exp since their last level up. If you want to show something like "17.8 exp until level 13", use `exp_to_next`, and for a progress bar or percentage use `progress`.

Player placeholders will be **empty** if the player is offline, or if they aren't in that level system. If you're showing them in something like a leaderboard plugin that looks up offline players, they won't show anything for players who aren't online.

## System placeholders
These show information about the level system itself, and work for everyone:

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `%serverlevels_<system>_max_level%` | The system's max level. | `20` |
| `%serverlevels_<system>_booster%` | The multiplier of the system's active exp booster. Shows `1` when there is no booster running. | `2` |

## Example
Here's an example of how you could show a player's mining progress in a scoreboard plugin:
```
Mining Level: %serverlevels_mining_level%/%serverlevels_mining_max_level%
Progress: %serverlevels_mining_progress%%
Next level in: %serverlevels_mining_exp_to_next% exp
```

# Usage in Server Levels
When PlaceholderAPI is installed, you can use any PlaceholderAPI placeholder in the following places, and it will be filled in for the player the message is being sent to:
- `levelup-message` and `exp-gain-message` in levelsystems.yml
- The `messages` and `commands` of your milestones in milestones.yml
- `booster-start-message` and `booster-end-message` in levelsystems.yml (only placeholders that don't need a player will work here, since these are broadcast to everyone at once)

For example, if you have Vault and an economy plugin installed, you could tell players their new balance after giving them money for leveling up:
```yaml
mining:
  10:
    commands:
      - 'eco give %player% 500'
    messages:
      - '<green>You earned $500! Your balance is now <gold>%vault_eco_balance_formatted%</gold></green>'
```
You can even use Server Levels' own placeholders inside its messages, which is useful for mentioning one system in another system's messages:
```yaml
default:
  levelup-message: '<green>You reached level %level%! Your mining level is %serverlevels_mining_level%.</green>'
```

Many plugins return placeholders with legacy color codes (like `§6`). Server Levels automatically converts these into MiniMessage tags, so colored placeholders will display properly inside of your MiniMessage-formatted messages.
