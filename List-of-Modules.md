The following list is a full list of modules known to JAOPCA. Each entry includes its origin, versions, name, dependencies, and the item entries it has. The item entries will be listed in JAOPCACustom format, with blacklist omitted.  
## AbyssalCraft
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: abyssalcraft  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    [
        {
            "name": "crystalFragment",
            "type": "item"
        },
        {
            "name": "crystalShard",
            "type": "item"
        },
        {
            "name": "crystalAbyss",
            "prefix": "crystal",
            "type": "item"
        },
        {
            "name": "crystalCluster",
            "type": "block",
            "properties": {
                "hardness": {
                    "function": "constant",
                    "value": 0.4
                },
                "resistance": {
                    "function": "constant",
                    "value": 0.8
                },
                "light_opacity": {
                    "function": "constant",
                    "value": 0
                },
                "sound_type": "glass",
                "bounding_box": [0.2, 0, 0, 0, 0.7, 0.8],
                "harvest_tool": "pickaxe",
                "harvest_level": 3,
                "full": false,
                "opaque": false
            },
            "skip": true
        }
    ]
]
```
</p></details>

## Applied Energistics
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: appliedenergistics  
Module Dependencies: Dust  

## Avaritia
Added By: JAOPCASingularities  
Versions: 1.10.2, 1.11.2  
Module Name: avaritia  
Module Dependencies: Block  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    {
        "name": "singularity",
        "type": "item",
        "ore_types": ["ingot", "ingot_oreless", "gem", "gem_oreless", "dust"],
        "properties": {
            "rarity": "uncommon",
            "_comment0": "Note that this property is not read by JAOPCACustom",
            "item_class": "thelm.jaopca.singularities.ItemSingularityBase"
        }
    }
]
```
</p></details>

## Block
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: block  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    {
        "name": "block",
        "type": "block",
        "ore_types": ["ingot", "ingot_oreless", "gem", "gem_oreless", "dust"]
    }
]
```
</p></details>

## Buildcraft Ore Processing
Added By: JAOPCA  
Versions: 1.11.2  
Module Name: buildcraftoreprocessing  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    [
        {
            "name": "searingMolten",
            "type": "fluid",
            "properties": {
                "temperature": {
                    "function": "constant",
                    "value": 1300
                },
                "fill_sound": "minecraft:item.bucket.fill_lava",
                "empty_sound": "minecraft:item.bucket.empty_lava",
                "material": "lava"
            }
        },
        {
            "name": "hotMolten",
            "type": "fluid",
            "properties": {
                "temperature": {
                    "function": "constant",
                    "value": 800
                },
                "fill_sound": "minecraft:item.bucket.fill_lava",
                "empty_sound": "minecraft:item.bucket.empty_lava",
                "material": "lava"
            }
        },
        {
            "name": "coolMolten",
            "type": "fluid",
            "properties": {
                "fill_sound": "minecraft:item.bucket.fill_lava",
                "empty_sound": "minecraft:item.bucket.empty_lava",
                "material": "lava"
            }
        }
    ]
]
```
</p></details>

## Custom
Added By: JAOPCACustom  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: custom  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    //custom
]
```
</p></details>

## Coin
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: coin  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    {
        "name": "coin",
        "type": "item",
        "ore_types": ["ingot", "ingot_oreless"]
    }
]
```
</p></details>

## Dust
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: dust  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    {
        "name": "dust",
        "type": "item",
        "ore_types": ["ingot", "ingot_oreless", "gem", "gem_oreless"]
    }
]
```
</p></details>

## Embers
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: embers  
Module Dependencies: Molten  

## Ender IO
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: enderio  
Module Dependencies: Dust  

## Ex Nihilo Adscensio
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2  
Module Name: exnihiloadscensio  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    {
        "name": "piece",
        "type": "item"
    },
    {
        "name": "hunk",
        "type": "item"
    }
]
```
</p></details>

## Ex Nihilo Creatio
Added By: JAOPCA  
Versions: 1.12.2  
Module Name: exnihilocreatio  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    {
        "name": "piece",
        "type": "item"
    },
    {
        "name": "hunk",
        "type": "item"
    }
]
```
</p></details>

## Ex Nihilo Omnia (Main)
Added By: JAOPCA  
Versions: 1.10.2  
Module Name: exnihiloomnia  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    {
        "name": "oreCrushed",
        "type": "item"
    },
    {
        "name": "orePowdered",
        "type": "item"
    },
    {
        "name": "oreSand",
        "type": "block",
        "properties": {
            "hardness": {
                "function": "constant",
                "value": 0.6
            },
            "material": "sand",
            "sound_type": "ground",
            "fallable": true
        }
    },
    {
        "name": "oreFine",
        "type": "block",
        "properties": {
            "hardness": {
                "function": "constant",
                "value": 0.6
            },
            "material": "sand",
            "sound_type": "snow",
            "fallable": true
        }
    }
]
```
</p></details>

