## Basic syntax

Lines starting with `#` are comments.
They do not influence the dialogue.

Lines starting with `===` are the start of a dialogue node and contain its name.
For example, you might have a dialogue node: `=== start` to which the dialogue returns until the player exhausts all the options,
or simply as the "main menu" of interactions.

## Text blocks

TODO

## Character changes

TODO

## Replies
The handler searches for replies after displaying a text block and displays them for the player to choose - if any are found.

```
This is how you supply player replies.
-> This is a player choice.
-> This is another one.
Line breaks in replies are allowed.

This is a text block, which will appear after picking a reply.
```
