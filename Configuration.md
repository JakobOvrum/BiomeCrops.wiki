*BiomeCrops* aims to enable complete customization of the circumstances under which plants can grow, including plants from mods.

Configuration is performed by editing files in the `BiomeCrops` configuration directory, which will be created in the `config` directory and automatically populated upon first launching the game with the mod installed. There are two kinds of configuration files; the main configuration file for global settings, and the rule definition files.

## Main Configuration
The main configuration file `main.cfg` (in `config/BiomeCrops`) contains general settings.

#### `dumpCropBiomeInfo`
Boolean whether or not to dump at startup a list of plants and the biomes in which they can grow. The list will be written to a file `dumps/biomecrops.csv` (which isn't actually in CSV format yet, as of the time of writing). This list can be helpful for inspecting exactly which biomes the configured plants can grow in.

#### `generateVanillaExample`
Boolean whether or not to generate example rule definitions for vanilla plants in `vanilla.cfg`. The file will only be written if it doesn't already exist, so it's safe to edit. To regenerate the file, simply delete it or rename it.

#### `warnUnconfiguredPlantGrowth`
Boolean whether or not to print warnings about growth events fired for plants not configured in any of the rule definitions. This can be useful for identifying whether or not a plant is supported by *AppleCore*/*BiomeCrops* when support cannot be accurately determined by the `/bc info` [[chat command|Chat Commands]].

## Rule Definitions
Rule definitions will be read from all other files in the configuration directory; these files can have any name. Each category in a definition file corresponds to one set of rules. The name of the category can be anything, and the properties are as follows.

#### `blockNames`
List of the block names of the plants to be configured by this set of rules. To find the name of a plant block, use the `/bc info` [[chat command|Chat Commands]] or use a tool like the block dump feature from *NotEnoughItems*. Names of non-existing blocks will raise an error in the log but won't prevent the ruleset from functioning, so the same set of rules can be used even if it includes names of blocks in mods that are not installed.

#### `biomeTypes`
List of [[biome types|Biome Types]]. Plants in the ruleset can grow in all biomes with *any one of* these types, as long as the biome doesn't also have a type listed in `rejectBiomeTypes`.

#### `rejectBiomeTypes`
List of [[biome types|Biome Types]]. Plants in the ruleset can't grow in biomes with these types, even if the biomes also have a type listed in `biomeTypes`.

#### `additionalBiomes`
List of biome names. Plants in the ruleset can grow in these biomes regardless of the biomes' types. Biome names are case sensitive.

#### `filterBiomes`
List of biome names. Plants in the ruleset can't grow in these biomes regardless of of the biomes' types. Biome names are case sensitive. Plants will *not* grow in biomes listed in both `additionalBiomes` and `filterBiomes`.

#### `requireDirectSunlight`
Boolean whether or not plants in the ruleset require direct sunlight to grow. When `true`, the plant will only grow if it has direct sight of the sky, and won't grow at night.