## Ex Nihilo Omnia (Ender)
Added By: JAOPCA  
Versions: 1.10.2  
Module Name: exnihiloomniaender  
Module Dependencies: Ex Nihilo Omnia (Main)  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    {
        "name": "oreEnderBroken",
        "type": "item"
    },
    {
        "name": "oreEnderGravel",
        "type": "block",
        "properties": {
            "hardness": {
                "function": "constant",
                "value": 0.6
            },
            "material": "sand",
            "sound_type": "ground",
            "fallable": true
        }
    }
]
```
</p></details>

## Ex Nihilo Omnia (Nether)
Added By: JAOPCA  
Versions: 1.10.2  
Module Name: exnihiloomnianether  
Module Dependencies: Ex Nihilo Omnia (Main)  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    {
        "name": "oreNetherBroken",
        "type": "item"
    },
    {
        "name": "oreNetherGravel",
        "type": "block",
        "properties": {
            "hardness": {
                "function": "constant",
                "value": 0.6
            },
            "material": "sand",
            "sound_type": "ground",
            "fallable": true
        }
    }
]
```
</p></details>

## Ex Nihilo Omnia (Overworld)
Added By: JAOPCA  
Versions: 1.10.2  
Module Name: exnihiloomniaoverworld  
Module Dependencies: Ex Nihilo Omnia (Main)  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    {
        "name": "oreBroken",
        "type": "item"
    },
    {
        "name": "oreGravel",
        "type": "block",
        "properties": {
            "hardness": {
                "function": "constant",
                "value": 0.6
            },
            "material": "sand",
            "sound_type": "ground",
            "fallable": true
        }
    }
]
```
</p></details>

## Fence
Added By: JAOPCAAdditions  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: fence  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    {
        "name": "fence",
        "type": "block",
        "ore_types": ["ingot", "ingot_oreless", "gem", "gem_oreless"],
        "properties": {
            "hardness": {
                "function": "constant",
                "value": 5
            },
            "resistance": {
                "function": "constant",
                "value": 10
            },
            "light_opacity": {
                "function": "constant",
                "value": 0
            },
            "material": "iron",
            "sound_type": "metal",
            "full": false,
            "opaque": false,
            "_comment0": "Note that this property is not read by JAOPCACustom",
            "block_class": "thelm.jaopca.additions.modules.ModuleFence$BlockFenceBase"
        }
    }
]
```
</p></details>

## FuturePack
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: futurepack  
Module Dependencies: Dust  

## Gear
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: gear  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    {
        "name": "gear",
        "type": "item",
        "ore_types": ["ingot", "ingot_oreless", "gem", "gem_oreless"]
    }
]
```
</p></details>

## Immersive Engineering
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: immersiveengineering  
Module Dependencies: Dust  

## IndustrialCraft
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: industrialcraft  
Module Dependencies: Dust  
Item Entries:
<details><summary>Click to expand</summary><p>

```json
[
    [
        {
            "name": "crushed",
            "type": "item"
        },
        {
            "name": "purified",
            "type": "item"
        }
    ],
    [
        {
            "name": "dustTiny",
            "type": "item",
            "ore_types": ["ingot", "ingot_oreless", "gem", "gem_oreless"],
            "skip": "(when TechReborn is loaded)"
        }
    ]
]
```
</p></details>

## Magneticraft
Added By: JAOPCA  
Versions: 1.10.2, 1.12.2  
Module Name: magneticraft  
Item Entries (1.10.2):
<details><summary>Click to expand</summary><p>

```json
[
    [
        {
            "name": "crushedOre",
            "type": "item"
        },
        {
            "name": "pebbles",
            "type": "item"
        }
    ]
]
```
</p></details> 

　  
Item Entries (1.12.2):
<details><summary>Click to expand</summary><p>

```json
[
    [
        {
            "name": "rockyChunk",
            "type": "item"
        },
        {
            "name": "chunk",
            "type": "item"
        }
    ]
]
```
</p></details>

## Mekanism
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: mekanism  
Module Dependencies: Dust  

## Molten
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: molten

## Nugget
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: nugget  

## Ore Chunks
Added By: JAOPCAOreChunks  
Versions: 1.10.2, 1.12.2  
Module Name: orechunks  

## Plate
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: plate  

## Powered Thingies
Added By: JAOPCA  
Versions: 1.12.2  
Module Name: poweredthingies  
Module Dependencies: Dust  

## Railcraft
Added By: JAOPCA  
Versions: 1.10.2  
Module Name: railcraft  
Module Dependencies: IndustrialCraft  

## Sky Resources
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: skyresources  

## Stick
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: stick  

## Tech Reborn
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: techreborn  
Module Dependencies: Dust  

## Thermal Expansion
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: thermalexpansion  
Module Dependencies: Dust  

## Thermal Foundation
Added By: JAOPCAAdditions  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: thermalfoundation  

## Tinker's Construct
Added By: JAOPCA  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: tinkersconstruct  
Module Dependencies: Molten  

## Wall
Added By: JAOPCAAdditions  
Versions: 1.10.2, 1.11.2, 1.12.2  
Module Name: wall  