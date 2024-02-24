# Installing soundpacks
Installing new packs is simple. Just press the install button on the website.

# Installing downloaded packs
Though we're no longer providing support for this method of installing soundpacks, you *can* still do it.

First you'll want to locate your custom folder.

In versions of Mechvibes before v2.3.5, you can find this folder, by right clicking on the tray icon, and clicking "Custom Folder".

In Mechvibes v2.3.5 and later, you can find this folder by right clicking on the tray icon, and hovering over "Folders" and then clicking on "Custom soundpacks"

In the future, these options may be unavailable, in which case you might find the custom folder in your appData.

On Windows: `%appdata%\Mechvibes\custom`\
On macOS: `~/Library/Application Support/Mechvibes/custom`\
On Linux: `~/.config/Mechvibes/custom` or `$XDG_CONFIG_HOME/Mechvibes/custom`

Then, be sure to extract the soundpack, and you'll want to ensure that the config.json file is at the root of the folder before moving it into your custom directory.

Valid structure in any version:
```
- custom/
- > soundpack/
- - > config.json
- - > ... sound files ...
```

Valid structure after v2.3.5 only:
```
- custom/
- > soundpack by xyz.zip
```

Invalid structure:
```
- custom/
- > soundpack by xyz/
- - > soundpack/
- - - > config.json
- - - > ... sound files ...
```

Also Invalid:
```
- custom/
- > config.json
- > ... sound files ...
```

Also Invalid:
```
- custom/
- > soundpack by xyz.rar
```

