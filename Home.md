![](https://img.itch.zone/aW1nLzIxODk3NjMwLnBuZw==/original/TnZikq.png)
# YADS Wiki
Welcome to the documentation of Yet Another Dialogue System!

YADS is a lightweight, text-based dialogue system for Godot 4.

The plugin is available for purchase on [itch.io](https://swampguru.itch.io/yads).

For questions and help I invite you to the [YADS Discord server](https://discord.gg/z7PMawMHPs).

Issues can be reported there or directly in this repository.

## Features

- Node-based nonlinearity; you can jump to any text node from anywhere in the dialogue
- BBCode support; the script syntax does not collide with BBCode, meaning you can put it in the scripts directly
- Character changes with metadata
- Player replies / choices
- Conditional text and replies
- Executing code from the dialogue script
- Easily add and integrate custom script functions
- GUI customization with a a fully realized example GUI
- Syntax highlighter for the Godot editor
- gettext / PO file translations
- Partial compability with Jinja and Twig template languages; this enables a degree of syntax highlighting in GitHub docs, Discord and VS Code.

## Start here

1. [[Basics]]
2. [[Integrating the plugin]]
3. [[Quick start]]

At this stage you should have a working set-up to experiment with.
Useful next steps:
* If you need more than a simple text box with a character name, check out [[Extending the plugin for your use‐case]].
* Before writing real dialogue you will definitely need to check out [[Conditional blocks and variables]].
* Once you're familiar with writing dialogue, make sure to read about [[Good practices]].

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

