## Dialogue files

YADS dialogue files are simple text files. Godot seems to not have a way of registering custom text file extensions, so the plugin works on `.txt` files - I name mine `.yads.txt` for some clarity.

## Basic syntax

Lines starting with `#` are comments.
They do not influence the dialogue.
Jinja-style comments are also supported; this style will be used in the documentation to make use of GitHub syntax highlighting.

```jinja
# Comment
{# Comment #}
{# These can 
be multiline. #}
```

Lines starting with `===` are the start of a dialogue node and contain its name.
For example, you might have a dialogue node: `=== start` to which the dialogue returns until the player exhausts all the options,
as a "main menu" of sorts.

Nodes end when another one starts or when the file ends.

## Text blocks

You start a text block by simply typing.

```
=== example_node
We send text to the GUI until a double line break, a code snippet,
a list of replies or the end of a node.
As you can see, line breaks are allowed, and this block of text
will appear as one continuous message.

This line of text will only appear once the player clicks on the interface.
```

If the dialogue reaches the end of a node without jumping to another node, the dialogue will end by default.

## Character changes

Starting a block with a line that ends with `:` will change the speaking character.
Once a character name has been set, it remains until another character change appears.
However, character names are reset (to an empty string) when changing dialogue nodes.

```
Person A:
Hi!

Person B:
Hello!
Perhaps you might end up using : in the middle of text.
Like this:
Such usage will not cause the whole line to be considered a character change.
```

Character changes can contain metadata which you can use to control your scene:
```
Person A (relaxed, camera_2):
It's alright.
```

This metadata is emitted from the dialogue handler as a string array.
More about character changes in [Extending the plugin for your use-case][2].

[2]: https://github.com/jkulawik/yads/wiki/Extending-the-plugin-for-your-use%E2%80%90case

If you need to unset the name on demand,
or pass metadata without giving a character name, you can use the special `NO_NAME` name, e.g:
```
NO_NAME(metadata_tag):
Character names can also be reset with the special NO_NAME name.
These blocks can contains metadata as any other character change.
```

## Replies
Replies are denoted by starting a line with `->`.
The handler searches for replies after displaying a text block and displays them for the player to choose - if any are found.

If none of the replies jump to another node or finish dialogue, the dialogue will continue from the next text block.

```
This is how you supply player replies.
-> This is a player choice.
-> This is another one.
Line breaks in replies are allowed.

This is a text block, which will appear after picking a reply.
```

## Commands / code snippets

Commands are surrounded by `{%` and `%}`. They can be added to regular text and to replies.

Commands can be chained; this is done by simply adding another one in a new line.
Indentation is optional and not interpreted by the parser.

```jinja
This text will set x to 3.
{% x = 3 %}

-> Set x to 4.
	{% x = 4 %}
-> Set x to 5 and y to 9.
	{% x = 5 %}
	{% y = 9 %}
-> End conversation.
	{% finish %}
```

Commands under text blocks are ran after the player interacts with the displayed text.
Commands under replies will run when clicking the reply.

There are 4 types of commands:
- `{% finish %}` ends the dialogue.
- `{% goto node_name %}` - jumps the dialogue to the node called `node_name`
- Variable assignment, which comes in two flavors:
   - `{% x = 7 %}` sets the variable directly
   - `{% x ?= 7 %}` sets the given value only if the variable does not exist. This will be covered in more detail in the article about conditionals and variables.
- Function calls: `{% do_something("abc", x) %}`. You can implement your own functions in GDScript as a part of the [plugin integration][integr].
Certain GDScript features like emitting signals can also be used here.

[integr]: https://github.com/jkulawik/yads/wiki/Integrating-the-plugin

Variables can contain primitives other than integers, of course.
```jinja
{% x = 3.5 %}
{% x = "abc" %}
```

The right side of variable assignment is evaluated as an expression, allowing you to put many things there:
```jinja
{% x = some_number_returning_function() + 6 %}
{% x = some_string_returning_function() + "_suffix" %}
{% x = A_CONSTANT_WHICH_MEANS_SOMETHING %}
```
In particular, I use constants to clarify conversation and quests states, such as `NOT_STARTED = 0`, `IN_PROGRESS = 1`, etc.
These constants have to be defined in the object which runs the commands, which is covered on the integration page.

## Example dialogue

Based on what we learned so far, we can create this simple dialogue:

```jinja
=== start
Tutorial guy:
Hi! How can I help you?
-> Tell me about mitochondria.
{% goto mitochondria %}
-> That will be all, thank you.
{% finish %}

=== mitochondria
Tutorial guy:
Mitochondria is the powerhouse of the cell.
-> I see.
{% goto start %}
```

You will see how to work with variables in the article about [conditional statements][1].

[1]: https://github.com/jkulawik/yads/wiki/Conditional-blocks-and-variables