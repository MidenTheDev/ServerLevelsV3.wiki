# Overview
This section of the wiki will guide you through creating your own custom level systems using Server Levels, specifically using the levelsystems.yml file.

# mobs.yml Configuration
Say, for example, you're creating a traditional RPG leveling system where you kill mobs to level up. In a system like this, it make no sense to have every mob you kill count for the same amount of exp. That's where the mobs.yml file comes in.

In the mobs.yml file, you can configure exactly how much exp any specific mob grants the player for every individual level system.

**For plugins that add custom mobs** you won't configure those custom enemies here. Instead, you will configure those exp gains for your custom enemies in the plugin's dedicated compatibility file (plugins/ServerLevels/compatibility/plugin-name.yml).