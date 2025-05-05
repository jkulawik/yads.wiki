There's all sorts of dialogue features in games, and YADS aims to be flexible in how it can be used.

## A note about character changes

YADS does not impose its own concept of a character on you.
The default implementation of the GUI only changes the displayed character name.
The handler emits emits a signal with the character name, and reacting to that signal lets you customize
the behavior of your GUI to whatever you want.
You can connect to that signal externally to do things outside of the GUI,
and the GUI has a function which can be overriden to implement such custom logic:

```gdscript
func _on_character_changed(char_name: String):
	pass
```

## A note about handlers

If you want to have multiple types of dialogue in your game (e.g. regular and quips during gameplay),
you can create multiple handler implementations which have different GUIs.

## Use cases

Here's some of my ideas how you can utilize the plugin to implement certain features.

### Character portraits

I suggest creating a map of character name -> portrait texture, or maybe a custom resource file if you want to store more data along with the portrait. Based on the signal emitted, you can show the appropriate portrait.

### Changing camera angles

Similar to character portraits, but change the active camera. This will of course require set-up specific to a scene you're crafting.

Camera angles don't have to be limited to one per character, but can show any part of a scene. For such cases, it would be better to emit a signal via script snippets rather than use the character names.

To connect the camera changes to dialogue, connecting to an executor signal from the scene which changes camera. If you want to do this on character change and your scene doesn't have a clear access to the handler node, you can re-emit the signal from the handler via a singleton or use a group call.

### Separate speech bubbles for multiple characters

This would take a fair bit of finessing, but you could create a GUI which attaches to characters and shows the current line on the appropriate one based on their name.

If I was to implement this, I would re-implement the dialogue GUI script which would use a group call with text to speech bubbles instead of directly setting the text on a single instance of a dialogue label. The group call would also forward the current character in order to route the text to the appropriate bubble.
The speech bubbles would be attached to each character manually and hide when the entry is finished showing.

### Character emotes

E.g. portraits with reactions, or special mid-dialogue animations.

This can be implemented with custom functions called from dialogue,
or by storing each emotion as a separate character and trimming their name upon display.
This might become a dedicated feature in the future.

### Automatic progress with no player input

Some games need dialogue to proceed without input - e.g. when showing banter between characters during gameplay.

This is already implemented in the default GUI as a timer which advances the dialogue after a selected amount of time passes after finishing printing the text entry. The timer simply calls the same function as the player input.

### Audio playback

At the moment the plugin doesn't have a dedicated feature for voiceovers.
You would need to play each file via a function called from dialogue.