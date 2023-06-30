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

Note: You can fine tune the borders of your structures with the Structure Void Block. If you want to mass edit add these I suggest a mod such as WorldEdit. If you want a more in depth explanation of Minecraft's Structure blocks, here is a great [Tutorial]()

Once you have saved your structure, its .nbt file will appear in your world save located with the path of **saves/worldname/generated/customstructures/structures/**. Keep this folder open as you will need it for the next part.

# Setting up KubeJS' Data Folder

Once you've installed the mod, KubeJS will install as a dependency. We will be using the '**Data**' folder of Kubejs as it behaves identical to a datapack.

Open your modpack's instance folder and locate the folder called 'kubejs', within that will be many others, including one labeled 'data'.

![image of data folder](https://cdn.discordapp.com/attachments/1124464895174389893/1124464968239165570/image.png)

# Creating the .json Files

## Configured Structure Feature

## Template Pool

## Biome

## Additions