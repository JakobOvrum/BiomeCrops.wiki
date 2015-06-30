*BiomeCrops* currently has one chat command to help with configuration. When looking at a plant block, type `/bc info` or `/biomecrops info` to display the name of the block that can be used in a `blockNames` list. The name is displayed in one of three colors, which mean the following:

#### Green

Blocks with this color are definitely supported.

#### Red

Blocks with this color are definitely *not* supported. If the block is a plant that you feel should be supported, have a look at [the AppleCore issue tracker](https://github.com/squeek502/AppleCore/issues) to see if the issue is already reported. It might be prudent to also search closed issues. If you're certain the issue hasn't been reported before, please file a new issue with the information from `/bc info` command, including the colors.

#### Yellow

Blocks with this color *might* be supported. You can either try adding it to a ruleset and see if it follows the rules, or you could enable [[this option|Configuration#warnunconfiguredplantgrowth]] in `main.cfg`, remove the block from all rulesets, stand around the plant block for a while, then watch the log for warnings. If there are no warnings, the block is not supported. If you'd like to file an issue, please follow the same procedure described for red blocks.

### For Developers

Blocks in green are of a class explicitly supported by AppleCore, or a class derived from one *without* overriding `updateTick`. Blocks in yellow are of a class type derived from one of the explicitly supported classes, but overrides `updateTick`; whether the block is still supported or not can be determined [from these instructions](https://github.com/squeek502/AppleCore/wiki/Integrating-plants-with-AppleCore). Blocks in red are of a class not (yet) supported by AppleCore.

If a block is shown in yellow but you *know* the block has manual AppleCore support by the mod it belongs to, please file an issue to [the BiomeCrops issue tracker](https://github.com/JakobOvrum/BiomeCrops/issues) so it can be added to the list of known supported blocks.
