# Welcome to the Youre in Grave Danger wiki!
This wiki is made for modpack makers and server admins and so on to get a greater understanding of how to customize the mod to their liking

## Config file
Config file located in `config/yigd.toml`
```toml
# Here you can customize everything about the graves
[graveSettings]
generateGraves = true                                # Should graves generate or not?
retrievalType = "ON_USE"                             # How should you retrieve your items? Options available are ON_USE, ON_SNEAK, ON_STAND, and ON_BREAK
dropType = "IN_INVENTORY"                            # Where items from grave will end up. Options available are IN_INVENTORY and ON_GROUND
dropPlayerHead = false                               # If true, players will drop their heads when killed, and they will end up in graves if they are not disabled
dropGraveBlock = false                               # If true, the grave will drop as a block when you retrieve your items
requireGraveItem = false                             # If true, graves won't generate on their own, but will be placed from the player inventory if there is one in the players inventory. Unless items will be dropped normally
generateEmptyGraves = false                          # If true graves will generate even if player have no items equipped or any xp when they die. An empty grave will generate
ignoreSpawnProtection = true                         # Should spawn protection be ignored when claiming/retrieving graves?
priority = "GRAVE"                                   # What inventory should keep it's layout. Options available are GRAVE and INVENTORY. If set to INVENTORY, items will simply be added on top of existing inventory from grave. Will sync to server
deleteEnchantments = ["minecraft:vanishing_curse"]   # Here you can specify which enchantments should be destroyed on death. Works without graves as well. Here you can add soulbound enchantments if they generate in both your inventory and grave.
soulboundEnchantments = ["yigd:soulbound"]           # Here you can specify which enchantments should be kept after death. All enchantments will work
applyBindingCurse = true                             # If graves should detect and place curse of binding in your inventory in a balanced way
trySoft = true                                       # If true, grave will first try to generate based on a block whitelist (defaulted to air, water and lava). This way you will easier be able to retrieve your grave as it's not inclosed in a lot of blocks in case you suffocated in a wall to death
tryStrict = true                                     # If true, this will run if trySoft whitelist failed, or if it's disabled. Will place the grave on first best block that does not match any block in the blacklist (defaulted to only bedrock)
blacklistDimensions = []                             # Here you add dimension IDs that graves are not allowed to spawn inside. You can find the dimension ID next to the dimension name in the top left of your F3 screen
graveInVoid = true                                   # If true, you will not lose all your items when you fall into the void. If false, your grave will simply not generate when you fall out of the world (grave will still generate with kill command)
ignoreDeathTypes = []                                # Here you can add death sources that should provide no grave being generated if a player is killed by this source. 
graveSpawnHeight = 2                                 # When you fall into the void and if graveInVoid is set to true, this will decide which y level your grave will attempt to spawn at
lastResort = "DROP_ITEMS"                            # If both trySoft and tryStrict will fail, or are disabled, this will decide what will happen to your items. Options available are DROP_ITEMS and SET_GRAVE (where the grave will replace whatever block you died at with a grave, no matter where you died)
putXpInGrave = true                                  # If false, XP will drop outside the grave, and the grave itself will contain no XP
defaultXpDrop = false                                # If true, the XP dropped will follow the same rules as vanilla XP drops
xpDropPercent = 50                                   # If defaultXpDrop is false, this will decide how many percent of your old XP you'll get back. Works with graves disabled as well.
tellDeathPos = true                                  # If the mod should tell players where their grave was generated

# Configs that will handle grave robbing mechanic
[graveSettings.graveRobbing]
enableRobbing = true                                 # If set to true, graves can not only be retrieved by grave owner, but also other players
onlyMurderer = false                                 # If set to true, will let the killer of the player be able to rob the grave. enableRobbing must be set to true for this to work
afterTime = 1                                        # If enableRobbing is set to true, this will decide after how long the grave can be robbed. This way the grave owner will sort of be on a timer to get back to their grave
timeType = "HOURS"                                   # A time unit for the grave robbing timer (afterTime).
robPriority = "INVENTORY"                            # Same effect as the normal priority config, except this is applied when robbing graves. This way your inventory can prioritize the grave inventory when the grave is yours, and otherwise just add the dead player's items to your inventory. Will sync with server

# Configs that can determine if graves are on a timer and can despawn
[graveSettings.graveDeletion]
canDelete = false                                    # If true, graves will despawn after [afterTime] [timeType] (Defaulted to 1 hour)
afterTime = 1                                        # Time until grave will despawn. Measured in [tymeType]
timeType = "HOURS"                                   # Time unit used by afterTime to decide how long until graves despawn
dropInventory = false                                # If true, grave will drop it's inventory/contents when expiring

# Will handle possible items from being deleted from the grave on death.
[graveSettings.itemLoss]
enableLoss = false                                   # If true, items can be destroyed from the grave
ignoreSoulboundItems = true                          # If true, soulbound items will not be tested for deletion. If false they will
affectStacks = false                                 # If true, entire stacks will be cleared. If false, only one item will disappear
usePercentRange = false                              # If true, range of items tested for deletion will be based on a percentage of slots in your inventory with items in them. Not total amount of items
lossRangeFrom = 0                                    # Lower limit of how many items/stacks can be tested for deletion
lossRangeTo = 5                                      # Upper limit of how many items/stacks can be tested for deletion. If less than the lower limit, the lower limit will always be tested. If not a random amount between lower and upper range will.
percentChanceOfLoss = 100                            # When a item/stack is tested for deletion, this will decide the probability of the item being deleted. Default to 100% (always delete)

# Will handle if a block should be placed under the grave in some occations and what block
[graveSettings.blockUnderGrave]
generateBlockUnder = true                            # If true, a block will generate as a support block under the grave if the block under the grave would match a block whitelist (defaulted to air, water, and lava)
inOverWorld = "minecraft:cobblestone"                # What block should generate under the grave in the overworld. Depends on generateUnderBlock
inNether = "minecraft:soul_soil"                     # What block should generate under the grave in the nether. Depends on generateUnderBlock
inTheEnd = "minecraft:end_stone"                     # What block should generate under the grave in the end. Depends on generateUnderBlock
inCustom = "minecraft:dirt"                          # What block should generate under the grave in custom dimensions (dimensions that are neither the overworld, nether nor the end). Depends on generateUnderBlock

# This can also be refered to as client config since most of this is only used on the client. It will handle how graves render
[graveSettings.graveRenderSettings]
useRenderFeatures = true                             # If false, graves will use a static model. May be used if there are a lot of graves causing lag
renderGraveSkull = true                              # If grave owners skull will be rendered on the grave or not
renderGraveOwner = true                              # If grave owners name will be rendered on the grave or not
textShadow = true                                    # If true, grave text will render with a "shadow"
adaptRenderer = false                                # If bottom grave layer should be cloaked by the texture of the block under the grave. If the block is transparent, it'll act as an overlay texture. Else it'll look like the texture's replaced
glowingGrave = true                                  # If true on both client and server, graves will render completely white and through blocks when not close to the player. Distance can be configured
glowMinDistance = 0                                  # Sets the radius of in which graves will now "glow", if it can "glow"
glowMaxDistance = 10                                 # Render distance for glowing effect. You have to be this many blocks or closer for it to take effect

# Config not really related to the graves
[utilitySettings]
soulboundEnchant = true                              # If true, the mod will load with a custom soulbound enchantment. Requires restart if changed
deathSightEnchant = false                            # If  true, the mod will load with a helmet enchantment which will make all graves always render with the glowing effect.
teleportScroll = false                               # If true, the mod will load with the Scroll of Return item, which will teleport you to your last grave when used

# Configs for the scroll item. By default it will not be loaded
[utilitySettings.scrollItem]
scrollType = "DISABLED"                              # What scroll type should be used. DISABLED: the item will not be registred. INFO_SCROLL: The scroll will give info about your grave. SCROLL_OF_RETURN: The scroll will teleport you back to your grave
retrieveOnRespawn = true                             # Weather or not the scroll should be given to you when you respawn (after you died)

# Config for enabling or disabling commands for everyone
[commandToggles]
retrieveGrave = true                                 # Enable the /yigd restore command
robGrave = true                                      # Enable the /yigd rob command
selfView = true                                      # Enable the /yigd grave command for non OPs
adminView = true                                     # Enable the /yigd grave [user] command for OPs
moderateGraves = true                                # Enable the /yigd moderate command
```
<details>
<summary>
Damage sources
</summary>
Following are valid to write in <code>graveSettings.ignoreDeathTypes</code>

