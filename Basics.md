## Dialogue files

YADS dialogue files are simple text files. Godot seems to not have a way of registering custom text file extensions, so the plugin work on `.txt` files - I name mine `.yads.txt` for some extra clarity.

## Basic syntax

Lines starting with `#` are comments.
They do not influence the dialogue.

Lines starting with `===` are the start of a dialogue node and contain its name.
For example, you might have a dialogue node: `=== start` to which the dialogue returns until the player exhausts all the options,
or simply as the "main menu" of interactions.

There is no syntax for an end of the node; they end when another one starts or when the files ends.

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

Starting a block with text + `:` will cause a change of character.
One a character name has been set, it remains until the next name appears.
Character names are reset to empty when changing dialogue nodes.

```
Person A:
Hi!

Person B:
Hello!
Perhaps you might end up using : in the middle of text.
Like this:
Such usage will not cause the whole line to be considered a character change.
```

YADS does not impose its own concept of a character on you.
The default implementation of the GUI only changes the displayed character name.
The handler emits emits a signal with the character name, and reacting to that signal lets you customize
the behavior of your GUI to whatever you want. For example:
- Changing camera angles
- Changing character portraits
- Separate speech bubbles for multiple characters

At the moment the only limitation is character emotes (e.g. portraits with reactions or special animations).
This can be implemented with custom functions or by storing each emotion as a separate character and trimming their name,
but it might become a dedicated feature in the future.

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

## Commands

Both commands and conditional statements are surrounded by `{%` and `%}`.
They can be added both to regular text and replies.
Each of them can have multiple commands, this is done by simply adding another one in a new line.

Commands under text blocks are ran after the player interacts with the displayed text.
Commands under replies will run when clicking the reply.

There are 4 types of commands:
- `{% finish %}` ends the dialogue after the player interacts with the current text or after selecting a reply.
- `{% goto node_name %}` - jumps the dialogue to the node called `node_name`
- Variable assignment, which comes in two flavors:
   - `{% x = 7 %}` sets the variable directly
   - `{% x ?= 7 %}` sets the given value only if the variable does not exist. This will be covered in more detail in the conditional blocks section.
- Function calls: `{% do_something("abc", x) %}`. You can implement your own functions in GDScript as part of the plugin integration.

Variables can contain primitives other than numbers, of course.
```jinja
{% x = 3.5 %}
{% x = "abc" %}
```

On top of that, the right hand side is evaluated as an expression, allowing you to do put many things there:
```jinja
{% x = some_number_returning_function() + 6 %}
{% x = some_string_returning_function() + "_suffix" %}
{% x = A_CONSTANT_WHICH_MEANS_SOMETHING %}
```
In particular, I use constants to encode conversation and quests states, such as `NOT_STARTED = 0`, `IN_PROGRESS = 1`, etc.
These constants have to be defined in the object which runs the commands, which is covered on the integration page.

This is how you attach commands to blocks. Indentation is optional and is not interpreted by the parser.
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

[1]: https://github.com/jkulawik/yads/wiki/Conditional-blocks