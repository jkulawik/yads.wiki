In order to customize the GUI and implement custom dialogue functions, you will need to create 2 small scripts.

## The handler

The handler is the node which runs your dialogue files.
We have to extend it to override the GUI and script executor.
For example:

```gdscript
extends YadsHandler

var dialogue_scene = preload("res://gui/your_dialogue_gui.tscn")

func _get_dialogue_scene():
	return dialogue_scene

func _get_expression_executor_instance():
	return Story
```

As the executor, I provide a singleton called Story.
You're not required to use a singleton here - it could be pretty much any object, so it can even be something created with `.new()` rather than a Node. But a singleton is probably the best, because in all likelihood you want to have a single data store for dialogue anyway.

## The script executor

This is the object which executes scripts from dialogue.
It needs 3 functions to work.
The default version uses a dictionary to set and fetch variables, but if you want to you can implement something else,
as long as the variable names and values are returned in the same order.

```gdscript
extends Node

var dialogue_variables: Dictionary = {}

## You don't have to store dialogue data as a dictionary,
## but the plugin needs to be able to retrieve variable names and values
## in order to bind the variables in scripts
func get_variable_names() -> PackedStringArray:
	return dialogue_variables.keys()

func get_variable_values() -> Array:
	return dialogue_variables.values()

## This function enables support for "x=7" syntax,
## which is not normally supported by Expressions.
func store(key, val):
	dialogue_variables[key] = val
```

## Custom functions
Asides from variables stored in the dictionary, your dialogue code snippets have access to all functions, variables etc. in your executor (read more in [Godot's docs for Expression class][1]).

[1]: https://docs.godotengine.org/en/stable/tutorials/scripting/evaluating_expressions.html

As shown in the [article about conditionals][2], this allows us to use constants to make scripts more meaningful.

[2]: https://github.com/jkulawik/yads/wiki/Conditional-blocks-and-proper-variable-usage

```gdscript
const NOT_STARTED = 0
const IN_PROGRESS = 1
const FINISHED = 2
const FAILED = 3

signal some_event

func get_item_count(item_id: String):
	return Globals.player.inventory.get_item_quantity(item_id)

```

Now you can do stuff like this in dialogue:

```liquid
=== example1
Something is about to go down!
{% some_event.emit() %}


{% if get_item_count("turnip") > 5 %}
You have enough turnips, I'll let you pass.
{% endif %}

=== example2
{% tutorial ?= NOT_STARTED %}

{% if tutorial == IN_PROGRESS %}
Oh, you're back?
{% endif %}
```