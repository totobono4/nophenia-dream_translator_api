# Translation Mod API for nophenia
This mod is for development purposes to make translation mods easier.
You can use [godot-override-mod-loader](https://github.com/totobono4/godot-override-mod-loader/tree/main) or [godot-mod-loader](https://github.com/GodotModding/godot-mod-loader/tree/4.x-dev) to install.

# Installation
Download [last release](https://github.com/totobono4/nophenia-dream_translator_api/releases/tag/0.0.3) and put mod in the `mods` folder.

# Usage
To use from you translation mod, you need to setup a sprite flag and a csv translation file, then simply call the API func `add_dream_translation(flag: AtlasTexture, translation: OptimizedTranslation)`, see example bellow in `mod_main.gd` of your mod.
```python
var flag := load("res://mods-unpacked/author-mod_name/flag-atlas.tres")
var translation : OptimizedTranslation = load("res://mods-unpacked/author-mod_name/mod_translation.country_code.translation")

func _ready() -> void:
	print(LOG_NAME, "Looking for API to add Translation..")
	
	var mods = get_parent().get_children()
	for mod in mods:
		match mod.name:
			"totobono4-dream_translator_api":
				print(LOG_NAME, "Found API !")
				mod.add_dream_translation(flag, translation)
```
You can also look at [nophenia-french_dream](https://github.com/totobono4/nophenia-french_dream/blob/master/mod_main.gd) to see a full mod example.
