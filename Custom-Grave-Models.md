> [!WARNING]
> **This section is outdated. Most of the stuff written in here might still work, but some might not. Keep that in mind when looking here for info**

# Custom Grave Model Resource Pack
This page is built as a guide for how to make new grave models

## Format
This is the file for the default grave. Keep in mind that comments do not work in normal json, so this won't be copy-pastable
```json5
{
	"texture_size": [64, 64],                               // Textures will use this resolution. If textures are not this size, they will be resized
	"textures": {                                           // Standart stuff. If you don't know what this does look it up on the vanilla wiki
		"0": "yigd:block/grave",
		"particle": "minecraft:block/stone"
	},
	"elements": [
		{
			"name": "Base_Layer",                   // The element with this name will use the adapt renderer functionallity when activated. Not required
			"from": [0, 0, 0],                      // Standard vanilla
			"to": [16, 1, 16],                      // Standard vanilla
			"faces": {                              // For the models to work the texture used can't be different for different sides. It can be different for different elements, but not different sides on the same element
				"north": {"uv": [4, 4, 8, 4.25], "texture": "#0"},
				"east": {"uv": [0, 4, 4, 4.25], "texture": "#0"},
				"south": {"uv": [12, 4, 16, 4.25], "texture": "#0"},
				"west": {"uv": [8, 4, 12, 4.25], "texture": "#0"},
				"up": {"uv": [8, 4, 4, 0], "texture": "#0"},
				"down": {"uv": [12, 0, 8, 4], "texture": "#0"}
			}
		},
		{                                               // Will use the same format as above
			"name": "Base_Grave",                   // A name is not required. Only used for easier managment
			"from": [2, 1, 10],
			"to": [14, 3, 15],
			"faces": {
				"north": {"uv": [1.25, 6.5, 4.25, 7], "texture": "#0"},
				"east": {"uv": [0, 6.5, 1.25, 7], "texture": "#0"},
				"south": {"uv": [5.5, 6.5, 8.5, 7], "texture": "#0"},
				"west": {"uv": [4.25, 6.5, 5.5, 7], "texture": "#0"},
				"up": {"uv": [4.25, 6.5, 1.25, 5.25], "texture": "#0"},
				"down": {"uv": [7.25, 5.25, 4.25, 6.5], "texture": "#0"}
			}
		},
		{                                               // Will use the same format as above
			"name": "Grave_Core",
			"from": [3, 3, 11],
			"to": [13, 15, 14],
			"faces": {
				"north": {"uv": [0.75, 7.75, 3.25, 10.75], "texture": "#0"},
				"east": {"uv": [0, 7.75, 0.75, 10.75], "texture": "#0"},
				"south": {"uv": [4, 7.75, 6.5, 10.75], "texture": "#0"},
				"west": {"uv": [3.25, 7.75, 4, 10.75], "texture": "#0"},
				"up": {"uv": [3.25, 7.75, 0.75, 7], "texture": "#0"},
				"down": {"uv": [5.75, 7, 3.25, 7.75], "texture": "#0"}
			}
		},
		{                                               // Will use the same format as above
			"name": "Grave_Top",
			"from": [4, 15, 11],
			"to": [12, 16, 14],
			"faces": {
				"north": {"uv": [0.75, 5, 2.75, 5.25], "texture": "#0"},
				"east": {"uv": [2.75, 5, 3.5, 5.25], "texture": "#0"},
				"south": {"uv": [3.5, 5, 5.5, 5.25], "texture": "#0"},
				"west": {"uv": [0, 5, 0.75, 5.25], "texture": "#0"},
				"up": {"uv": [2.75, 5, 0.75, 4.25], "texture": "#0"},
				"down": {"uv": [4.75, 4.25, 2.75, 5], "texture": "#0"}
			}
		}
	],
	"features": {                                           // Custom features for the grave
		"text": {                                       // Will handle grave text (dead user name or grave custom name). If not present, grave will not show any text
			"depth": 11,                            // How many pixels from the north side of the grave the text should generate
			"height": 9.6,                          // How many pixels up from the ground the middle of the text should be located. NOT how tall the text will be
			"width": 8.8                            // How many pixels wide the text should be
		},
		"skull": {                                      // Will handle the skull from a dead player. If not present, skulls will never render
			"depth": 5,                             // How many pixels from the north side of the grave block the center point of the head/skull should be
			"height": 2,                            // How many pixels up from the bottom of the grave block the center point of the head/skull should be
			"rotation": [90, 0, 0],                 // Rotation in X, Y, and Z axis for the head. This field is optional
			"scaleFace": 1,                         // X and Y scale of the skull. These use the same number so the head doesn't become squished or stretched
			"scaleDepth": 0.25                      // Z scale of the skull. Will decide how flat the skull is
		}
	}
}
```

## Important notes
The faces of each element can't be located freely in the texture sprite. They have to use this specific template
|      |   up  | down |       |
|------|:-----:|:----:|-------|
| east | north | west | south |

Currently models will not work if the uv is rotated or anything in the file is depending on an angle.
It's recommended that you use the same grave model as the world host, since you can get kicked if you are standing on a grave hitbox the server doesn't think exist.
If you try to nest elements in each other it will not work. Please try and keep all elements in the initial `elements` json array.
Optional fields include element/cube name, skull rotation, and scaling for the skull. The skull and text itself are also optional. If anything else would be to be left out, the model would break and textures would be weird.

## Creating your own model
I would recommend using blockbench for creating new grave models. For optimal efficiency, use the `Java Block/Item` format, and change `UV Mode` to `Box UV`. When you are done designing the model, you can customize skull and text features.

When you are done designing you model, create a new resource pack and make sure your json file ends up in `[resourcepack]/assets/yigd/models/block/grave.json`. If you want to put this on a server (this will only alter the server block hitbox), place the json file in a datapack at `[datapack]/data/yigd/custom/grave.json` as well.

If you have any questions or if anything should be better specified, please ask/tell me. You can find me in my [discord server](https://discord.gg/GyrfpAVH3Q)