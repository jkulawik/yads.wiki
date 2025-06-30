Here are a few things to do in order to avoid errors and confusing behavior.

Many of these are related to the way that conditional statements are evaluated when searching for replies.
This issue is discussed in depth [here][2].

[2]: https://github.com/jkulawik/yads/wiki/Advanced:-internal-mechanisms

## Use null coalescing before accessing variables

Null coalescing is discussed in detail [here][1].

[1]: https://github.com/jkulawik/yads/wiki/Conditional-blocks-and-variables#null-coalescing

When writing dialogue, it is common to check variables set in other nodes.
If you simply set the variable, it will overwrite the current value.

```jinja
=== node_1
Bravo, you did a thing.
{% quest_completed = 1 %}
{% goto another_node %}

=== node_2
{% quest_completed = 0 %}

{% if quest_completed == 1 %}
	Congrats.
	{% give_quest_reward() %}
{% endif %}
```

But if the value was not set at all yet and you don't set it either, you will get errors when entering the node and trying to evaluate the variable:

```jinja
=== node_2
{% if quest_completed == 1 %}
	Congrats.
	{% give_quest_reward() %}
{% endif %}
```

This is why we use the `?=` operator; it sets a default value, but only if the variable is not created yet:

```jinja
=== node_2
{% quest_completed ?= 0 %}

{% if quest_completed == 1 %}
	Congrats.
	{% give_quest_reward() %}
{% endif %}
```

## Avoid listing replies after conditional statements

When mixing block types, this extra reply usually leads to inconsistent behavior;
depending on how the condition is evaluated, this reply will show up at different times during dialogue.

```jinja
# AVOID THIS
Some text.
-> Reply 1.

{% if b == 7 %}
	-> Reply 2A.
{% else %}
	-> Reply 2B.

	Additional text.
{% endif %}
-> Reply 3.
```

Reply 3 will appear along Reply 1 and 2A when `b==7`, but otherwise:
- Replies 1 and 2B will appear first
- Reply 3 will appear under additional text.

We can move the last reply before the condition to achieve the same effect without this confusing behavior:
```jinja
# This is ok
Some text.
-> A reply.
-> One more reply.
{% if b == 7 %}
	-> Some reply.
{% else %}
	-> Another reply.

	Additional text.
{% endif %}
```

## Always start branches of conditional statements with the same type of data

When writing conditional statements, make sure that the first blocks in all branches are either replies or text.
In other words, when you write a conditional statement, make it "return" either a reply or text in all branches.

Mixing combinations of replies and regular text in conditional statements can cause the condition to be evaluated early,
which can lead to unexpected behavior.
This is particularly important when you set a variable and then try to check it immediately afterwards,
and in conditional statements put after starting a reply list.

### Recommended styles

#### Every branch starts with the same data type
```jinja
# This is ok
Some text.
-> A reply.
{% if b == 7 %}
	-> Some reply.
{% else %}
	-> Another reply.
{% endif %}
```
```jinja
# This is ok
Some text.
{% if b == 7 %}
	Text version 1.
{% else %}
	Text version 2.
{% endif %}
```
```jinja
# This is also ok
{% if b == 7 %}
	More text.
	-> Replies here are ok.
	-> Another reply.
{% else %}
	Default text. The other text has replies,
but this one doesn't have to - as long as both branches start with text.
{% endif %}
```
```jinja
# This is also ok - note the separate conditions
Some text.
-> Default reply
{% if a == 7 %}
	-> Reply 1
{% endif %}
{% if b == 7 %}
	-> Reply 2
{% endif %}
```

### Examples to avoid

#### Avoid: mixing text and replies
```jinja
# AVOID THIS
Some text.
-> A reply.

{% if b == 7 %}
	Lorem ipsum
{% elif b == 4 %}
	-> Some reply.
{% elif b == 99 %}
	More text.
{% else %}
	-> Another reply.
{% endif %}
```

#### Avoid: optional text between replies
```jinja
# AVOID THIS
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
However, this is ok - although not recommended. Note the lack of `Reply 1`:
```jinja
# Ok
{% x ?= 1 %}
Some text.
{% if x == 1 %}
	More text.
	-> Reply 2.
{% endif %}
-> Reply 3.

Even more text.
```