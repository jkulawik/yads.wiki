Welcome to the YADS wiki!


## Introduction

TODO

## Features

- Node-based nonlinearity; you can jump to any node from anywhere in the dialogue
- BBCode support; the script syntax does not collide with BBCode, meaning you can put it in the scripts directly
- Character changes
- Player replies / choices
- Conditional text and replies
- Executing code from the dialogue script
- Custom script functions
- GUI customization with a a fully realized example GUI
- Syntax highlighter for the Godot editor
- Partial compability with Jinja templates; this enables partial syntax highlighting in Github docs and VS Code.

## Terminology

Throughout the documentation you will find terms which might not be self-explanatory.

**Handler**: the Godot node which processes your dialogue file.

**Node**: a section of your dialogue which can be jumped to. Not to be confused with regular Godot nodes.

**Reply / response**: One of the text choices given to the player to select.

**Command**: a general name for code snippets `{% x = 7 %}` and special directives - e.g. `{% finish %}`.

**Block**: the internal data structure which cobbles together parts of what you put in dialogue scripts.

Most commonly it refers to a regular text, a reply, or a conditional statement (which can contain other blocks inside).
Commands "attach" to text and reply blocks, and character changes attach to text blocks.
There also exist dummy blocks which hold commands which have no other block to connect to.

