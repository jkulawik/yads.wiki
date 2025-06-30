There's all sorts of dialogue features in games, and YADS aims to be flexible in how it can be used.

## A note about character changes

YADS does not impose its own concept of a character on you.
The handler emits emits a signal with the character name and optional metadata tags.
Reacting to that signal lets you customize the behavior of your GUI to whatever you want.
The syntax for this is as follows:

```
Person A (relaxed, camera_2):
It's alright.
```

This will emit a signal with this data: `"Person A", ["relaxed", "camera_2"]`.
You can react to this signal by:
- connecting to it signal externally
(e.g. by connecting this signal to another in the editor to change camera mid-dialogue)
- making a custom GUI and overriding one of its functions, and then using the GUI script to do things:

```gdscript
func _on_character_changed(char_name: String, meta: Array):
	pass
```

Note that you can change to the same character multiple times if you want to have
them keep talking but trigger multiple effects in a sequence.

## A note about handlers

If you want to have multiple types of dialogue in your game (e.g. regular and quips during gameplay),
you can create multiple handler implementations which have different GUIs.

## Use cases

Here's some of my ideas how you can utilize the plugin to implement certain features.

### Character portraits and emotes

I.E. jPRG-style dialogue GUI with 2D character portraits.

Based on the signal emitted, you can select which character to show and use metadata to pick the appropriate emote.
For example, the default would be a neutral portrait, and you would have other ones for angry, happy etc.
I would suggest creating 2 custom resources for this; a per-character file with all their emotions
and then a resource which maps character names to per-character resources - although this can be a hard-coded dictionary too.

If you don't plan on having the characters emote, you can use the raw character name to just set a single portrait.

On top of emotes, you can also use the metadata to implement additional effects,
like screen shake, playing sound effects or changing music.
Some of these can also be achieved with regular dialogue scripts as well;
the main difference is that events caused by character changes will trigger on showing new text,
while scripted ones will trigger when the player requests the dialogue to proceed.
This difference might seem subtle, but can have a big impact on the narrative.

### Changing camera angles

One of the intended uses of the metadata feature; with each character change you can change the camera angle.
This can be to show a character talking, to show a whole group of characters, maybe a background shot,
or some specific part of the level, for example as a part of a tutorial.

This will require set-up specific to a scene you're crafting.
The way I would do it is to connect the handler signal ([perhaps via a signal bus][signal-bus]) to a "camera handler" which will change cameras in the scene based on the metadata it receives. This camera handler could use the `@export` feature to pick any camera in a level.
Or perhaps you could have cameras attached to each character; there is a lot of ways of doing this, and connecting the signal to where you need it is highly dependent on your game's architecture.

[signal-bus]: https://www.gdquest.com/tutorial/godot/design-patterns/event-bus-singleton/

### Separate speech bubbles for multiple characters

I.E. a GUI which attaches to characters in world space and shows their dialogue, like in Kenshi:

<img src="https://staticdelivery.nexusmods.com/mods/736/images/1011/1011-1647737154-365762892.png" width="720" />

This can be quite an advanced thing to do if you want to dynamically move the GUI based on a 2D/3D world position.
Instead I would advice to simply attach GUI instances to each character in a way that will make it move along with their world position.
In 3D this can be done with Label3D (note that it has no BBCode support).

I would re-implement the dialogue GUI script to use `get_tree().call_group()` and generally be a "dispatcher" of sorts.

For example:

```gdscript
func play_dialogue(dialogue_entry: String):
	get_tree().call_group("character_guis", "play_dialogue", current_character, dialogue_entry)
	

func _on_character_changed(char_name: String, meta: Array):
	current_character = char_name
```

Then, each character GUI would hide text or show it based on whether the entry is "addressed" to them:

```gdscript
func play_dialogue(character_id: String, text: String):
	if character_id == my_id:
		# show text...
		pass
	else:
		# hide text...
		pass
```

The character GUIs would handle all the display and timing logic internally.

Alternatively you can use a signal bus for this instead of groups, and connect from each of the character GUI nodes - it's a matter of preference.

### Automatic progress with no player input

Some games need dialogue to proceed without input - e.g. in Kenshi, when showing banter between characters during gameplay.

This is already implemented in the default GUI; it is a timer which advances the dialogue after a selected amount of time passes since the text entry finishes printing. The timer simply calls the same function as the player input would.

### Audio playback

At the moment the plugin doesn't have a dedicated feature for voice-overs.
You would need to play each file using a unique ID set in character change metadata.

For example:

```
Person A (vo_person_a_001):
It's alright.
```
Then, upon detecting a string starting with `vo_` in the metadata, I would play a sound file called `person_a_001.wav`.
If this leads to stutter due to loading a longer audio file, I would preload them somewhere.