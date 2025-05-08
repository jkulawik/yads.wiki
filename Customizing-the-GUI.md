## Part 1: the actual GUI

YADS has very few requirements to how your GUI scene is structured. These are:

* The root node has to be a CanvasLayer
* The GUI script identifies its interactive parts using unique names (`%` operator in Godot); thus they require you to have nodes with unique names: `ResponsesMenu` which holds the responses (a VBoxContainer) and `ResponseExample`, which is a Button type that gets cloned and filled with dialogue choices from your dialogue files. This allows you to structure your GUI scene any way you like.

The simplest way to get started is to just copy the example scene and edit it to your liking.
The GUI properties can all be changed without restrictions (although keep in mind that text has to fit inside!) - you can stretch, reposition and stylize (apply Themes) in any way you want.
The structure of the scene can also be changed (for example when wanting an extra background or MarginContainer), as long as you keep the parts which are hooked up to the script.
Specifically, `DialogueLabel` and its parts should not be deleted without changing its script, and the unique nodes mentioned above have to remain in the script.

## Part 2: the code

To customize the GUI, you will likely need to extend the `base_dialogue_gui.gd` script. You can also just reimplement it from scratch (it's not big) if you need really heavy customization, but this is very unlikely.

The GUI is designed with a few things in mind:
* YADS adheres to an MVC model; the GUI handles the presentation and input layer (i.e. showing text, choosing replies...) and sends signals back to the handler which handles the data.
* The base script handles the parts of code which don't really need to be customized (such as spawning replies). Your main concern is overriding `play_dialogue()` and `on_character_changed()` and emitting the `entry_finished` and `next_entry_requested` signals at appropriate times.

Most of these things have appropriate comments in their scripts, like those signals for example:

```gdscript
## Emitted when the entry is finished showing (necessary for typing animations)
signal entry_finished
## Emitted when the next entry should start to appear
signal next_entry_requested
```

The absolute simplest customization is something like this (this is one of the examples shipped with the plugin):

```gdscript
extends "res://addons/yads/gui/base_dialogue_gui.gd"

@onready var dialogue_label: RichTextLabel = %DialogueLabel
@onready var character_label: RichTextLabel = %CharacterLabel

func play_dialogue(dialogue_entry: String) -> void:
	dialogue_label.text = dialogue_entry
	entry_finished.emit()

func _process(_delta):
	if Input.is_action_just_pressed("left_mouse"):
		next_entry_requested.emit()

func on_character_changed(char_name: String):
	character_label.text = char_name
```
The above implements a GUI which has no animations and other embellishments and simply shows the whole text until the player clicks left mouse.

The built in GUI is not much more complicated than this, as most of its complexity(typing animation, sound) is in the text label which is a separate script.