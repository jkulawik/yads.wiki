## Basic syntax

The syntax for conditionals is the same as for commands,
but starts with the `if|elseif|else` keywords. An `endif` block is needed at the end.
The remainder of the expression is evaluated for being true or false.
Nested conditions are not supported at the moment.

```jinja
{% if x == 1 %}
	Conditional text.
	Tabs are for formatting only and aren't a part of the syntax.
{% elseif x == 2 %}
	Another version of the text.
{% else %}
	Default version of the text.
{% endif %}
```

The `elseif` and `else` parts are optional. The `elseif` part can repeat as many times as you want.
```jinja
{% if x == 1 %}
	Both the elseif and else segment are optional.
{% endif %}
```
```jinja
{% if x == 1 %}
Conditional text.
{% elseif x == 2 %}
Another version of the text.
{% elseif x == 3 %}
Yet another version of the text.
{% endif %}
```

One of the more common usages are replies which will only appear when the condition is satisfied:

```jinja
=== quest
Quest giver:
Did you do the thing I asked you to?
-> Not yet.
	{% finish %}
{% if quest_completed == 1 %}
-> Yes.
	{% goto quest_finished %}
{% endif %}
-> What was I supposed to do again?
	{% goto quest_explanation %}

```

## Dangling commands

If you put commands at the start of a node, the parser will create a so-called dummy block
to run these commands when entering the node. This is useful for all sorts of initialization tasks.

```jinja
=== some_node
{% x = 0 %}
```

Similarly, if you put commands after an if statement, there is no apparent block to attach them to,
so the parser creates a dummy block which will just execute the commands when reached.

```jinja
{% if x == 1 %}
Some text.
{% endif %}

{% x = 0 %}
```

## Null coalescing

`{% x ?= 7 %}` sets the given value only if the variable does not exist.
This is necessary in many ways when writing real dialogue, as trying to access a nonexistent variable in a condition will cause errors,
and using `{% x = 7 %}` will overwrite the value when we might not want it to.

```jinja
=== some_node
{% quest_completed ?= 0 %}

{% if quest_completed == 1 %}
	Congrats.
	{% give_quest_reward() %}
{% endif %}
```

If x was previously set to 1, it will not be set to 0. This allows us to check variables which are set in other parts of the dialogue, but give them a default value to check for if we enter this node first.

In short, when accessing a variable in a condition, it is advised to first make sure it exists by using this operator.

## Mixing content types

Conditions can contain any of the previously covered content.
If the condition is evaluated to true, the contents are added to the dialogue queue.

```jinja
{% if x == 1 %}
	Some character:
	Lorem ipsum etc etc.
	-> Reply 1.
	{% x = 7 %}
	-> Reply 2.
	{% finish %}
{% endif %}
```

This can be used to implement a "main dialogue menu" or dialogues with resumable state.

## Example dialogue

This dialogue will let the player exit conversation at first, and then resume it with a different text.
If the player reads the exposition, coming back to the dialogue will result in the NPC saying to come back later.

```jinja
=== router
# Let's suppose we have defined these constants in our integration script.
# They will likely just correspond to 0,1,2 but are more readable as named constants
{% diego_exposition_state ?= NOT_STARTED %}

{% if diego_exposition_state == NOT_STARTED %}
	Diego:
	Hey new guy, need some help?
	-> Yeah, I could use some.
	{% goto exposition %}
	-> I can figure it out.
	{% diego_exposition_state = IN_PROGRESS %}
	{% finish %}
{% elseif diego_exposition_state == IN_PROGRESS %}
	Diego:
	Changed your mind?
	-> Yes, I need help after all.
	{% goto exposition %}
	-> Nevermind.
	{% finish %}
{% elseif diego_exposition_state == FINISHED %}
	Diego:
	That's all I have for now, see you later.
{% endif %}

=== exposition
Diego:
Imagine this is a lengthy piece of exposition dialogue...
That's all for now, see you later.
{% diego_exposition_state = FINISHED %}
```

## Advanced mixing

There are some things to keep in mind when doing more exotic combinations of conditions, their contents and the blocks that surround them.

### Resolving blocks when searching for replies

After displaying a text block, the handler searches for subsequent reply blocks.
To find all the possible replies, the handler goes through the next blocks and executes them if necessary:
- Dummy block commands get ran on the spot
- Conditional blocks are resolved depending on their contents
- Text blocks end the search on the spot

Before resolving (a.k.a. evaluating) a conditional block,
the handler looks inside all of its branches to see if it can return a reply.
If it cannot, the search for replies is finished.

This behavior is important in the following example:

```jinja
{% b ?= 9 %}

For the sake of simplicity, we'll give only one choice to the player.
-> Set b to 9.
	{% b = 9 %}

{% if b == 9 %}
	Common sense will say this would appear - and it will.
{% endif %}
```

However, if your conditional block contains a reply as the first block inside one of the branches,
the conditional statement will have to be resolved before the player makes a choice,
which can result in confusion.

```jinja
-> Set b to 7.
	{% b = 7 %}

{% if b == 7 %}
	Common sense will say this would appear - but it won't.
{% elseif b == 4 %}
	-> This reply will cause the conditions to be resolved while
searching for replies.

	You can put a text block or more replies here too, but what
matters is that the first part is a reply.
{% elseif b == 99 %}
	Putting a text block here
and a reply afterwards would not cause the block to be resolved early
(if the previous block wasn't present).
	-> This is ok.
{% else %}
	This is the text that will end up appearing,
because the handler had to check the condition before the reply was picked,
and at that time the value of b was still 9, not 7.
{% endif %}

```

This behavior should not be an issue in regular dialogue, but is something worth keeping in mind while debugging.
It is also an argument why you should be careful with combinations of block types inside and after conditional statements.

### Replies after conditional blocks with mixed content

```jinja
{% x ?= 1 %}
Some text.
-> Reply 1.
{% if x == 1 %}
	More text.
	-> Reply 2.
{% endif %}
-> Reply 3.

Even more text.
```
The handler will only show Reply 1, because it will see that the conditional block can't return a reply as its first block.
It will then evaluate the condition, show the text and then give the player Reply 2 and Reply 3, and then show the last text block.

However, if the condition is not fulfilled (e.g. set x to 2), only Reply 1 will be shown, because the handler will only evaluate replies up until the conditional block with regular text. Reply 3 will be skipped entirely, because after selecting the reply the handler looks for regular text to display.

As such, it is recommended to avoid this kind of mixing text and replies.

