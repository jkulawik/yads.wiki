Welcome to the YADS wiki!


## Introduction

TODO

## Features

TODO

## Terminology

Throughout the documentation you will find terms which might not be self-explanatory.

**Handler**: the Godot node which processes your dialogue file.

**Node**: a section of your dialogue which can be jumped to.

**Reply / response**: One of the text choices given to the player to select.

**Command**: a general name for code snippets `{% x = 7 %}` and special directives - e.g. `{% finish %}`.

**Block**: the internal data structure which cobbles together parts of what you put in dialogue scripts.

Most commonly it refers to a regular text, a reply, or a conditional statement (which can contain other blocks inside).
Commands "attach" to text and reply blocks, and character changes attach to text blocks.
There also exist dummy blocks which hold commands which have no other block to connect to.

