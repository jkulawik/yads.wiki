This article describes aspects of the plugin which don't necessarily need to be known if you are following [good practices][1] but might be useful during debugging.

[1]: https://github.com/jkulawik/yads/wiki/Good-practices

## Advanced mixing and internal mechanisms

There are a few things to keep in mind when writing exotic combinations of conditions and block types.

### How the plugin resolves conditional blocks when searching for replies

After displaying a text block, the handler searches for reply blocks until text is encountered.
To find all the possible replies, the handler continues evaluating blocks:
- Dummy block commands are ran
- Text blocks end the search
- Conditional blocks are resolved depending on their contents - this is the part which needs extra explanation.

Before resolving (evaluating) a conditional statement,
the handler looks inside all of its branches to see if they can return a reply.
If all branches of the conditional statement start with text blocks,
the search is terminated, because the conditional statement cannot add replies to our current block.

Let's look at a few examples.

```jinja
{% b ?= 9 %}

For the sake of simplicity, we'll give only one choice to the player.
-> Set b to 9.
	{% b = 9 %}

{% if b == 9 %}
	Common sense will say this would appear - and it will.
{% endif %}
```
The conditional block has no replies, so we end searching for replies, having found only one.

However, if your conditional block contains a reply as the first block inside one of the branches,
the conditional statement will have to be resolved before the player makes a choice.

This can result in confusion **if you set a variable and then try to check it immediately afterwards**.

```jinja
-> Set b to 7.
	{% b = 7 %}

{% if b == 7 %}
	Common sense will say this would appear - but it won't.
{% elif b == 4 %}
	-> This reply will cause the conditions to be resolved while
searching for replies.

	You can put a text block or more replies here too, but what
matters is that the first part is a reply.
{% elif b == 99 %}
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

This behavior should not pop up often when writing regular dialogue, but is worth keeping in mind while debugging.
It is also an argument why you should be careful with combinations of block types inside and after conditional statements.

### Replies after conditional blocks with mixed content

This behavior also affects situations where you add text inside a reply list - this is unadvised.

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
