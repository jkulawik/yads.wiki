You can follow this tutorial by making a new scene with the handler as root or by adding the handler to one of your game scenes.

Create a handler node by adding a node of type `YadsHandler` or by creating a plain Node (the grey circle one) and attaching [your custom handler script][1].

[1]: https://github.com/jkulawik/yads/wiki/Integrating-the-plugin

If you are doing this as a part of another scene, you will need to call `start()` on the handler to play dialogue, and you can connect to the `finish` signal if you want to do clean up (e.g. when implementing game pause during dialogue). If you are doing this as a separate scene, you can play dialogue by playing the scene (keyboard shortcut: F6).

Drag and drop your dialogue file into the handler's dialogue file property. The plugin comes with an example dialogue (`addons/yads/examples/demo.yads.txt`) which documents most of the features by showing them directly in the YADS syntax. Then, fill in the name of the node the dialogue is supposed to start in - in the case of the example, this is just `start`.
