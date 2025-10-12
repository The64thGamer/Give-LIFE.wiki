Welcome to Give-LIFE!

# Creating a Mod

## How Mods Work
In Godot, you can turn any open project into a .PCK file which contains all your assets, which then can be loaded into any other project as a mod. Mod assets also override in-game assets, so if there's a logo asset in res://UI/Logo.png, and you put the same file in your project, it'll override. The process is simple and easy, but Give-LIFE also adds a few additional requirements for the program to recognize your mod.

## Mod Requirements
First is that its expected that you're not trying to modify existing assets, and that you're creating Nodes, Animatables (Animatronics or other receivers of animation signals), or Maps. You'll need to format your mod as follows (and for reference, this is at the root res:// folder):

<img width="329" height="417" alt="image" src="https://github.com/user-attachments/assets/f6742f19-72ee-4ae5-80a0-79868db8fb72" />

### Starting Folder

`/Mods/(your mod name here)/` is your base mod folder. Inside it you need to have:

`Mod Icon.png` - Square aspect ratio icon file which shows in the mod list.

`Mod Thumbnail.png` - 1600x900 header image for when clicking your mod in the mod list.

`Mod Info.cfg` - config file with additional required info (details below).

`/Custom Assets/` - It is recommended you store all models, scenes, code, etc in this sub folder so any of its files don't conflict with folders Give-LIFE is trying to actually read for data.

`/Mod Directory/` - This is where specific assets will go as directed by the rest of this documentation.

### /Mod Directory/
This can contain a few different folders depending on what you want added to your mod:

