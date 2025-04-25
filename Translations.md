YADS comes with a translation plugin which allows you to add your dialogue files to POT generation.

To add dialogue files to translations, go to `Project Settings > Localization > POT generation` and add all your dialogue files to the list.
More information about working with POT translations in [the gettext Godot docs][1].
Note that you don't necessarily need the gettext tools, as Poedit allows you to update `.po` files with the `.pot` templates.

[1]: https://docs.godotengine.org/en/stable/tutorials/i18n/localization_using_gettext.html

At the moment YADS does not support CSV translations. However if you are using those, don't worry - gettext and CSV can work at the same time in Godot. You simply have to add both the `.translation` and `.po` files in `Project Settings > Localization > Translations` and Godot will figure the rest out.