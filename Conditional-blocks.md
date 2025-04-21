## Basic syntax

TODO

## Mixing content types

TODO

## Dangling commands

TODO

## Null coalescing

`{% x ?= 7 %}` sets the given value only if the variable does not exist.
This is necessary in many ways when writing real dialogue, as trying to access a nonexistent variable will cause errors.

In short, when accessing a variable in a condition, it is advised to first make sure it exists by using this operator.

TODO example

## Resolving blocks when searching for replies

After displaying a text block, the handler searches for subsequent reply blocks.
To find all the possible replies, the handler goes through the next blocks and executes them if necessary:
- Dummy block commands get ran on the spot
- Conditional blocks are resolved depending on their contents
- Text blocks end the search on the spot

Before resolving (a.k.a. evaluating) a conditional block,
the handler looks inside all of its branches to see if it can return a reply.
If it cannot, the search for replies is finished.

This behavior is important in the following example:

```liquid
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
which can result in unexpected behavior.

```liquid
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
	By extension, putting a text block here
and a reply afterwards would not cause the block to be resolved early.

	-> This is ok.
{% else %}
	This is the text that will end up appearing,
because the handler had to check the condition before the reply was picked,
and at that time the value of b was still 9, not 7.
{% endif %}

```
This behavior should not be an issue in regular dialogue, but is something worth keeping in mind.
It is also another argument why you should be careful with combinations of block types inside and after conditional statements.
