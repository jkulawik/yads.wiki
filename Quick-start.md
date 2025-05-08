You can follow this tutorial by making a new scene with the handler as root or by adding the handler to one of your game scenes.

If you wish to create a custom GUI, the simplest way is to copy the provided scene and edit it to your liking.
For more details, check out [this article][2]. You will then need to a create [a custom handler script][1] to supply your new GUI to the plugin. You can also create your own executor script to integrate the dialogue functions into your game; it is also supplied via the custom handler.

[1]: https://github.com/jkulawik/yads/wiki/Integrating-the-plugin
[2]: https://github.com/jkulawik/yads/wiki/Customizing-the-GUI

Now, in the scene where you want to play dialogue, create a handler node by adding a node of type `YadsHandler` or by creating a plain Node (the grey circle one) and attaching your custom handler script.

Drag and drop your dialogue file into the handler's dialogue file property. The plugin comes with an example dialogue (`addons/yads/examples/demo.yads.txt`, which is [shown as a part of this repository][3]) which documents most of the features by showing them directly in the YADS syntax. Then, fill in the name of the node the dialogue is supposed to start in - in the case of the example, this is `basics`.

[3]: https://github.com/jkulawik/yads/blob/main/demo.yads.txt

Then you can play the dialogue:
* If you are doing this as a part of another scene, you will need to call `start()` on the handler to play dialogue, and you can connect to the `finish` signal if you want to do clean up (e.g. when implementing game pause during dialogue).
* If you are doing this as a standalone scene, you can play dialogue by playing the scene (keyboard shortcut: F6).

You can click through the dialogue and read the source `.yads.txt` file to see what it can do. The features are also documented [here][4] with a bit more detail.

[4]: https://github.com/jkulawik/yads/wiki/Basics

To write your own dialogue, right click somewhere in your Godot project (we have a `text/dialogue` folder sitting next to translation data`), then `Create New > TextFile`. We recommend to make the extension of these files be `.yads.txt`.

To edit the file, simply double click it to open it in the script editor. If the file is not colored by default, go to `Edit > Syntax Highlighter (last item on the list)` and select YADS.