<pre><code>inFire
lightningBolt
onFire
lava
hotFloor
inWall
cramming
drown
starve
cactus
fall
flyIntoWall
outOfWorld
generic
magic
wither
anvil
fallingBlock
dragonBreath
dryout
sweetBerryBush
freeze
fallingStalactite
stalagmite</code></pre>
</details>

## Datapack tags
Datapack files can be added with datapacks. If you want files to be loaded at all worlds I would suggest using kubejs, openloader or paxi, or any other mod that will add a global data/datapack folder

### Soft Whitelist
This will define the whitelist of blocks used in `graveSettings.trySoft`. Located at `data/yigd/tags/blocks/soft_whitelist.json`. Used like a normal minecraft tag file

### Replace blacklist
This will define the blacklist of blocks used in `graveSettings.tryStrict`. Located at `data/yigd/tags/blocks/replace_blacklist.json`. Used like a normal minecraft tag file

### Support Replace Whitelist
This will define the whitelist of blocks used in `graveSettings.blockUnderGrave`. Located at `data/yigd/tags/blocks/support_replace_whitelist.json`. Used like a normal minecraft tag file

### Force Item Slots
This will define which items should try and lock to a specific armor slot. On death this will cause said item to be prioritized to the inventory slot it was last seen in.
This will only work for armor slots and can be used with Cammie's Wearable Backpacks mod. (Any other items will work as well but this is the recommended use).
Tag file can be found/edited at `data/yigd/tags/items/force_item_slot.json`

