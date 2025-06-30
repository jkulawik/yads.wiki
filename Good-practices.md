Here are a few things to do in order to avoid errors and confusing behavior.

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

