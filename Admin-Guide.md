# Administrator Guide

Welcome to the AIDungeon administrator guide! This section contains everything you need to know about installing, configuring, and managing the AIDungeon plugin on your Minecraft server.

## Quick Links

- Installation Guide - How to install the plugin
- Configuration - Complete configuration options
- Admin Commands - Administrative commands
- Gemini API Setup - Setting up the Google Gemini AI API
- Custom Mobs Integration - Integrating with custom mob plugins
- Performance Tuning - Optimizing for your server
- Troubleshooting - Common issues and solutions

## Plugin Overview

AIDungeon is a unique plugin that leverages Google's Gemini AI API to generate custom, procedural dungeons throughout your Minecraft world. Each dungeon is:

- **Uniquely designed**: No two dungeons are exactly alike
- **Biome-appropriate**: Dungeons match their environment
- **AI-generated**: Complete layouts created by artificial intelligence
- **Feature-rich**: Custom bosses, traps, puzzles, and treasure

## System Requirements

- **Minecraft Version**: 1.21.5 or higher
- **Server Software**: Spigot or compatible forks (Paper recommended)
- **Java Version**: Java 21 or higher
- **Minimum RAM**: 2GB (4GB+ recommended)
- **Gemini API Key**: Required for AI generation (free tier available)
- **Database**: MySQL (recommended for larger servers) or SQLite (included)

## Key Features

### Dynamic Generation
- Dungeons spawn based on biome, world seed, and server configuration
- Generation happens automatically as players explore
- Customizable spawn rates and conditions

### Exploration Tracking
- Monitor player progress through dungeons
- Automatic tracking of room exploration
- Optional dungeon collapse after full exploration

### Custom Bosses
- Unique boss for each dungeon
- Special abilities and attack patterns
- Configurable difficulty

### Plugin Integration
- Compatible with custom mob plugins (MythicMobs, etc.)
- Economy plugin support (optional)
- Permission system integration

## Getting Started

1. Follow the Installation Guide to set up the plugin
2. Obtain a Gemini API key using the Gemini API Setup guide
3. Configure the plugin using the Configuration guide
4. Test the plugin using the admin commands detailed in Admin Commands

## Suggested Workflow

As a server administrator, we recommend this workflow for setting up AIDungeon:

1. **Install in test environment**: Start by testing on a development server
2. **Configure generation settings**: Adjust dungeon spawn rates and biome weights
3. **Test with multiple players**: Ensure performance is acceptable
4. **Integrate with other plugins**: Set up custom mobs and other integrations
5. **Deploy to production**: Move to your live server
6. **Monitor and adjust**: Fine-tune settings based on player feedback

## Performance Considerations

AIDungeon is designed to be lightweight, but AI generation can have performance implications. Key considerations:

- **API Usage**: Monitor your Gemini API usage to avoid unexpected costs
- **Generation Frequency**: Adjust spawn rates based on your server population
- **Concurrent Generation**: Limit the number of dungeons being generated simultaneously
- **World Size**: Consider memory usage for very large worlds with many dungeons

See Performance Tuning for detailed optimization strategies.

## Support and Resources

If you encounter issues not covered in this documentation:
- Check the Troubleshooting guide
- Visit our GitHub repository to report issues
- Join our community Discord for admin support

Remember that configuring the plugin optimally takes time and experimentation. Don't hesitate to start with conservative settings and adjust as you learn how the plugin performs on your specific server.


# Installation Guide

This guide covers how to install and set up the AIDungeon plugin on your Minecraft server.

## Prerequisites

Before installing AIDungeon, ensure your server meets these requirements:

- **Minecraft Version**: 1.21.5 or higher
- **Server Software**: Spigot or compatible forks (Paper recommended)
- **Java Version**: Java 21 or higher
- **Minimum RAM**: 2GB (4GB+ recommended)
- **Database**: MySQL (optional) or SQLite (included)
- **Gemini API Key**: Required for AI generation (see Gemini API Setup)

## Installation Steps

### 1. Download the Plugin

