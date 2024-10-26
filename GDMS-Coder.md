# GMDSCoder Godot Project Architecture

## GDMSCoder UI
When you load up GDMSCoder, you are presented with the editor window. There is a Menu bar at the top of the screen, the script editing window in the middle, the script log window under that and if displayed the console window below that. To the right, there are multiple buttons to control script execution, some configuration controls, and several buttons to use with the Quick Scripts feature, along with a couple of test buttons for internal testing only, that will be removed in future versions. The below screenshot is as of v 0.8.0 pre-alpha, so is subject to change. Not all of the menu options have been implemented yet.

### Editor Window
GDMiniScript scripts are written in the editor window. This window is a standard Godot [CodeEdit](https://docs.godotengine.org/en/stable/classes/class_codeedit.html) node, so has all of the advanced code editing features available to this node. There is a syntax highlighting via a custom theme, and more themes will be able to be selected by the end user in future. I have added a custom line/column position display in the bottom right of the editor window. There will also be hotkey substitution functionality added as well, to speed up coding time, where any short string can be designated, when the expand function key is pressed, to be replaced by any arbitrary string.

![GDMSCoder-UI](https://github.com/user-attachments/assets/19e13f3d-85e2-4c8e-b607-e8beb9a01011)

### Auto Save & Quick Scripts
#### ***Auto-Save***
The editor can be configured to auto-save the current script being edited every X minutes. At the moment the duration must be set manually through a configuration variable, but will be optionally exposed to the end user in a future update. If there is a need, I can also configure this to every X seconds, instead of minutes.

If a user realises they have made a recent mistake and wish to revert to the auto-save, there is a _revert_ menu item under the _File_ menu. There is however no history to auto-saves. Once a new auto-save is saved, the previous version is gone. This could be a potential future update to have an auto-save history.

#### ***Quick Scripts***
Similar to the auto-save, a quick script is a user-controlled snapshot of the current script state. There are three quick script slots available to save or load by clicking on the required slot button. This is a quick way to make changes and test out code safely, with the ability to quickly save and re-load one of the three available quick-script saves, without having to go through the _File->Save/Load_ process instead. Users should be aware however that to provide minimal interruption to the coders flow, the save is immediate, so will overwrite the save slot requested, with no questions asked. Similarly, the load immediately loads up the script saved in that quick-script slot, overwriting what is on the screen, although it will activate and auto-save first, so the user does have one shot at recovering their overwritten script if they loaded a saved on by accident.

At the moment, there is no indication of what is in these slots before saving/loading. A future update will provide a little more context around the contents of the quick scripts, but the form of this is yet to be decided.