`/Animatables/` - This is where any .tscn that contains an object that can remotely receive signals (like animatronics, spotlight props, TVs, speakers, etc.) should go if you intend on them being accessible and spawn-able by the player (this implementation hasn't happened yet but will)

`/Maps/` - This folder will contain your loadable maps with additional data required (details below).

`/Node Settings/` - This folder will contain links between your Animatables and any node in the game or in a mod. These let you hook up say the 'Advanced Spotlight' node to have 'My Spotlight' as a selectable option, or similar with animatronics and their movements. (details below).

## Mod Info.cfg
This contains info that will be displayed in the mod list. You can just open this in a text editor and write your variation of the following example/

```
[mods]
modtitle="Faz Anim 2"
modauthor="The 64th Gamer"
moddescription="The game, Faz Anim 2!
```

## /Mod Directory/Maps/
This folder, for each map you have, should have its own sub folder. So for Faz-Anim 2's mod directory it has the /FDs/ folder in Maps. Inside this folder you can have any of the general map data like .lmbake, .exr, etc. Only one .tscn file should be in this folder as the first one that is found will be the one chosen. Additionally, you need:

`Map Icon.png` - Square aspect ratio icon file for the Map List.

`Map Info.cfg` - Just needs the following text pasted in with whatever you want your map name to show up as:
```
[map]
maptitle="F.D's Burgers - Bots - Barcade"
```

## /Mod Directory/Node Settings/
Inside this folder will be a .json file containing dictionaries for what will appear in a given node. The name of the .json file points to which node its contents will be copied to. Let's give the Faz-Anim 2 mod example:

`Animatronic.json` - This is linking to the 'Animatronic' node in-game which sends outputs to Animatables tagged with its name. Here is what the .json contains (with some movements cut out for clarity):
```
{
  "AA_CHICA": {
    "Armature_001|Arm L Bend": 0.0,
    "Armature_001|Arm L Turn": 0.0,
    "Armature_001|Underlid L": 0.0,
    "Armature_001|Underlid R": 0.0
    }
}
```
The "AA_CHICA" is the Animatable tag, so on the Chica.tscn Animatable there will be that exact name used to recieve signals. This lets multiple different Animatables take from the same signals to do different things, for instance if I wanted to also make an Animatable for Faz-Anim 1 Chica, which does have a different set of movements, I can still have the "Armature_001|Jaw" signal output to both characters to move their jaw.

Additionally, in this instance the ": 0.0," after the name states the default state for that signal before any node is plugged into it, in this case its the starting position for the movements (instead of 1.0 which is fully extending). Give-LIFE can recognize a few different values for what to put in here:

`0.0` `1.0` - Any decimal number is treated as a 'Float' value in the node.

`false` `true` - Either of these are treated as the 'Bool' value.

`"res://Mods/Standard Nodes/Custom Assets/Node Scripts/GL_AudioType.gd"` - This is treated as an 'Audio' value, which defaults to no audio file. Other .gd scripts can also be loaded into this slot, but are currently not recognized by Give-LIFE (unless you mod that in).

`[1, 0.521496, 0.136316, 1]` - This is detected as a 'Color' value, in the format RGBA.

It is reccomended to review the code inside the game's /Mods/ folder to see what the default assets do to link with nodes, but for additional help this is also how to format the 'Advanced Spotlight.json' file for custom spotlights:
```
{
  "L_COLOR_A_CHICA": {
    "color": [0.571163, 0.910449, 0.191508, 1],
    "intensity": 0.0,
    "size": 0.3
  },
  "L_COLOR_A_FREDDY": {
    "color": [1, 0.521496, 0.136316, 1],
    "intensity": 0.0,
    "size": 0.3
  },
  "L_COLOR_A_GUEST": {
    "color": [0.792161, 0.282841, 0.989518, 1],
    "intensity": 0.0,
    "size": 0.3
  },
}
```

## /Mod Directory/Bit Charts/(whatever name).json
The `Bit Charts` folder will house .json files that contain dictionaries for RR-Engine (or other general animatronic show format) bits given a proper string title. These can be used by converters or other scripts to give additional output options.

Example:
```
{
	"1": "Jaw - Freddy",
	"2": "Head Up - Freddy",
	"3": "Eyes Right - Freddy",
	"4": "Eyes Left - Freddy",
	"5": "Eyelids Right - Freddy",
	"6": "Eyelids Left - Freddy",
	"7": "Shoulder Twist R - Freddy",
	"8": "Shoulder Twist L - Freddy",
}
```
## /Mod Directory/Actions.json
The `Actions.json` file will control what is displayed by the 'Action' button in the Node Editor. The file is formatted as an array of dictionaries, with the ability to set a script to trigger, which function to call, a single parameter to use, and what name to display to the user. This can be used to call actions that import data or modify a save. 

If your script is only performing a single action and doesn't run over multiple frames, be sure to call queue_free() at the end of the function so the object doesn't linger in code.

<img width="237" height="281" alt="image" src="https://github.com/user-attachments/assets/9386000d-ecee-49a5-aeaf-acd1d5d6eea6" />

Example:
```
[
	{
		"script": "res://Mods/XSHW Converter/Custom Assets/Scripts/XSHW_To_GLST.gd",
		"displayname": "Import .fshw",
		"function": "convert_file_with_prompt",
		"parameter": "Faz Anim (FNaF 1)"
	}
]
```

## Creating Your Mod
It is recommended to download the Give-LIFE project source code and build directly off of the in-project /Mods/ folder (there are two built-in mods in there already for reference), which will automatically load into the game. This lets you test immediately against actual code to ensure your mod will function.

## Exporting a PCK
Once you are ready to test, go to `Project>Export` and add either a Linux or Windows preset (it doesn't matter which). In the export settings on the side panel, find the `Resources` tab. In the `Export Mode` set it to `Export selected resources (and dependencies`. Here make sure only the `/Mods/` folder is only checked, with also the `Faz Anim 2` and `Standard Nodes` sub-folders unchecked (or any mod folders that are not your mod, we don't want to duplicate data). Below in the `Filters to export non-resource files/folders`, add `*.cfg,*.json` to the list.

First hit `Export PCK/ZIP` and save it as specifically a ZIP, then open the ZIP and confirm just your files are present. Take note of any files that change name, as if you're using any scripts that call FileAcess, you should instead call Resource.Load to prevent the name change from messing anything up.

Now hit `Export PCK/ZIP` and save it as a PCK file. This file will be what you import when loading it into the in-game mod list. If the mod doesn't show when importing, it may have been auto-deleted due to issues. Open a fresh project of the game without your internal mod and try loading it there to see what the console output says.

# Making an Animatable Model

## Posing / Animations
When getting your animatable model ready, ensure that its default/rest pose is of the intended natural pose of the character, instead of it being in a T-Pose or A-Pose. Each animation that can be used needs to start at that resting pose as well (just keyframe which bones will be animated in that particular animation), and then whichever is the last keyframe in that sequence will be considered the 'end' of that animation. It is recommended to have each animation end on the same keyframe for ease of testing.

Due to how Godot blends animations together, be aware some combinations of parent and child bones moving on multiple animations can cause a sort of desync that has the combined movement not directly align to where both poses would realistically meet.

# Using Pico 2W + Waveshare Pico-Server-Driver

(This section is a work in progress and I'm just writing down what I need)

1. Install Thonny
2. Plug in Pico 2W
3. In bottom right corner of Thonny, click the menu and select `MicroPython (Raspberry Pi Pico)`
4. At the top of Thonny, select `View` > `Files`