Download the latest version of AIDungeon from one of these sources:
- [[Polymart Resource Page](https://polymart.org/resource/aidungeongenerator.7457)](https://polymart.org/resource/aidungeongenerator.7457)

- [[Modrinth Resource Page](https://modrinth.com/plugin/ai-dungeon-generator)](https://modrinth.com/plugin/ai-dungeon-generator)


### 2. Place the JAR File

1. Stop your Minecraft server if it's running
2. Navigate to your server's `plugins` directory
3. Copy the downloaded `AIDungeon-x.x.x.jar` file into this directory

### 3. Start the Server

1. Start your Minecraft server
2. The plugin will generate default configuration files
3. Once the server is fully started, stop it again to configure the plugin

### 4. Configure the Plugin

1. Navigate to `plugins/AIDungeon/`
2. Open `config.yml` in a text editor
3. Configure the basic settings (see Configuration Guide for details)
4. Important: Add your Gemini API key in the configuration
   ```yaml
   gemini:
     apiKey: "YOUR_API_KEY_HERE"
   ```

### 5. Database Setup (Optional)

By default, AIDungeon uses SQLite, which requires no additional setup. For larger servers, MySQL is recommended:

1. Create a MySQL database for AIDungeon
   ```sql
   CREATE DATABASE aidungeon;
   CREATE USER 'aidungeon'@'localhost' IDENTIFIED BY 'your_password';
   GRANT ALL PRIVILEGES ON aidungeon.* TO 'aidungeon'@'localhost';
   FLUSH PRIVILEGES;
   ```

2. Update the database configuration in `config.yml`:
   ```yaml
   database:
     type: mysql
     host: localhost
     port: 3306
     name: aidungeon
     user: aidungeon
     password: your_password
   ```

### 6. Restart Your Server

Start your server again. You should see a message in the console indicating that AIDungeon has been enabled.

## Verifying Installation

To verify that AIDungeon is installed correctly:

1. Log into your Minecraft server
2. Run the command: `/aid help`
3. You should see a list of available AIDungeon commands
4. As an administrator, run: `/aid scan` to initiate a dungeon scan

## Permissions Setup

To give administrators access to all AIDungeon commands, use a permissions plugin like LuckPerms and grant the `aidungeon.admin` permission:

```
/lp user <username> permission set aidungeon.admin true
```

For more granular permission control, see the Admin Commands page for a list of specific permissions.

## Plugin Dependencies

### Required Dependencies

AIDungeon has no hard dependencies - it works out of the box with a vanilla Spigot server.

### Optional Integrations

For enhanced functionality, consider these plugins:

- **MythicMobs**: For custom dungeon bosses
- **CustomMobs**: Alternative for custom mob integration
- **ItemsAdder**: For custom items in dungeon loot
- **LuckPerms**: For permissions management
- **Vault**: For economy integration (if using reward money)

See Custom Mobs Integration for details on setting up mob plugins.

## Updating the Plugin

When updating AIDungeon to a newer version:

1. Stop your Minecraft server
2. Back up your `plugins/AIDungeon` folder
3. Replace the old JAR file with the new version
4. Start your server
5. Check the console for any migration messages
6. Verify functionality with basic commands

## Troubleshooting Installation

If you encounter issues during installation:

- Check the server console for error messages
- Verify your Java version (must be Java 21+)
- Ensure your server is running Spigot 1.21.5 or higher
- Confirm your Gemini API key is valid
- Check database connection details if using MySQL

For more detailed troubleshooting, see the Troubleshooting guide.

## Next Steps

After installation, you should:

1. Fine-tune your configuration settings
2. Set up custom mob integration if desired
3. Optimize for performance using the performance tuning guide
4. Learn the admin commands


# Configuration Guide

This guide explains all configuration options available in the AIDungeon plugin and how to adjust them for your server's needs.

## Configuration File

The main configuration file is located at `plugins/AIDungeon/config.yml`. After installing the plugin and starting your server for the first time, this file will be generated with default values.

## Database Configuration

```yaml
database:
  # Database type: mysql or sqlite
  type: sqlite
  # MySQL settings (only used if type is mysql)
  host: localhost
  port: 3306
  name: aidungeon
  user: root
  password: ""
  # SQLite settings (only used if type is sqlite)
  file: "aidungeon.db"
```

- `type`: Choose between `mysql` for a MySQL database or `sqlite` for a local SQLite database
- MySQL settings (only used if `type` is set to `mysql`):
  - `host`: Hostname of your MySQL server
  - `port`: Port of your MySQL server (usually 3306)
  - `name`: Name of the database to use
  - `user`: MySQL username with access to the database
  - `password`: Password for the MySQL user
- SQLite settings (only used if `type` is set to `sqlite`):
  - `file`: Filename for the SQLite database file

**Recommendation**: For small to medium servers, SQLite is sufficient. For larger servers with many players, or for servers with multiple instances sharing dungeon data, use MySQL.

## Gemini API Configuration

```yaml
gemini:
  # Your Gemini API key (required for AI dungeon generation)
  apiKey: ""
  # Gemini model to use
  model: "gemini-1.5-pro"
  # Timeout for API calls (in seconds)
  timeoutSeconds: 30
  # Maximum tokens for Gemini response
  maxTokens: 2048
  # Dynamic model selection based on server load (optional)
  peakHoursModel: "gemini-1.5-flash"
  offPeakModel: "gemini-1.5-pro"
  peakHoursStart: "16:00"
  peakHoursEnd: "22:00"
  # Language for dungeon descriptions and lore (e.g., en, de, fr, es)
  # Leave empty for default (English)
  language: ""
```

- `apiKey`: Your Google Gemini API key (**required** for AI dungeon generation)
- `model`: Gemini model to use (see [[Gemini API Setup](https://claude.ai/chat/gemini-api-setup.md)](./gemini-api-setup.md) for available models)
- `timeoutSeconds`: Timeout (in seconds) for API calls
- `maxTokens`: Maximum tokens for Gemini response
- Dynamic model selection (optional):
  - `peakHoursModel`: Model to use during peak server hours
  - `offPeakModel`: Model to use during off-peak hours
  - `peakHoursStart`: Start time for peak hours (24-hour format)
  - `peakHoursEnd`: End time for peak hours (24-hour format)
- `language`: Language for dungeon descriptions and lore (leave empty for English)

**Recommendation**: You must obtain a Gemini API key from the Google AI Studio and enter it here. Without a valid key, the plugin will fall back to basic predefined dungeon layouts. For most servers, the default `gemini-1.5-pro` model offers a good balance between quality and performance.

## Scheduler Configuration

```yaml
scheduler:
  # How often (in minutes) to check for potential dungeon locations around players
  periodicCheckMinutes: 10
  # When to perform a full world scan (24-hour format HH:MM)
  dailyScanTime: "03:00"
```

- `periodicCheckMinutes`: How often (in minutes) the plugin checks for potential dungeon locations around active players
- `dailyScanTime`: Time of day (24-hour format) when the plugin performs a more thorough scan of the world

**Recommendation**: The default values work well for most servers. Decrease `periodicCheckMinutes` if you want dungeons to appear more frequently, or increase it if you're experiencing server lag.

## Dungeon Generation Settings

```yaml
generation:
  # Minimum distance (in blocks) between dungeons
  minDistanceBetweenDungeons: 500
  # Distance (in blocks) that players can see a dungeon being generated
  playerSightRange: 100
  # Chance (0.0 to 1.0) that a suitable location will spawn a dungeon
  dungeonSpawnChance: 0.2
  # Maximum number of dungeons per region (16x16 chunk region)
  maxDungeonsPerRegion: 3
  # Maximum number of rooms per dungeon
  maxRoomsPerDungeon: 15
  # Whether to allow dungeons in non-overworld dimensions
  allowInOtherDimensions: false
  # Maximum room size (in blocks)
  maxRoomSize: 20
  # Maximum offset between rooms (in blocks)
  maxRoomOffset: 50
  # Radius (in blocks) to scan around players for potential dungeon locations
  scanRadius: 100
  # Biome-specific weights (higher = more likely to spawn)
  biomeWeights:
    DESERT: 1.0
    BADLANDS: 1.0
    FOREST: 1.0
    TAIGA: 1.0
    PLAINS: 0.7
    MOUNTAINS: 1.2
    SNOWY: 0.8
    JUNGLE: 1.2
    SWAMP: 1.2
    MUSHROOM: 1.5
    OCEAN: 0.8
    RIVER: 0.5
    BEACH: 0.6
    NETHER: 1.5
    END: 1.3
    CAVE: 1.3
```

- `minDistanceBetweenDungeons`: Minimum distance (in blocks) between two dungeons
- `playerSightRange`: Dungeons won't generate within this range of a player to avoid players seeing the generation process
- `dungeonSpawnChance`: Base chance (0.0 to 1.0) that a suitable location will spawn a dungeon
- `maxDungeonsPerRegion`: Maximum number of dungeons in a 16x16 chunk region
- `maxRoomsPerDungeon`: Maximum number of rooms that can be generated in a dungeon
- `allowInOtherDimensions`: Whether to generate dungeons in the Nether and End dimensions
- `maxRoomSize`: Maximum size of a room in blocks
- `maxRoomOffset`: Maximum distance between rooms in blocks
- `scanRadius`: How far around players to scan for potential dungeon locations
- `biomeWeights`: Relative likelihood of a dungeon spawning in different biome types

**Recommendation**: Adjust these values based on your world size and player count. For larger servers with many players, consider increasing `minDistanceBetweenDungeons` and decreasing `dungeonSpawnChance` to prevent oversaturation. Adjust biome weights based on your world's biome distribution.

## Theme Settings

```yaml
themes:
  # Whether to use biome-appropriate themes
  useBiomeThemes: true
  # List of possible dungeon themes
  options:
    - ancient_temple
    - abandoned_mine
    - haunted_mansion
    - forgotten_laboratory
    - cursed_crypt
    - monster_den
    - bandit_hideout
    - wizard_tower
    - alien_structure
    - military_bunker
```

- `useBiomeThemes`: When true, themes are chosen based on the biome type. When false, a random theme is chosen from the options
- `options`: List of possible themes to choose from when not using biome-specific themes

**Recommendation**: Keep `useBiomeThemes` enabled for more immersive gameplay. You can add custom themes to the options list, but ensure the DungeonGenerator class has appropriate block palettes for them.

## Boss Settings

```yaml
bosses:
  # Health multiplier for boss entities
  healthMultiplier: 10.0
  # Damage multiplier for boss entities
  damageMultiplier: 2.0
  # Experience dropped by boss entities
  experienceDropped: 500
  # Boss ability cooldown (in seconds)
  abilityCooldown: 15
```

- `healthMultiplier`: Multiplier for boss entity health relative to normal mobs
- `damageMultiplier`: Multiplier for damage dealt by boss entities
- `experienceDropped`: Base experience points dropped when a boss is defeated
- `abilityCooldown`: Cooldown time (in seconds) between boss special abilities

**Recommendation**: Adjust these values based on your server's difficulty level. Increase values for more challenging bosses, or decrease for more casual gameplay.

## Loot Settings

```yaml
loot:
  # Number of treasure chests per dungeon
  chestsPerDungeon: 5
  # Chance of rare loot (0.0 to 1.0)
  rareItemChance: 0.2
  # Chance of epic loot (0.0 to 1.0)
  epicItemChance: 0.05
  # Chance of legendary loot (0.0 to 1.0)
  legendaryItemChance: 0.01
```

- `chestsPerDungeon`: Average number of treasure chests placed in each dungeon
- `rareItemChance`: Chance (0.0 to 1.0) of a chest containing rare loot
- `epicItemChance`: Chance (0.0 to 1.0) of a chest containing epic loot
- `legendaryItemChance`: Chance (0.0 to 1.0) of a chest containing legendary loot

**Recommendation**: Adjust loot chances based on your server's economy. Lower the chances for servers where you want to keep rare items scarce.

## Exploration Settings

```yaml
exploration:
  # Whether dungeons collapse after being fully explored
  collapseAfterExploration: true
  # Time (in hours) before a dungeon collapses after being fully explored
  collapseDelay: 24
  # Whether players can return to a dungeon after it has been fully explored
  allowReturnAfterExploration: false
```

- `collapseAfterExploration`: If true, dungeons will collapse after being fully explored
- `collapseDelay`: Time (in hours) before a fully explored dungeon begins collapsing
- `allowReturnAfterExploration`: If true, players can re-enter a dungeon after exploring it fully

**Recommendation**: Keep dungeon collapse enabled to prevent world clutter. Adjust `collapseDelay` based on your server activity levels - longer for less active servers to give players time to revisit.

## Custom Mobs Integration

```yaml
custom_mobs:
  # Global toggle for custom mob support
  enabled: true

  # Plugin priority (first match wins)
  plugin_priority:
    - "MythicMobs"
    - "CustomMobs"
    - "ItemsAdder"
    - "EcoPets"
    - "Citizens"

  # Biome-specific custom mob configurations
  biome_mobs:
    DESERT:
      - name: "Ancient Pharaoh"
        plugin: "MythicMobs"
        id: "desert_guardian"
        weight: 1.0
        themes:
          - "ancient_temple"
          - "abandoned_mine"

    FOREST:
      - name: "Forest Spirit"
        plugin: "ItemsAdder"
        id: "forest_spirit"
        weight: 1.2
        themes:
          - "haunted_mansion"
          - "wizard_tower"

  # Global fallback mobs if no thematic match is found
  fallback_mobs:
    - name: "Dungeon Guardian"
      plugin: "MythicMobs"
      id: "generic_boss"
      weight: 1.0
```

- `enabled`: Global toggle for custom mob support
- `plugin_priority`: Order in which to check plugins for custom mobs
- `biome_mobs`: Configuration for biome-specific custom mobs
  - `name`: Display name of the mob
  - `plugin`: Plugin providing the mob
  - `id`: Unique identifier for the mob in its respective plugin
  - `weight`: Spawn priority
  - `themes`: Dungeon themes where this mob can appear
- `fallback_mobs`: Mobs to use if no biome-specific mob is available

See Custom Mobs Integration for detailed setup instructions.

## Performance Settings

```yaml
performance:
  # Maximum number of dungeons to generate concurrently
  maxConcurrentGeneration: 1
  # Maximum number of collapse operations to run concurrently
  maxConcurrentCollapses: 1
  # Blocks to process per tick during generation/collapse (higher = faster but more lag)
  blocksPerTick: 20
  # Use lightweight generation during high server load (TPS < 18)
  adaptiveGeneration: true
```

- `maxConcurrentGeneration`: Limit how many dungeons can be generated at the same time
- `maxConcurrentCollapses`: Limit how many dungeons can be collapsing at the same time
- `blocksPerTick`: How many blocks to process per server tick during generation/collapse
- `adaptiveGeneration`: Whether to switch to simpler generation during high server load

**Recommendation**: On servers with more than 20 concurrent players, consider using the faster `gemini-1.5-flash` model during peak hours and enabling `adaptiveGeneration` to prevent lag spikes.

## Debug Settings

```yaml
debug:
  # Enable debug logging
  enabled: false
  # Log dungeon generation steps
  logGeneration: false
  # Log API calls
  logApiCalls: false
  # Log database operations
  logDatabase: false
  # Log custom mob resolution
  logCustomMobs: false
```

- `enabled`: Enable or disable debug logging
- `logGeneration`: Log detailed information about dungeon generation steps
- `logApiCalls`: Log detailed information about Gemini API calls
- `logDatabase`: Log detailed information about database operations
- `logCustomMobs`: Log custom mob resolution attempts

**Recommendation**: Enable these settings only when troubleshooting issues, as they can significantly increase log file size.

## Sample Configurations

### Small Survival Server (5-10 players)
```yaml
gemini:
  model: "gemini-2.5-pro-experimental"
  timeoutSeconds: 60
generation:
  dungeonSpawnChance: 0.3
  maxDungeonsPerRegion: 5
exploration:
  collapseDelay: 48
performance:
  blocksPerTick: 25
```

### Medium Faction Server (10-30 players)
```yaml
gemini:
  model: "gemini-1.5-pro"
  timeoutSeconds: 30
generation:
  dungeonSpawnChance: 0.2
  maxDungeonsPerRegion: 3
exploration:
  collapseDelay: 24
performance:
  blocksPerTick: 20
  adaptiveGeneration: true
```

### Large Network Server (30+ players)
```yaml
gemini:
  peakHoursModel: "gemini-1.5-flash"
  offPeakModel: "gemini-1.5-pro"
  peakHoursStart: "16:00"
  peakHoursEnd: "23:00"
  timeoutSeconds: 30
generation:
  dungeonSpawnChance: 0.15
  minDistanceBetweenDungeons: 800
performance:
  blocksPerTick: 15
  adaptiveGeneration: true
  maxConcurrentGeneration: 1
```

## Applying Configuration Changes

After making changes to the configuration file:

1. Save the file
2. Restart your server or use a plugin like PluginManager to reload the AIDungeon plugin
3. Check the console for any error messages
4. Test the changes in-game

Most configuration changes will take effect immediately after reload, but some (like database settings) may require a full server restart.


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Gemini API Setup</h1>
<p>This document explains how to set up the Google Gemini API for use with the AIDungeon plugin, including obtaining an API key, understanding different models, and managing API usage.</p>
<h2>Getting a Gemini API Key</h2>
<p>To use the AI dungeon generation features, you need a Google Gemini API key:</p>
<ol>
<li>Visit <a href="https://ai.google.dev/">Google AI Studio</a></li>
<li>Sign in with your Google account</li>
<li>Create a new API key from the dashboard</li>
<li>Copy the API key and add it to your <code>config.yml</code> file:
<pre><code class="language-yaml">gemini:  apiKey: "YOUR_API_KEY_HERE"
</code></pre></li>
</ol>
<h2>API Key Security</h2>
<p>Your Gemini API key grants access to the AI service and should be kept secure:</p>
<ul>
<li>Never share your API key publicly</li>
<li>Use environment variables or a secure vault service for production servers</li>
<li>Regularly rotate your keys if you suspect they've been compromised</li>
<li>Set usage limits in the Google AI Studio to prevent unexpected charges</li>
</ul>
<h2>Compatible Gemini Models</h2>
<p>AIDungeon supports different Gemini models, each with its own strengths and performance characteristics. You can specify which model to use in your <code>config.yml</code>:</p>
<pre><code class="language-yaml">gemini:
  model: "gemini-1.5-pro"  # Default model
</code></pre>
<h3>Available Models and Performance Benchmarks</h3>

Model | Generation Time | Detail Level | Creativity | Best For
-- | -- | -- | -- | --
gemini-1.5-flash | ~5-8 seconds | Basic | Moderate | Servers with many players or limited resources
gemini-1.5-pro | ~12 seconds | High | High | Balanced performance and quality
gemini-2.5-pro-experimental | ~25-30 seconds | Very high | Very high | Premium servers focused on quality


<h3>Model Descriptions</h3>
<h4>gemini-1.5-flash</h4>
<ul>
<li><strong>Speed</strong>: Fastest response time among available models</li>
<li><strong>Detail Quality</strong>: Provides simpler dungeon designs with fewer unique features</li>
<li><strong>Resource Usage</strong>: Lowest token consumption</li>
<li><strong>Ideal For</strong>: High-traffic servers, performance-focused setups, or servers with tight API budgets</li>
<li><strong>Limitations</strong>: Less variety in room layouts, simpler boss designs</li>
</ul>
<h4>gemini-1.5-pro (Default)</h4>
<ul>
<li><strong>Speed</strong>: Good balance between response time and quality</li>
<li><strong>Detail Quality</strong>: Detailed dungeon designs with varied room layouts and features</li>
<li><strong>Resource Usage</strong>: Moderate token consumption</li>
<li><strong>Ideal For</strong>: Most standard server configurations</li>
<li><strong>Limitations</strong>: May occasionally produce inconsistent designs</li>
</ul>
<h4>gemini-2.5-pro-experimental</h4>
<ul>
<li><strong>Speed</strong>: Slowest response time but highest quality output</li>
<li><strong>Detail Quality</strong>: Extremely detailed dungeons with intricate themes, complex room connections, and unique features</li>
<li><strong>Resource Usage</strong>: Highest token consumption</li>
<li><strong>Ideal For</strong>: Premium servers where dungeon quality is prioritized over generation speed</li>
<li><strong>Advantages</strong>: Creates more coherent dungeon narratives, better biome-specific theming, and more creative boss designs</li>
<li><strong>Limitations</strong>: Longer generation time may be noticeable to players, higher API costs</li>
</ul>
<h3>Recommended Model Selection</h3>
<ul>
<li>For servers with <strong>more than 50 concurrent players</strong>: Use <code>gemini-1.5-flash</code> to minimize generation delays</li>
<li>For <strong>standard servers</strong> with moderate player counts: Use <code>gemini-1.5-pro</code> (default)</li>
<li>For <strong>premium gameplay experiences</strong> where generation time isn't critical: Use <code>gemini-2.5-pro-experimental</code></li>
</ul>
<p>You can also adjust the model dynamically based on server load:</p>
<pre><code class="language-yaml">gemini:
  # Use faster model during peak hours, better model during off-peak
  peakHoursModel: "gemini-1.5-flash"  
  offPeakModel: "gemini-1.5-pro"
  # Define peak hours (24-hour format)
  peakHoursStart: "16:00"  # 4 PM
  peakHoursEnd: "22:00"    # 10 PM
</code></pre>
<h2>API Timeout Settings</h2>
<p>You can adjust how long the plugin will wait for a response from the Gemini API before timing out:</p>
<pre><code class="language-yaml">gemini:
  # Maximum time (in seconds) to wait for dungeon generation
  timeoutSeconds: 30  # Default: 30 seconds
  # Increase for gemini-2.5-pro-experimental
  # timeoutSeconds: 60  # For gemini-2.5-pro-experimental
</code></pre>
<p>If using <code>gemini-2.5-pro-experimental</code>, it's recommended to increase the timeout to at least 45-60 seconds to account for the longer generation times.</p>
<h2>Token Limits and Management</h2>
<p>The Gemini API has token limits that affect how much content can be generated:</p>
<pre><code class="language-yaml">gemini:
  # Maximum tokens for Gemini response
  maxTokens: 2048
</code></pre>
<p>A token is roughly 4 characters or 0.75 words. The default setting (2048 tokens) is sufficient for most dungeon designs. Higher values may result in more detailed dungeons but will consume your API quota faster.</p>
<h2>API Usage Monitoring</h2>
<p>To monitor your Gemini API usage:</p>
<ol>
<li>
<p>Enable API call logging in the config:</p>
<pre><code class="language-yaml">debug:
  logApiCalls: true
</code></pre>
</li>
<li>
<p>Check your server logs for API call information</p>
</li>
<li>
<p>Review your usage in the Google AI Studio dashboard</p>
</li>
</ol>
<p>Remember that the Gemini API may have usage limits based on your account type. Monitor your usage to avoid unexpected charges or rate limiting.</p>
<h2>Fallback Generation</h2>
<p>If the Gemini API call fails for any reason (invalid key, API limits, connectivity issues), the plugin will fall back to a predefined dungeon layout:</p>
<ul>
<li>Simple dungeon with entrance, corridor, treasure room, and boss room</li>
<li>Basic structure using biome-appropriate blocks</li>
<li>Generic "Ancient Guardian" boss (modified zombie)</li>
</ul>
<p>This ensures players can still experience dungeons even if the AI generation isn't available.</p>
<h2>Multilingual Support</h2>
<p>You can configure the language used for dungeon descriptions and lore:</p>
<pre><code class="language-yaml">gemini:
  # Language for dungeon descriptions and lore
  language: "de"  # Use German
</code></pre>
<p>Supported languages include:</p>
<ul>
<li>English (default, leave blank)</li>
<li>German (de)</li>
<li>French (fr)</li>
<li>Spanish (es)</li>
<li>Italian (it)</li>
<li>Portuguese (pt)</li>
<li>Russian (ru)</li>
<li>Japanese (ja)</li>
<li>Korean (ko)</li>
<li>Chinese (zh)</li>
</ul>
<h2>Troubleshooting API Issues</h2>
<h3>Common Issues and Solutions</h3>
<ol>
<li>
<p><strong>"No Gemini API key provided"</strong>:</p>
<ul>
<li>Add your API key to the <code>config.yml</code> file</li>
</ul>
</li>
<li>
<p><strong>"Gemini API request failed with status code: 403"</strong>:</p>
<ul>
<li>Invalid API key or API key has reached its quota limit</li>
<li>Check your key in the Google AI Studio dashboard</li>
</ul>
</li>
<li>
<p><strong>"Gemini API error, using fallback generation"</strong>:</p>
<ul>
<li>Temporary API issue or malformed response</li>
<li>Check the server logs for more details</li>
</ul>
</li>
<li>
<p><strong>"Failed to extract text from Gemini API response"</strong>:</p>
<ul>
<li>Response format has changed or is unexpected</li>
<li>Update to the latest plugin version if available</li>
</ul>
</li>
<li>
<p><strong>"Timeout waiting for Gemini API response"</strong>:</p>
<ul>
<li>If using <code>gemini-2.5-pro-experimental</code>, increase the <code>timeoutSeconds</code> in config.yml</li>
<li>Check your network connection to Google's API servers</li>
</ul>
</li>
</ol>
<h3>Connection Issues</h3>
<p>If your server has connectivity issues to the Gemini API:</p>
<ol>
<li>Verify your server can reach <code>generativelanguage.googleapis.com</code></li>
<li>Check if your hosting provider blocks outgoing API calls</li>
<li>Ensure your server's DNS resolution is working correctly</li>
<li>Consider using a proxy if direct connectivity is problematic</li>
</ol>
<h2>API Usage Optimization</h2>
<p>To optimize API usage and control costs:</p>
<ol>
<li><strong>Caching</strong>: The plugin doesn't make redundant API calls for similar dungeon types</li>
<li><strong>Batching</strong>: Pending dungeon locations are processed in batches to limit API calls</li>
<li><strong>Retry Logic</strong>: Failed API calls are retried with exponential backoff</li>
<li><strong>Timeout Control</strong>: API calls have a configurable timeout to prevent hanging</li>
</ol>
<h2>Cost Considerations</h2>
<p>The Gemini API has a free tier with limits, after which usage is billed. To manage costs:</p>
<ol>
<li>Start with the free tier to gauge your usage patterns</li>
<li>Set budget alerts in Google Cloud to avoid unexpected bills</li>
<li>Consider using the <code>gemini-1.5-flash</code> model which uses fewer tokens</li>
<li>Adjust dungeon generation frequency based on your budget</li>
<li>Monitor your usage regularly</li>
</ol>
<p>With proper configuration, most small to medium servers can operate within the free tier limits or with minimal costs.</p></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Custom Mobs Integration</h1>
<p>AIDungeon can integrate with various custom mob plugins to enhance dungeon encounters with specialized enemies and bosses. This guide explains how to set up and configure these integrations.</p>
<h2>Supported Plugins</h2>
<p>AIDungeon supports integration with the following custom mob plugins:</p>
<ul>
<li><strong>MythicMobs</strong> - Full support with advanced mob capabilities</li>
<li><strong>CustomMobs</strong> - Complete integration for custom mob spawning</li>
<li><strong>ItemsAdder</strong> - Support for custom entities</li>
<li><strong>EcoPets</strong> - Support for combat-capable pets</li>
<li><strong>Citizens</strong> - Support for NPC-based enemies</li>
</ul>
<h2>Configuration Overview</h2>
<p>Custom mob integration is configured in the <code>config.yml</code> file under the <code>custom_mobs</code> section:</p>
<pre><code class="language-yaml">custom_mobs:
  # Global toggle for custom mob support
  enabled: true

  # Plugin priority (first match wins)
  plugin_priority:
    - "MythicMobs"
    - "CustomMobs"
    - "ItemsAdder"
    - "EcoPets"
    - "Citizens"

  # Biome-specific custom mob configurations
  biome_mobs:
    DESERT:
      - name: "Ancient Pharaoh"
        plugin: "MythicMobs"
        id: "desert_guardian"
        weight: 1.0
        themes:
          - "ancient_temple"
          - "abandoned_mine"

    FOREST:
      - name: "Forest Spirit"
        plugin: "ItemsAdder"
        id: "forest_spirit"
        weight: 1.2
        themes:
          - "haunted_mansion"
          - "wizard_tower"

  # Global fallback mobs if no thematic match is found
  fallback_mobs:
    - name: "Dungeon Guardian"
      plugin: "MythicMobs"
      id: "generic_boss"
      weight: 1.0
</code></pre>
<h2>Configuration Details</h2>
<h3>Global Toggle</h3>
<pre><code class="language-yaml">custom_mobs:
  enabled: true
</code></pre>
<p>Set to <code>false</code> to disable all custom mob integration and use only vanilla Minecraft mobs.</p>
<h3>Plugin Priority</h3>
<pre><code class="language-yaml">plugin_priority:
  - "MythicMobs"
  - "CustomMobs"
  - "ItemsAdder"
  - "EcoPets"
  - "Citizens"
</code></pre>
<p>This list determines the order in which plugins are checked for mob availability. If a mob is configured to use MythicMobs but that plugin isn't installed, the system will try the next plugin in the list.</p>
<h3>Biome Mob Configuration</h3>
<p>Each mob configuration includes:</p>
<ul>
<li><code>name</code>: Display name of the mob</li>
<li><code>plugin</code>: Plugin providing the mob</li>
<li><code>id</code>: Unique identifier for the mob in its respective plugin</li>
<li><code>weight</code>: Spawn priority (higher values increase likelihood)</li>
<li><code>themes</code>: Dungeon themes where this mob can appear</li>
</ul>
<h3>Fallback Mobs</h3>
<p>These mobs are used when no biome-specific mob is available that matches the current dungeon's theme. They should be generally appropriate for any dungeon theme.</p>
<h2>Plugin-Specific Setup</h2>
<h3>MythicMobs Integration</h3>
<ol>
<li>Install <a href="https://www.spigotmc.org/resources/mythicmobs.5702/">MythicMobs</a> on your server</li>
<li>Create or install custom mob configurations</li>
<li>Reference the mob's internal ID in the AIDungeon configuration:
<pre><code class="language-yaml">biome_mobs:  DESERT:    - name: "Ancient Pharaoh"      plugin: "MythicMobs"      id: "ancient_pharaoh"  # MythicMobs internal ID
</code></pre></li>
</ol>
<p>Example MythicMobs configuration:</p>
<pre><code class="language-yaml">ancient_pharaoh:
  Type: HUSK
  Display: '&amp;6Ancient Pharaoh'
  Health: 500
  Damage: 15
  Options:
    PreventOtherDrops: true
    PreventRandomEquipment: true
  Skills:
    - skill{s=SandstormAura} @Self ~onTimer:100
    - skill{s=SummonMummies} @Self ~onCombat
  Drops:
    - gold_block 1-3 1.0
    - exp 500 1.0
</code></pre>
<h3>CustomMobs Integration</h3>
<ol>
<li>Install <a href="https://www.spigotmc.org/resources/custommobs.7339/">CustomMobs</a> on your server</li>
<li>Create your custom mobs</li>
<li>Reference the mob's ID in the AIDungeon config:
<pre><code class="language-yaml">biome_mobs:  MOUNTAINS:    - name: "Stone Elemental"      plugin: "CustomMobs"      id: "stone_elemental"
</code></pre></li>
</ol>
<h3>ItemsAdder Integration</h3>
<ol>
<li>Install <a href="https://www.spigotmc.org/resources/itemsadder.73355/">ItemsAdder</a> on your server</li>
<li>Create custom entities following the ItemsAdder documentation</li>
<li>Reference the entity's namespace ID in the AIDungeon config:
<pre><code class="language-yaml">biome_mobs:  FOREST:    - name: "Forest Spirit"      plugin: "ItemsAdder"      id: "forest_spirit"
</code></pre></li>
</ol>
<h3>EcoPets Integration</h3>
<ol>
<li>Install <a href="https://www.spigotmc.org/resources/ecopets.79573/">EcoPets</a> on your server</li>
<li>Set up combat-capable pets</li>
<li>Reference the pet ID in the AIDungeon config:
<pre><code class="language-yaml">biome_mobs:  JUNGLE:    - name: "Jungle Guardian"      plugin: "EcoPets"      id: "jungle_guardian"
</code></pre></li>
</ol>
<h3>Citizens Integration</h3>
<ol>
<li>Install <a href="https://www.spigotmc.org/resources/citizens.13811/">Citizens</a> on your server</li>
<li>Create NPC templates that can be used as enemies</li>
<li>Reference the NPC template ID in the AIDungeon config:
<pre><code class="language-yaml">biome_mobs:  SWAMP:    - name: "Swamp Witch"      plugin: "Citizens"      id: "swamp_witch"
</code></pre></li>
</ol>
<h2>Adding Custom Mobs to Your Server</h2>
<h3>Step-by-Step Guide</h3>
<ol>
<li><strong>Install the mob plugin</strong> of your choice</li>
<li><strong>Create custom mobs</strong> specific to different biomes and themes</li>
<li><strong>Test the mobs</strong> to ensure they function correctly</li>
<li><strong>Add the mob configurations</strong> to AIDungeon's <code>config.yml</code></li>
<li><strong>Restart your server</strong> or reload the plugin</li>
<li><strong>Test in-game</strong> to verify mob spawning in dungeons</li>
</ol>
<h3>Recommended Mob Properties</h3>
<p>For the best dungeon experience, custom mobs should have:</p>
<ul>
<li><strong>Appropriate difficulty</strong>: Stronger than vanilla mobs but not unbeatable</li>
<li><strong>Thematic abilities</strong>: Powers that match their biome and dungeon theme</li>
<li><strong>Visual distinctiveness</strong>: Unique appearance that signals their special status</li>
<li><strong>Balanced drops</strong>: Rewards that match the challenge level</li>
</ul>
<h2>Mob Balance Considerations</h2>
<p>When creating custom mobs for dungeons, consider these balance factors:</p>
<ul>
<li><strong>Health</strong>: 2-10x normal mob health (higher for bosses)</li>
<li><strong>Damage</strong>: 1.5-3x normal mob damage</li>
<li><strong>Abilities</strong>: 1-3 special abilities for regular mobs, 3-5 for bosses</li>
<li><strong>Rewards</strong>: Value should match the difficulty</li>
<li><strong>Spawn Count</strong>: Higher health mobs should spawn in smaller numbers</li>
</ul>
<h2>Troubleshooting</h2>
<h3>Common Issues</h3>
<ol>
<li><strong>Mobs not spawning</strong>: Check if the plugin is properly installed and the mob ID is correct</li>
<li><strong>Wrong plugin being used</strong>: Check your plugin priority order</li>
<li><strong>Biome mismatch</strong>: Verify that your mob is configured for the correct biome</li>
<li><strong>Theme mismatch</strong>: Check that the mob's themes include the dungeon's theme</li>
</ol>
<h3>Debug Logging</h3>
<p>Enable custom mob logging in <code>config.yml</code>:</p>
<pre><code class="language-yaml">debug:
  logCustomMobs: true
</code></pre>
<p>This will provide detailed information in the server log about custom mob resolution attempts.</p>
<h3>Plugin Compatibility</h3>

Plugin | Minecraft Version | Notes
-- | -- | --
MythicMobs | 1.16.5 - 1.21.x | Most reliable integration
CustomMobs | 1.16.5 - 1.20.x | May require updates for newer versions
ItemsAdder | 1.17.x - 1.21.x | Best for visual customization
EcoPets | 1.16.x - 1.21.x | Limited to pet-type entities
Citizens | 1.8.x - 1.21.x | Best for NPC-style enemies


<h2>Performance Considerations</h2>
<p>Custom mobs can have a performance impact on your server:</p>
<ul>
<li><strong>Mob AI complexity</strong>: More complex AI behaviors may cause lag</li>
<li><strong>Particle effects</strong>: Excessive particles can impact client performance</li>
<li><strong>Concurrent abilities</strong>: Many mobs using abilities simultaneously can cause lag</li>
<li><strong>Entity count</strong>: Too many custom entities can strain the server</li>
</ul>
<p>To optimize performance:</p>
<ul>
<li>Limit the number of concurrent custom mobs</li>
<li>Use simpler AI behaviors for less important mobs</li>
<li>Reserve complex abilities for boss encounters</li>
<li>Test on a staging server before deploying to production</li>
</ul>
<h2>Advanced Configuration Examples</h2>
<h3>Tiered Mob System Example</h3>
<pre><code class="language-yaml">biome_mobs:
  DESERT:
    # Tier 1 (Common)
    - name: "Desert Scout"
      plugin: "MythicMobs"
      id: "desert_scout"
      weight: 3.0
      themes:
        - "ancient_temple"
        - "abandoned_mine"
        
    # Tier 2 (Uncommon)
    - name: "Mummy Guardian"
      plugin: "MythicMobs"
      id: "mummy_guardian"
      weight: 1.5
      themes:
        - "ancient_temple"
        
    # Tier 3 (Boss)
    - name: "Ancient Pharaoh"
      plugin: "MythicMobs"
      id: "ancient_pharaoh"
      weight: 0.5
      themes:
        - "ancient_temple"
</code></pre>
<h3>Multi-Plugin Configuration Example</h3>
<pre><code class="language-yaml">biome_mobs:
  FOREST:
    # MythicMobs entity
    - name: "Forest Guardian"
      plugin: "MythicMobs"
      id: "forest_guardian"
      weight: 1.0
      themes: 
        - "haunted_mansion"
        - "wizard_tower"
    
    # ItemsAdder entity (as backup)
    - name: "Forest Guardian"
      plugin: "ItemsAdder"
      id: "ia_forest_guardian"
      weight: 1.0
      themes: 
        - "haunted_mansion"
        - "wizard_tower"
</code></pre>
<p>By providing a complete and detailed custom mob configuration, you can create unique and memorable dungeon experiences for your players that go well beyond what vanilla Minecraft offers.</p></body></html><!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Performance Tuning</h1>
<p>This guide covers optimization strategies for running AIDungeon efficiently on your Minecraft server, balancing quality dungeons with server performance.</p>
<h2>Performance Impact Areas</h2>
<p>AIDungeon can impact server performance in several ways:</p>
<ol>
<li><strong>Dungeon Generation</strong>: Building complex structures in the world</li>
<li><strong>API Calls</strong>: Network requests to the Gemini API</li>
<li><strong>Entity Processing</strong>: Custom bosses and mob spawners</li>
<li><strong>Block Updates</strong>: During dungeon collapse sequences</li>
<li><strong>Database Operations</strong>: Tracking dungeons and player progress</li>
</ol>
<h2>Configuration Options for Performance</h2>
<p>The following settings in <code>config.yml</code> can be adjusted to optimize performance:</p>
<pre><code class="language-yaml">performance:
  # Maximum number of dungeons to generate concurrently
  maxConcurrentGeneration: 1
  # Maximum number of collapse operations to run concurrently
  maxConcurrentCollapses: 1
  # Blocks to process per tick during generation/collapse (higher = faster but more lag)
  blocksPerTick: 20
  # Use lightweight generation during high server load (TPS &lt; 18)
  adaptiveGeneration: true
</code></pre>
<h3>Key Settings Explained</h3>
<ul>
<li><strong>maxConcurrentGeneration</strong>: Limits how many dungeons can be generated simultaneously. Higher values speed up generation but increase server load.</li>
<li><strong>maxConcurrentCollapses</strong>: Limits how many dungeons can be in the collapse process simultaneously. Higher values speed up cleanup but increase server load.</li>
<li><strong>blocksPerTick</strong>: Controls how many blocks are processed per server tick during generation/collapse. Higher values complete operations faster but may cause more lag spikes.</li>
<li><strong>adaptiveGeneration</strong>: When enabled, the plugin will use simpler generation methods when server TPS is low, helping maintain stability during high-traffic periods.</li>
</ul>
<h2>AI Model Performance Impact</h2>
<p>Different Gemini AI models have varying performance characteristics:</p>

Model | Server Impact | Generation Quality | Recommended For
-- | -- | -- | --
gemini-1.5-flash | Minimal | Good | High-population servers
gemini-1.5-pro | Moderate | Very Good | Standard server setups
gemini-2.5-pro-experimental | Higher | Excellent | Premium servers prioritizing quality


<h3>Model-Specific Performance Recommendations</h3>
<h4>For gemini-1.5-flash</h4>
<ul>
<li>Good for servers with 30+ concurrent players</li>
<li>Minimal impact on server performance</li>
<li>Works well with default timeout (30 seconds)</li>
<li>Recommended settings:
<pre><code class="language-yaml">gemini:  model: "gemini-1.5-flash"  timeoutSeconds: 30performance:  blocksPerTick: 30  adaptiveGeneration: false
</code></pre></li>
</ul>
<h4>For gemini-1.5-pro (Default)</h4>
<ul>
<li>Good for servers with up to 30 concurrent players</li>
<li>Moderate impact on server performance during generation</li>
<li>Works well with default timeout (30 seconds)</li>
<li>Recommended settings:
<pre><code class="language-yaml">gemini:  model: "gemini-1.5-pro"  timeoutSeconds: 30performance:  blocksPerTick: 20  adaptiveGeneration: true
</code></pre></li>
</ul>
<h4>For gemini-2.5-pro-experimental</h4>
<ul>
<li>Best for servers with up to 15 concurrent players</li>
<li>Higher impact on server performance during generation</li>
<li>Requires increased timeout</li>
<li>Recommended settings:
<pre><code class="language-yaml">gemini:  model: "gemini-2.5-pro-experimental"  timeoutSeconds: 60performance:  blocksPerTick: 15  adaptiveGeneration: true  maxConcurrentGeneration: 1
</code></pre></li>
</ul>
<h2>Dynamic Model Selection</h2>
<p>For servers with varying player counts throughout the day, use dynamic model selection:</p>
<pre><code class="language-yaml">gemini:
  peakHoursModel: "gemini-1.5-flash"
  offPeakModel: "gemini-1.5-pro"
  peakHoursStart: "16:00"
  peakHoursEnd: "22:00"
</code></pre>
<p>This configuration automatically switches to the faster model during peak hours and the higher quality model during off-peak hours.</p>
<h2>Optimizing Dungeon Generation</h2>
<h3>Dungeon Size and Complexity</h3>
<pre><code class="language-yaml">generation:
  # Maximum number of rooms per dungeon
  maxRoomsPerDungeon: 15
  # Maximum room size (in blocks)
  maxRoomSize: 20
  # Maximum offset between rooms (in blocks)
  maxRoomOffset: 50
</code></pre>
<ul>
<li>Reducing <code>maxRoomsPerDungeon</code> creates smaller, less complex dungeons that generate faster</li>
<li>Lowering <code>maxRoomSize</code> limits the physical footprint of each room</li>
<li>Decreasing <code>maxRoomOffset</code> makes dungeons more compact</li>
</ul>
<h3>Generation Frequency</h3>
<pre><code class="language-yaml">generation:
  # Minimum distance (in blocks) between dungeons
  minDistanceBetweenDungeons: 500
  # Chance (0.0 to 1.0) that a suitable location will spawn a dungeon
  dungeonSpawnChance: 0.2
  # Maximum number of dungeons per region (16x16 chunk region)
  maxDungeonsPerRegion: 3
</code></pre>
<ul>
<li>Increasing <code>minDistanceBetweenDungeons</code> reduces overall dungeon density</li>
<li>Decreasing <code>dungeonSpawnChance</code> makes dungeon generation less frequent</li>
<li>Lowering <code>maxDungeonsPerRegion</code> prevents regions from becoming oversaturated</li>
</ul>
<h2>Optimizing Dungeon Collapse</h2>
<p>Dungeon collapse operations can be resource-intensive. Use these settings to manage their impact:</p>
<pre><code class="language-yaml">exploration:
  # Whether dungeons collapse after being fully explored
  collapseAfterExploration: true
  # Time (in hours) before a dungeon collapses after being fully explored
  collapseDelay: 24
</code></pre>
<ul>
<li>Setting <code>collapseAfterExploration</code> to <code>false</code> will prevent dungeons from collapsing automatically (may lead to world bloat)</li>
<li>Increasing <code>collapseDelay</code> spreads out collapse operations over a longer period</li>
<li>Use <code>/aid collapse &lt;dungeonId&gt;</code> administrative command during low-traffic periods to manually manage collapse operations</li>
</ul>
<h2>Database Optimization</h2>
<h3>SQLite vs MySQL</h3>
<p>For small servers (under 20 concurrent players), SQLite is sufficient:</p>
<pre><code class="language-yaml">database:
  type: sqlite
  file: "aidungeon.db"
</code></pre>
<p>For larger servers or networks with multiple server instances, MySQL is recommended:</p>
<pre><code class="language-yaml">database:
  type: mysql
  host: localhost
  port: 3306
  name: aidungeon
  user: aidungeon
  password: "your_secure_password"
</code></pre>
<h3>Connection Pooling</h3>
<p>The plugin uses HikariCP for efficient database connection pooling. For very large servers, you can customize these settings:</p>
<pre><code class="language-yaml">database:
  # Advanced connection pool settings (optional)
  maxPoolSize: 10
  connectionTimeout: 30000
  idleTimeout: 600000
  maxLifetime: 1800000
</code></pre>
<h2>Monitoring Performance</h2>
<h3>Debug Logging</h3>
<p>Enable specific debug logs to monitor performance-critical aspects:</p>
<pre><code class="language-yaml">debug:
  # Log dungeon generation steps
  logGeneration: true
  # Log API calls
  logApiCalls: true
  # Log database operations
  logDatabase: true
</code></pre>
<p>Be cautious with debug logging on production servers as it can increase disk I/O and log file size.</p>
<h3>Server Health Indicators</h3>
<p>Monitor these metrics to gauge AIDungeon's impact:</p>
<ol>
<li><strong>TPS (Ticks Per Second)</strong>: Should remain close to 20</li>
<li><strong>MSPT (Milliseconds Per Tick)</strong>: Should remain under 50ms</li>
<li><strong>Memory Usage</strong>: Watch for significant increases during dungeon operations</li>
<li><strong>Lag Spikes</strong>: Note if they correlate with dungeon generation or collapse</li>
</ol>
<h2>Server-Specific Configurations</h2>
<h3>Sample Configuration for Different Server Types</h3>
<h4>Small Survival Server (5-10 players)</h4>
<pre><code class="language-yaml">gemini:
  model: "gemini-2.5-pro-experimental"
  timeoutSeconds: 60
generation:
  dungeonSpawnChance: 0.3
  maxDungeonsPerRegion: 5
exploration:
  collapseDelay: 48
performance:
  blocksPerTick: 25
</code></pre>
<h4>Medium Faction Server (10-30 players)</h4>
<pre><code class="language-yaml">gemini:
  model: "gemini-1.5-pro"
  timeoutSeconds: 30
generation:
  dungeonSpawnChance: 0.2
  maxDungeonsPerRegion: 3
exploration:
  collapseDelay: 24
performance:
  blocksPerTick: 20
  adaptiveGeneration: true
</code></pre>
<h4>Large Network Server (30+ players)</h4>
<pre><code class="language-yaml">gemini:
  peakHoursModel: "gemini-1.5-flash"
  offPeakModel: "gemini-1.5-pro"
  peakHoursStart: "16:00"
  peakHoursEnd: "23:00"
  timeoutSeconds: 30
generation:
  dungeonSpawnChance: 0.15
  minDistanceBetweenDungeons: 800
performance:
  blocksPerTick: 15
  adaptiveGeneration: true
  maxConcurrentGeneration: 1
database:
  type: mysql
  # MySQL configuration
</code></pre>
<h2>Server Software Recommendations</h2>
<p>AIDungeon performs best on optimized server software:</p>
<ul>
<li><strong>Paper</strong>: Recommended for best performance</li>
<li><strong>Purpur</strong>: Good for servers with many custom mobs</li>
<li><strong>Spigot</strong>: Minimum supported platform</li>
</ul>
<h2>Hardware Recommendations</h2>
<p>For optimal performance with AIDungeon:</p>
<ul>
<li><strong>CPU</strong>: 4+ cores, emphasis on single-thread performance</li>
<li><strong>RAM</strong>: 4GB minimum, 8GB+ recommended</li>
<li><strong>Storage</strong>: SSD strongly recommended for database operations</li>
<li><strong>Network</strong>: Low-latency connection to Gemini API servers (for minimal API call delays)</li>
</ul>
<h2>Advanced Performance Tips</h2>
<ol>
<li><strong>Scheduled Restarts</strong>: Regular server restarts help keep memory usage in check</li>
<li><strong>Timings Analysis</strong>: Use <code>/timings</code> command to identify performance bottlenecks</li>
<li><strong>Pre-generation</strong>: Generate dungeons during low-traffic periods using the <code>/aid scan</code> command</li>
<li><strong>World Borders</strong>: Limit world size to prevent excessive chunk generation</li>
<li><strong>Entity Limits</strong>: If using custom mobs, limit other entities in the world</li>
<li><strong>Region File Cleanup</strong>: Periodically clear unused chunks to reduce world size</li>
</ol>
<h2>Performance Troubleshooting</h2>
<h3>Common Issues and Solutions</h3>
<ol>
<li>
<p><strong>Lag Spikes During Generation</strong></p>
<ul>
<li>Decrease <code>blocksPerTick</code> setting</li>
<li>Increase <code>maxConcurrentGeneration</code> to spread operations over more ticks</li>
<li>Enable <code>adaptiveGeneration</code></li>
</ul>
</li>
<li>
<p><strong>High Memory Usage</strong></p>
<ul>
<li>Reduce <code>maxDungeonsPerRegion</code> and <code>maxRoomsPerDungeon</code></li>
<li>Ensure regular garbage collection through server restarts</li>
<li>If using MySQL, check connection pool settings</li>
</ul>
</li>
<li>
<p><strong>Slow API Responses</strong></p>
<ul>
<li>Switch to a faster model during peak hours</li>
<li>Ensure good network connectivity to Google API servers</li>
<li>Verify your server location isn't geographically distant from Google's servers</li>
</ul>
</li>
<li>
<p><strong>Database Performance Issues</strong></p>
<ul>
<li>For large servers, migrate from SQLite to MySQL</li>
<li>Optimize MySQL server configuration</li>
<li>Add indexes to frequently queried fields</li>
</ul>
</li>
</ol>
<p>By carefully tuning these settings, you can find the optimal balance between rich dungeon experiences and server performance for your specific Minecraft community.</p></body></html><!--EndFragment-->
</body>
</html>

# Troubleshooting

This guide addresses common issues that may arise when using the AIDungeon plugin and provides solutions to help you resolve them.

## Startup Issues

### Plugin Fails to Load

**Symptoms**: Server console shows errors during startup, AIDungeon commands don't work.

**Possible Causes and Solutions**:

1. **Incorrect Java Version**
   - **Error**: `Unsupported major.minor version` or `class file version` errors
   - **Solution**: Ensure you're using Java 21 or higher. Check with: `java -version`

2. **Missing Dependencies**
   - **Error**: `NoClassDefFoundError` or `ClassNotFoundException`
   - **Solution**: Verify you're using Spigot 1.21.5+ or a compatible fork

3. **Plugin JAR Corruption**
   - **Error**: `Invalid plugin.yml` or zip file errors
   - **Solution**: Re-download the plugin JAR file

4. **Incompatible Server Version**
   - **Error**: `This server is running X but the plugin requires Y`
   - **Solution**: Update your server to a supported version (1.21.5+)

## Configuration Issues

### Database Connection Failures

**Symptoms**: Plugin enables but console shows database errors.

**Possible Causes and Solutions**:

1. **Invalid MySQL Credentials**
   - **Error**: `Access denied for user` or `Communications link failure`
   - **Solution**: Check username, password, and database name in config.yml
   - **Solution**: Ensure the MySQL user has appropriate permissions

2. **MySQL Server Unavailable**
   - **Error**: `Connection refused` or `Connection timed out`
   - **Solution**: Verify MySQL server is running and accessible from your Minecraft server
   - **Solution**: Check firewall settings if MySQL is on a different machine

3. **SQLite File Permission Issues**
   - **Error**: `Failed to open database file` or `Permission denied`
   - **Solution**: Ensure the server process has write permissions to the plugins directory
   - **Solution**: Check if antivirus software is blocking file operations

4. **Database File Corruption**
   - **Error**: `Database disk image is malformed`
   - **Solution**: Stop the server, remove the SQLite database file, and restart

### Gemini API Issues

**Symptoms**: Dungeons generate with basic layouts, fallback generation is used.

**Possible Causes and Solutions**:

1. **Missing or Invalid API Key**
   - **Error**: `No Gemini API key provided` or `Gemini API request failed with status code: 403`
   - **Solution**: Check if you've added a valid API key in the config.yml file
   - **Solution**: Verify the API key in Google AI Studio dashboard

2. **API Quota Exceeded**
   - **Error**: `Gemini API request failed with status code: 429`
   - **Solution**: Check your quota usage in Google AI Studio
   - **Solution**: Consider upgrading your API plan

3. **Network Connectivity Issues**
   - **Error**: `Connection timed out` or `Unable to resolve host`
   - **Solution**: Verify your server can access external APIs
   - **Solution**: Check if a firewall is blocking outbound connections

4. **API Timeout Issues**
   - **Error**: `Timeout waiting for Gemini API response`
   - **Solution**: Increase `timeoutSeconds` in the config (especially for gemini-2.5-pro-experimental)
   - **Solution**: Switch to a faster model during peak times

## Dungeon Generation Issues

### Dungeons Not Spawning

**Symptoms**: No dungeons appear in the world despite exploration.

**Possible Causes and Solutions**:

1. **Low Spawn Chance**
   - **Solution**: Increase `dungeonSpawnChance` in the config
   - **Solution**: Check biome weights for your world's predominant biomes

2. **Dungeon Density Limits**
   - **Solution**: Check if you've reached `maxDungeonsPerRegion` limit
   - **Solution**: Explore new areas further from existing dungeons

3. **Player Presence during Generation**
   - **Solution**: Dungeons won't generate when players are nearby (to avoid seeing the generation)
   - **Solution**: Use `/aid pending` to check for locations awaiting generation
   - **Solution**: Have players explore an area, then leave it for a while

4. **World Type or Dimension Issues**
   - **Solution**: Verify `allowInOtherDimensions` is true if trying to generate in Nether/End
   - **Solution**: Some custom world types may not be compatible

### Malformed Dungeons

**Symptoms**: Dungeons appear but have missing rooms, floating blocks, or disconnected sections.

**Possible Causes and Solutions**:

1. **Complex Terrain Interactions**
   - **Solution**: Adjust `maxRoomOffset` to reduce spread between rooms
   - **Solution**: Enable debug logging to check for terrain-related errors

2. **Generation Interruptions**
   - **Solution**: Check if there were server crashes during generation
   - **Solution**: Ensure TPS was stable during generation

3. **Conflicting Plugins**
   - **Solution**: Test for conflicts with other world generation or terrain modification plugins
   - **Solution**: Disable suspect plugins and test again

### Dungeon Collapse Issues

**Symptoms**: Dungeons don't collapse properly after exploration.

**Possible Causes and Solutions**:

1. **Collapse Feature Disabled**
   - **Solution**: Check if `collapseAfterExploration` is set to true

2. **Collapse Delay Not Elapsed**
   - **Solution**: Verify `collapseDelay` setting and wait the configured time
   - **Solution**: Use `/aid collapse <dungeonId>` to force collapse

3. **Plugin Reload or Server Restart**
   - **Solution**: Scheduled collapses might be lost on plugin reload
   - **Solution**: Manually trigger collapse with `/aid collapse <dungeonId>`

4. **Performance Throttling**
   - **Solution**: The plugin limits concurrent collapses; check for a backlog
   - **Solution**: Adjust `maxConcurrentCollapses` if needed

## Boss and Mob Issues

### Custom Mobs Not Spawning

**Symptoms**: Dungeons use vanilla mobs instead of configured custom mobs.

**Possible Causes and Solutions**:

1. **Custom Mob Plugin Not Detected**
   - **Solution**: Verify the specified plugin (MythicMobs, etc.) is installed and enabled
   - **Solution**: Check plugin load order; custom mob plugins should load before AIDungeon

2. **Incorrect Mob IDs**
   - **Solution**: Double-check mob IDs in the configuration match exactly with the mob plugin
   - **Solution**: Enable `logCustomMobs` in debug settings to see resolution attempts

3. **Theme/Biome Mismatch**
   - **Solution**: Ensure mobs are configured for the correct biome and dungeon theme
   - **Solution**: Add appropriate themes to the mob configuration

4. **Plugin Version Incompatibility**
   - **Solution**: Update custom mob plugins to versions compatible with your server

### Boss Behavior Issues

**Symptoms**: Bosses don't use abilities or behave incorrectly.

**Possible Causes and Solutions**:

1. **Ability Configuration**
   - **Solution**: Check ability cooldowns and triggers in the mob plugin's configuration
   - **Solution**: Adjust `abilityCooldown` in bosses section of config

2. **Entity Limitations**
   - **Solution**: Some abilities may be constrained by vanilla entity limitations
   - **Solution**: Verify your mob plugin can override vanilla AI for the base entity type

3. **Performance Throttling**
   - **Solution**: Boss abilities might be throttled during server lag
   - **Solution**: Consider simplifying boss mechanics if server struggles to handle them

## Command and Permission Issues

### Commands Not Working

**Symptoms**: Commands return "Unknown command" or don't function as expected.

**Possible Causes and Solutions**:

1. **Plugin Not Enabled**
   - **Solution**: Check the server console to verify AIDungeon loaded successfully
   - **Solution**: Try `/plugins` to see if AIDungeon is listed

2. **Command Syntax**
   - **Solution**: Ensure you're using the correct command format
   - **Solution**: Try `/aid help` to see available commands

3. **Permission Issues**
   - **Solution**: Check if you have the required permissions
   - **Solution**: Try running commands as server operator (OP)

### Permission Issues

**Symptoms**: "You don't have permission" errors when using commands.

**Possible Causes and Solutions**:

1. **Missing Permissions**
   - **Solution**: Grant the required permission node
   - **Solution**: For admin commands, grant `aidungeon.admin` or specific permission nodes

2. **Permission Plugin Conflicts**
   - **Solution**: Check for conflicts with permission plugins
   - **Solution**: Try temporarily OPing the user to test if it's a permission issue

3. **Incorrect Permission Syntax**
   - **Solution**: Double-check the format of the permission node
   - **Solution**: Refer to the [[Admin Commands](https://claude.ai/chat/commands.md)](./commands.md) page for permission nodes

## Performance Issues

### Lag During Dungeon Generation

**Symptoms**: Server lag spikes when dungeons are being generated.

**Possible Causes and Solutions**:

1. **Block Placement Rate**
   - **Solution**: Lower `blocksPerTick` in the performance section
   - **Solution**: Enable `adaptiveGeneration` to throttle during high server load

2. **Concurrent Generation**
   - **Solution**: Set `maxConcurrentGeneration` to 1
   - **Solution**: Space out dungeon generation using scheduled scans

3. **Complex Dungeons**
   - **Solution**: Reduce `maxRoomsPerDungeon` and `maxRoomSize`
   - **Solution**: Use a faster AI model (gemini-1.5-flash) during peak hours

### Memory Usage Issues

**Symptoms**: Increasing memory usage over time, possibly leading to crashes.

**Possible Causes and Solutions**:

1. **Uncollapsed Dungeons**
   - **Solution**: Ensure `collapseAfterExploration` is enabled
   - **Solution**: Manually collapse unused dungeons with `/aid collapse`

2. **Database Growth**
   - **Solution**: Monitor database size, especially for SQLite
   - **Solution**: Consider periodic cleanup of very old dungeon data

3. **Memory Leaks**
   - **Solution**: Ensure you're using the latest version of the plugin
   - **Solution**: Monitor memory usage patterns and report persistent issues

## Logging and Diagnostics

### Enabling Debug Logging

To help diagnose issues, enable debug logging in the config:

```yaml
debug:
  # Enable debug logging
  enabled: true
  # Log dungeon generation steps
  logGeneration: true
  # Log API calls
  logApiCalls: true
  # Log database operations
  logDatabase: true
  # Log custom mob resolution
  logCustomMobs: true
```

After enabling debug logging:
1. Restart the server or reload the plugin
2. Reproduce the issue
3. Check the server log for detailed information
4. Disable debug logging when finished to avoid log file bloat

### Reading Log Files

Key information to look for in logs:

1. **Error messages**: Lines containing "ERROR" or "SEVERE"
2. **Dungeon generation events**: Messages about dungeon creation or API calls
3. **Database queries**: Information about database operations
4. **Custom mob resolution**: Details about mob plugin integration

### Collecting Diagnostics for Support

When seeking help, provide:

1. **Plugin version**: Output of `/version AIDungeon`
2. **Server information**: Version, platform (Paper, Spigot, etc.)
3. **Relevant log excerpts**: Errors and context around them
4. **Configuration**: Your `config.yml` file (with API key removed)
5. **Steps to reproduce**: Clear sequence of actions that trigger the issue

## Getting Additional Support

If you can't resolve an issue using this guide:

1. **Check for Updates**: Ensure you're using the latest version of AIDungeon
2. **Community Forums**: Post on the SpigotMC resource discussion
3. **GitHub Issues**: Report bugs on the official GitHub repository
4. **Discord Support**: Join the community Discord for direct assistance

Remember to provide detailed information about your issue, including logs and configuration, when seeking help.