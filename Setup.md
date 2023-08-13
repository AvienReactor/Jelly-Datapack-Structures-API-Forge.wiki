# Designing and Saving your Structure

## Quick Structure Block Explanation

Structure blocks are how you can define the bounds to any custom structure, and are key to saving that structure as an .nbt file.

The core vanilla 'Structure Block' in game should be placed on at least two corners of your structure, with one of them set to 'save mode' and the other as 'corner'. 

![image](https://github.com/AvienReactor/Forge-1.18.2/assets/40374852/1946f283-f19c-4b69-98f5-6385cdd37f87)

Each structure block placed needs a matching name, for compatability you should absolutely NOT have matching names for separate structures. If you want the same structure for different dimensions, its best to clarify that in the .nbt name as shown below.

Example: customstructures:structurenamehere_dimension

Clicking 'Detect' in the structure block set to 'save mode' will automatically scan the bounds of your structure.

![image](https://github.com/AvienReactor/Forge-1.18.2/assets/40374852/d25f1783-8604-4e1a-a3f7-0bcf46622880)

Once you have the names set for both and have detected the structure, you can now click 'SAVE' on the saving structure block.

![image](https://github.com/AvienReactor/Forge-1.18.2/assets/40374852/85785f09-7d0a-4b8f-9cc9-9cfbb4188706)

Note: You can fine tune the borders of your structures with the Structure Void Block. If you want to mass edit add these I suggest a mod such as WorldEdit. If you want a more in depth explanation of Minecraft's Structure blocks, here is a great [Tutorial by AvidMc on Youtube.](https://www.youtube.com/watch?v=6j79r3i2PUo)

Once you have saved your structure, its .nbt file will appear in your world save located with the path of **saves/worldname/generated/customstructures/structures/** Keep this folder open as you will need it for the next part.

![image](https://github.com/AvienReactor/Forge-1.18.2/assets/40374852/c4d36f71-ed00-4614-bc9f-122ef9c8038b)

# Setting up KubeJS' Data Folder

Once you've installed the mod, KubeJS will install as a dependency. We will be using the '**Data**' folder of Kubejs as it behaves identical to a datapack.

Open your modpack's instance folder and locate the folder called 'kubejs', within that will be many others, including one labeled 'data'.

![image of data folder](https://github.com/AvienReactor/Jelly-Datapack-Structures-API-Forge/assets/40374852/fcba0976-7438-4ef6-b952-d50ef31862ea)

This folder behaves identical to if you were setting up a data pack the vanilla way, but skips a few steps automatically for you.

Within the data folder in KubeJS, create a new folder (case sensitive) labeled 'jellystructures'.

Now inside the jellystructures folder create four more folders with these names: additions, worldgen, tags, structures

![image](https://github.com/AvienReactor/Forge-1.18.2/assets/40374852/080f4dc0-ed62-49d6-a94a-fc889ce1c0da)

Now open up the worldgen folder and create three more folders: configured_structure_feature, structure_set, template_pool

![image](https://github.com/AvienReactor/Forge-1.18.2/assets/40374852/54659299-97d5-4bbf-9464-46ef3c22d348)

Now head over to the tags folder, and inside it create another worldgen folder. Then within that folder add one more called biome

![image](https://github.com/AvienReactor/Forge-1.18.2/assets/40374852/1215ddbe-b7ab-469e-9bd5-56d6710569d5)

# Adding Saved Structures

This part is simple, for Single Structures (single .nbt files) place them in the structures folder you created, for Jigsaw multi structure setups, you will want to create a new folder in the structures folder and name it whatever you want, just remember the folder name as you will need to use it later.

# Creating the .json Files

A word before you begin, make sure when naming folders or .json files to refrain from adding spaces or special characters. Underscores are allowed. (examples: myjsonscript.json & my_json_script.json are valid examples).

## Configured Structure Feature

The Configured Structure Feature scripts handle reading biomes, size of your structures (useful for jigsaw configurations), choosing what mobs spawn in your structure (if any) and the dimension it will spawn in.

All .json files in this folder will have cs_ in the beginning of their name. While this is not a hard requirement, it is strongly recommended to prevent confusion later down the line.

Create a new .json file within this folder labeled: cs_yourstructurename.json

Note: You can alternatively create a .json file by creating a new text file and changing the extension at the end from .txt to .json

Open up the new .json file and replace any pre existing code with:

```json
{
  "type": "jellystructures:universal",
  "config": {
    "start_pool": "jellystructures:tp_yourstructurename",
    "size": 1
  },
  "biomes": "#jellystructures:has_structure/b_yourstructurename",
  "adapt_noise": true,
  "spawn_overrides": {}
}
```

A few things to go over with this script above, the "type" section is what handles structure generation, this is set up for you by default and does not need to be changed.

| Structure Generation Type | Extra Notes |
| ------ | ------ |
| jellystructures:universal | The generation type for the mod. This type is able to be used across any dimension modded or otherwise, how you actually select which dimension your structure spawns in is handled in the "Biomes" section. |
| minecraft:village | Minecraft's default generation type. This type ONLY generates structures on the surface of roof-less dimensions. You can achieve a similar effect with our mod but this is here as a fallback for those who do not want to tweak alot of values. Note our mod does not support modification of this function but can still make use of it. |

| Parameter | Description |
| ------ | ------ |
| start_pool | The start_pool section is handled by the template pool.|
| biomes | Biomes is handled by the biomes section. |
| size | This section refers to how many parts/rooms of a Jigsaw structure can spawn away from its starting piece, if you are just generating a single structure, leave this as 1. |
| adapt_noise | This is a simple boolean that if set to true, will try to naturally create terrain around your structure, if you have a floating structure and dont want extra terrain, set this to false. |
| spawn_overrides | Spawn overrides is where you can dictate minecraft's mob spawning to spawn certain mobs of your choosing naturally within your structure, this can be left blank as shown in the example above if you do not want any. |

## Template Pool
Template Pool handles jigsaw structure creation and single structure creation, if your structure is a Jigsaw system, then you will need to create a new folder within the Template Pool folder with a name of your choosing.

Example below shows a jigsaw folder, that would contain the json files for your jigsaw, which is next to a json file for a singular structure.

![image](https://github.com/AvienReactor/Forge-1.18.2/assets/40374852/8ab7917a-30c4-4ee5-9a39-bc128e3ee0ff)

If you are creating a folder for a Jigsaw structure, do not add any of the .json file function names (eg: tp_), spaces, or special characters. Underscores between words are okay.

**HARD REQUIREMENTS**

It is not initially required to start this .json file with tp_ HOWEVER, if you end up also making use of the Addition system, then you MUST put tp_ before the file name. You really should be doing this anyways, its a good habit of organization.


### For Single Structures
Create a new .json file labeled: tp_yourstructurename

```json
{
  "name": "jellystructures:tp_yourstructurename",
  "fallback": "minecraft:empty",
  "elements": [
    {
      "weight": 1,
      "element": {
        "location": "jellystructures:yourstructurename",
        "processors": "minecraft:empty",
        "projection": "rigid",
        "element_type": "minecraft:single_pool_element"
      }
    }
  ]
}
```
| Parameter | Description |
| ------ | ------ |
| name | This section is the name of the file itself, and is required to be the same name as the .json file itself or it will not work. |
| fallback | This region is a 'fallback' in case the structure happens to fail, however this should be left untouched as the mod handles this differently. |
| location | This section refers to your physical .nbt file and you should put your structure name here while keeping the 'jellystructures:' prefix. |
| processors | This is a section if you want to randomize blocks through code, this will be explained in a later section and is completely optional. |
| projection | This section refers to the behavior of how the structure will spawn, there are only two options which are "rigid" or "terrain_matching". Rigid will have your structure spawn regardless of terrain matching, and is typically the one you want to leave it on. Terrain Matching will have your structure adjust its shape to fit the terrain, used for things like paths in minecraft villages.|
| element_type | Keep it as is. |


### Jigsaw Structures
If you only plan on generating single piece structures, you can skip this section entirely.

This section is a little more in depth, I strongly recommend referring to the tutorial linked in the structure blocks section for more information on how to use jigsaw blocks.

First, create the .json script identical to the single structure format, however you will need to add multiple elements, which we will explain here.

Example of the first structure script, that is the 'starting room' of the jigsaw:

```json
{
  "name": "jellystructures:jigsawfoldername/yourjigsawstructurecore",
  "fallback": "minecraft:empty",
  "elements": [
    {
      "weight": 1,
      "element": {
        "location": "jellystructures:yourstartingjigsawstructurepiece",
        "processors": "minecraft:empty",
        "projection": "rigid",
        "element_type": "minecraft:single_pool_element"
      }
    }
  ]
}
```

You'll see the major difference is that the "name" region extends to the jigsaw folder then into itself.

**NOTE: If you are using a Jigsaw you MUST rename the start pool in your configured_structure_feature (cs_) json to be identical to your template_pool jigsaw folder path "name"!**

The "location" section in this version of the script must reference the starting .nbt piece of the jigsaw structure.

For every building piece that your jigsaw will then begin randomly spawning, you will need a second .json file within the jigsaw folder like this:

```json
{
  "name": "jellystructures:jigsawfoldername/yourjigsawstructurepool",
  "fallback": "minecraft:empty",
  "elements": [
    {
      "weight": 1,
      "element": {
        "location": "jellystructures:yourstructurepartname",
        "processors": "minecraft:empty",
        "projection": "rigid",
        "element_type": "minecraft:single_pool_element"
      }
    },
    {
      "weight": 1,
      "element": {
        "location": "jellystructures:yourstructurepartname",
        "processors": "minecraft:empty",
        "projection": "rigid",
        "element_type": "minecraft:single_pool_element"
      }
    }
  ]
}
```

In this section you will see the "name" region now calls for its own script again, I recommend you separate both scripts with 'core' and 'pool' at the end of their names since each one calls on themselves in their own "name" regions respectively.

The "elements" region handles every single new .nbt of your jigsaw structure you have saved, for each new part you will need to make a new section and make sure that each part has its own unique "location" which is the name of your .nbt jigsaw part (you should have been doing this if you were saving unique jigsaw structure parts in game already).

You can assign each element of each structure their own spawn chance weight, and any optional processors that determine the makeup of block creation (leave empty or if you want to use this, again refer to later section on processors).

When the structure is generated with the core file, the mod will call upon the pool file to randomly generate your structure based on all available elements, and how many rooms (size) were set in the core file.

## Processors (Optional)

This section shall explain how to utilize processors to randomize block placement within your custom structures for both single and jigsaw configurations. Processors are not required for your structure to generate.

First create a new folder in jellystructures/worldgen called processor_list

![image](https://github.com/AvienReactor/Forge-1.18.2/assets/40374852/83047b42-664d-4695-8ea0-6dd22b8bcae1)

Within that new folder, create a new .json script with any name of your choosing:

```json
{
  "processors": [
    {
      "processor_type": "minecraft:rule",
      "rules": [
        {
          // The block you want to change, replace block section
          "input_predicate": {
            "block": "minecraft:stone_bricks",
            // chance of the block being replaced
            "probability": 0.5,
            "predicate_type": "minecraft:random_block_match"
          },
          "location_predicate": {
            "predicate_type": "minecraft:always_true"
          },
          // The block that is actually chosen to replace the block previously selected, replace name section
          "output_state": {
            "Name": "minecraft:infested_stone_bricks"
          }
        },
        // Second example with a block with block properties
        {
          "input_predicate": {
            "block": "minecraft:cobbled_deepslate",
            "probability": 0.1,
            "predicate_type": "minecraft:random_block_match"
          },
          "location_predicate": {
            "predicate_type": "minecraft:always_true"
          },
            // If an output_state block has properties, you must define ALL properties of the block!
          "output_state": {
            "Name": "minecraft:deepslate_redstone_ore",
            "Properties": {
              "lit": false
            }
          }
        }
      ]
    }
  ]
}
```

A few things to note with this example:
* A Probability of 1 is 100% chance.
* If probability is 0 well, that's self explanatory.

Additional values like "lit" only need to exist if the block state requires it.

You should really only have to mess with the output and input names for the blocks and the probability.

## Structure Set

Structure sets handle the generation of your structure in the world using values like spacing, salt, and seperation.

All .json files in this folder will have st_ in the beginning of their name. While this is not a hard requirement, it is strongly recommended to prevent confusion later down the line.

You will want to create a new .json file named: st_yourstructurename

```json
{
  "structures": [
    {
      "structure": "jellystructures:cs_yourstructurename",
      "weight": 1
    }
  ],
  "placement": {
    "salt": 1694769837,
    "spacing": 12,
    "separation": 4,
    "type": "minecraft:random_spread"
  }
}
```
| Parameter | Description |
| ------ | ------ |
| structure | You will want this section to reference your configured structure feature file. |
| salt | This is a unique seed for your structure, you do not want it to be the same as any other structure and you definitely do not want it to go above the 32-bit integer limit. (2,147,483,647) Count your numbers! |
| spacing | Roughly the average distance between chunks between the same structures. |
| seperation | Minimum distance in chunks for the structure to spawn. Must always be smaller than Spacing. |
| type | Handles how generation is handled for placing objects, do not change this as this is really the only valid option. |

## Biome

Biomes are what handle what dimensions and biomes your structure will be spawning in. If you want your structure to spawn across multiple dimensions, you simply add the biomes from that dimension and the mod will do the rest.

Create a new folder within the biome folder called has_structure.

This folder will handle tagging what biomes you want your structure to spawn in.

All .json files in this folder will have b_ in the beginning of their name. While this is not a hard requirement, it is strongly recommended to prevent confusion later down the line.

Create a new .json file for your structure named: b_yourstructurename.json

```json
{
  "replace": false,

  "_comment": " This biome tag can specify the biome directly. Or specify another biome tag by starting with # ",
  "values": [
    "minecraft:soul_sand_valley",
    "minecraft:crimson_forest"
  ]
}
```
| Parameter | Description |
| ------ | ------ | 
| replace | Leave as False |
| values | You can add biomes here for your structure, for modded biomes make sure to add the mod prefix (eg: undergarden: for the undergarden mod). | 


## Additions

**What are Additions?**

Additions allows you to further modify the structure generator's parameters to your liking, this file is supposed to support backwards compatibility of previous versions if you were missing some of the newly added parameters but currently that is not working. Make sure your additions file is up to date and contains all parameters listed on this page. (This is fixed in a future update)

Within the 'jellystructures' folder, create a new folder called 'additions'

Inside this new folder, you'll want to make a new folder dependent on the dimension your structure spawns in. While this is not inherently required, it is recommended for organization. (eg: overworld for structures that spawn in the overworld).

After creating the folder with the valid name of your choosing, you will want to create a new .json file within it named: ad_yourstructurename

![image](https://github.com/AvienReactor/Forge-1.18.2/assets/40374852/fc7522bf-748f-4783-a7d4-d2938142855c)

**Note:** Why put 'ad_' in front of the file name? Its needed by the mod to read which file type is which, if you don't put ad_ in the beginning of the file name, the mod will not read the additional modifiers and will not use the file.

Open up the new .json file and replace any pre existing code with:

```json
{
   "min_y": 0,
   "max_y": 100,
   "debug_mode": false,
   "gen_mode": "cave_gen",
   "exact_y": 0
}
```

You can then modify these values as you wish and save.

"gen_mode" is the value that will tell the mod how you want your structure to generate, the available types are found below.

| Generation Type | Description |
| --- | --- |
| cave_gen | Mainly for 'roofed' dimensions or caves, generates structures on the surface of floors underground. |
| sky_gen | Generates structures in the air/sky with an attempt to avoid terrain. |
| exact_gen | Generates structures on a non-random exact Y value, uses exact_y. |
| roof_gen (available in beta v1.1.2b) | Generates structures on the ceiling of caves/roofed dimensions. |

### Additional Parameters and what they do

| Parameter Name | Accepted Variables | Description |
| --- | --- | --- |
| min_y | Integer Value |Minimum value for the structure to randomly generate at. |
| max_y | Integer Value |Maximum value for the structure to randomly generate at. |
| debug_mode | true, false | Enables the logging of generation processes in the console, you should enable this if you are running into issues. |
| exact_y | Integer Value | Required if you want to use exact_gen mode. Will not be used if exact_gen is not the selected generation mode. |
| offset (available in beta v1.1.2b) | Integer Value | Sets the placement of the structure down by x amount. Only used by roof_gen at this moment. |

Further Additional Options will be available as development continues.

# Final Steps

Once you have set up all the .json files correctly, and have stored your .nbt in the structures folder that should be it! You may now load up the game and create a new world, and enter the dimension you chose to see how it turns out.

You can locate your structure with /locate jellystructures:structurenamehere This will return a teleport command with a ~ y value, which is a general location of where you can find the structure, its best to enter spectator mode (/gamemode spectator) to have a good look around.

From that point the rest is a lot of experimentation and tweaking to get the generation settings right.

If you want to add systems like Loot Generation, this guide does not cover that, but there are plenty that go over it in detail.

![image](https://github.com/AvienReactor/Jelly-Datapack-Structures-API-Forge/assets/40374852/b5ae889b-5da1-4fd2-872d-de12d8962436)