### Soulbound Items
If there are any items that should be using the soulbound trait at all times no matter enchantment, they can be added here. Tag can be found/edited at `data/yigd/tags/items/soulbound_item.json`

### Random Delete Blacklist
If the config graveSettings.itemLoss is enabled, items in this tag will be unaffected by the random delete. Empty by default. To not lose too much valuables you can add these items here (shulker boxes, backpacks, and similar items)

## Custom datapack files
These files are added to datapacks. The information about datapack tags applies to this in a similar manner

### Graveyard
With this feature you can specify a number of coordinates that your grave will spawn at if possible, no matter where you die. When you die these coordinates are checked, and if any of them are empty, your grave will generate there. If all coordinates are occupied by a block, normal grave spawning rules will be applied (where you died). With this you can build a public graveyard where all dead player graves will end up at. File for customizing this feature should be created in `data/yigd/custom/graveyard.json`.
These coordinates are specific to the overworld. Graveyard will and can not attempt to spawn in any other dimension
The structure of the json should look something like this:
```json
{
    "point2point": false,
    "coordinates": [
        {
            "direction": "NORTH",
            "x": 235,
            "y": 71,
            "z": 14
        },
        {
            "direction": "EAST",
            "x": 237,
            "y": 71,
            "z": 14
        },
        {
            "direction": "WEST",
            "x": 239,
            "y": 71,
            "z": 14
        },
        ...
    ]
}
```
Setting `point2point` to `true` will cause graves to generate on every empty block between the two first given coordinates. 
Otherwise you can add as many coordinates as you want to generate as many graves in a graveyard as possible.
The `direction` field is optional. If not included graves will generate the same direction as you were facing on death. The corresponding value can be any of `NORTH`, `WEST`, `SOUTH`, or `EAST`, and has to be in full capitals.

### Grave
Since resource packs does not work on servers, you can instead place your `grave.json` file in your `data/yigd/custom` folder, to use its hitbox. This will only sync the hitbox for people who are using the same hitbox as the server. This will not force users to use this hitbox on their clients. By default this hitbox is empty, which should result in all client hitboxes working without any lag or issues.



If you have any further questions, you can join my [discord server](https://discord.gg/GyrfpAVH3Q), or find any alternative way of asking me