# Before you start creating a new soundpack
Before reading about the specification of config.json or before considering to edit soundpacks by hand, please consider creating soundpacks using the [editor on the website](https://mechvibes.com/editor/) as it's the official way to create soundpacks, and at the time of writing this, we don't support uploading config.json files.

# config.json (V1)
```javascript
{
	// A unique identifier, usually assigned by the server
	"id": "sound-pack-1200000000001",

	// The name of the soundpack
	"name": "CherryMX Black - ABS keycaps",

	// how the key definitions are defined
	"key_define_type": "single", // "single" or "multi"

	// if the soundpack includes numpad definitions
	"includes_numpad": false, // unused but required

	// the sound file to use when key_define_type is "single". This property is still required when key_define_type is "multi", but is unused in that mode.
	"sound": "sound.ogg",

	// key definitions
	"defines": {
		// format
		"keyCode": "definition"
		// when key_define_type is "single"
		"1": [
			2894,
			226
		],
		"2": [
			12946,
			191
		],
		// when key_define_type is "multi"
		"3": "sound.ogg",
		"4": "sound.ogg"
	},

	// though the default assumed version is 1, it's better to define it incase the default ever changes.
	"version": 1
}
```

# Config (V2) [DRAFT]
This version is reserved for basic support for keyup sounds. This version *does not* support sound clips, it only supports individual files.
```javascript
{
	// A unique identifier, usually assigned by the server
	"id": "sound-pack-1200000000001",

	// The name of the soundpack
	"name": "CherryMX Black - ABS keycaps",

	// key definitions
	"defines": {
		"1": [
			"keydown.ogg",
			"keyup.ogg"
		],
		"2": [
			"keydown_2.ogg",
			"keyup_2.ogg"
		]
	},

	// this is required.
	"version": 2
}
```
As of v2.3.5, this config version has not yet been implemented. If this wiki page hasn't been updated, check release notes to see if it's been added.
# Config (V3) [DRAFT]
```javascript
{
	// A unique identifier, usually assigned by the server
	"id": "sound-pack-1200000000001",

	// The name of the soundpack
	"name": "CherryMX Black - ABS keycaps",

	"sounds": {
		// play a clip of the file
		"keydown": {
			"file": "#/sound.ogg", // #/ marks the root of the soundpack
			"clip": [2186, 281], // ["start", "length"]
		},
		"keyup": {
			"file": "#/sound.ogg",
			"clip": [3251, 281],

			// note that this is the default, and you don't need to specify it. See below for when you would want to define mode.
			"mode": "default"
		},

		// play the whole file
		"key_down": {
			"file": "#/sound2.ogg",
		},
		"key_up": {
			"file": "#/sound2_up.ogg",
		},

		// if the key is held, repeat after x ms
		"key_repeat": {
			"file": "#/sound3.ogg",
			"repeat-delay": 1000 // 1s
		},
		"repeatkey": {
			"file": "#/sound.ogg",
			"clip": [4566, 191],
			"repeat-delay": 2500 // 2.5s
		},

		// cycle through random sounds
		"keyrandom": {
			"mode": "random",
			"file": "#/sound.ogg",
			"clips": [
				[1321, 191],
				[1542, 191],
			]
		},
		"key_random": {
			"mode": "random",
			"files": [
				"#/sound2.ogg",
				"#/sound3.ogg"
			]
		},
		"key_random_repeat": {
			"mode": "random",
			"files": [
				"#/sound2.ogg",
				"#/sound3.ogg",
			],
			"repeat-delay": 1500, // 1.5s
		},

		// cycle through each file in order
		"key_cycle": {
			"mode": "cycle",
			"files": [
				"#/duck.ogg",
				"#/duck.ogg",
				"#/goose.ogg",
			]
		}
		// cycle through each clip in order
		"keycycle": {
			"mode": "cycle",
			"clips": [
				[1321, 191],
				[1542, 191],
			]
		}
	}

	// key definitions
	"defines": {
		// format
		"keyCode": ["keyDown", "keyUp"]
		// definitions

		// define one sound for key down only
		"1": ["keydown"],

		// define two sounds for key down and key up
		"2": ["key_down", "keyup"],

		// repeating keys must be on the keydown cycle
		"3": ["key_repeat"],

		// cycling keys must be on the keydown cycle, but they must also have multiple definitions to function.
		"4": ["key_cycle"],
		"5": ["key_cycle"],
	},

	// this is required.
	"version": 3

	// v3 standardizes metadata storage.
	"metadata": {
		// You can store any information you want in here, and it will be included in the pack. However it's worth noting that metadata from the server is written here too when using v3, and the server's metadata will take priority over your metadata.
		// A good practice to ensure all your metadata is kept in-tact is to use a parent key to store your data. Some examples would be like "__your_name" or "__meta" or "__data" or "__soundpack_name". we'll use "__meta" for the example below.
		"__meta": {
			"your_data": "here",
			"discord_support_server": "https://discord.gg/MMVrhWxa4w",
		}

		// the server may write any keys such as "description" or "tags" or "author", like this:
		"description": "My amazing soundpack",
		"author": "1234567890",
		"tags": [
			"fun",
			"keyboard",
			"linear",
		],
		"_zip": "soundpack.zip",
		"m_author": "Author",
		"group": "",
		// note that these keys are not an official list, and actual keys will vary between packs, versions and available data.
	}
}
```

## Random Repeating sound definitions
Note that, when using a random repeating sound definition, the sound selection will be re-randomized each repeat cycle.

eg.
```javascript
"key_random_repeat": {
	"mode": "random",
	"files": [
		"#/sound2.ogg",
		"#/sound3.ogg",
	],
	"repeat-delay": 1500, // 1.5s
}
```

To disable this behaviour, and have the sound only be randomized on keyDown instead of on keyRepeat, you can set "reroll" to false.

eg.
```javascript
"key_random_repeat_same": {
	"mode": "random",
	"files": [
		"#/sound2.ogg",
		"#/sound3.ogg",
	],
	"repeat-delay": 1500, // 1.5s
	"reroll": false,
}
```

To further explain this, with reroll set to true (the default), while holding a key, every 1.5s the application will randomly choose between sound2.ogg and sound3.ogg, but if you set reroll to false, the application will randomly choose between sound2.ogg and sound3.ogg and then play that sound every 1.5s.

So for example, if reroll is false, and the application chooses sound2.ogg, sound2.ogg will play every 1.5s

## Cycle repeating sound defintion
It's important to note that cycle repeating sound definitions do not operate similar to random repeating sound definitions. Cycle repeating sound definitions only repeat the same sound, and will not cycle to the next sound. This cannot be modified with a toggle.

eg.
```javascript
"key_cycle": {
	"mode": "cycle",
	"files": [
		"#/duck.ogg",
		"#/duck.ogg",
		"#/goose.ogg",
	],
	"repeat-delay": 500 // 0.5s
}
```

# Config (V4) [DRAFT]
A draft has not yet been started, however, v4 is planned to implement configurations, which allows pack authors to provide multiple variations of their pack in one pack.

For example, authors could create a pack which has 2 variations, and in the first variation, normal keys play duck.ogg and special keys play goose.ogg. In the second variation, every key cycles through duck.ogg, duck.ogg and goose.ogg in that order. The author could also name these variations "Basic" and "Duck Duck Goose", and then the user could select these variations via a dropdown in the app.

# Additional properties in config.json
Some additional properties may be present in config.json that is not required or parsed by the application. Such as tags, or description. These properties, although mostly undocumented due to volatility, are reserved. Only properties defined above in different versions of configs are valid, and can be present in config.json

# Using zip files
The way we've implemented zip files in v2.3.5, allows for files to be placed virtually anywhere in the archive, so long as there are no conflicting file names. If there are any conflicting file names, there may be issues with the wrong sound being played, or the wrong config being loaded.
