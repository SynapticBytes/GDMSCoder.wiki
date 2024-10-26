# GMDSCoder UI

When you load up GDMSCoder, you are presented with the editor window. There is a menu bar at the top of the screen, the script editing window in the middle, the script log window under that and if displayed the console window below that. To the right, there are multiple buttons to control script execution, some configuration controls, and several buttons to use with the Quick Scripts feature, along with a couple of test buttons for internal testing only, that will be removed in future versions. The below screenshot is as of v 0.8.0 pre-alpha, so is subject to change. Not all of the menu options have been implemented yet.

## Editor Window
GDMiniScript scripts are written in the editor window. This window is a standard Godot [CodeEdit](https://docs.godotengine.org/en/stable/classes/class_codeedit.html) node, so has all of the advanced code editing features available to this node. There is a syntax highlighting via a custom theme, and more themes will be able to be selected by the end user in future. I have added a custom line/column position display in the bottom right of the editor window. There will also be hotkey substitution functionality added as well, to speed up coding time, where any short string can be designated, when the expand function key is pressed, to be replaced by any arbitrary string.

_Side Note:_ _There is no reason this editor cannot be used to write and edit any text you like, and saved as Godot resource files (currently). The assumptions currently made for using the attached features will be that it is GDMiniScript code however. The project could be easily customised though to allow editing of other programming language or any type of document, if so desired._

![GDMSCoder-UI](https://github.com/user-attachments/assets/19e13f3d-85e2-4c8e-b607-e8beb9a01011)

## Auto Save & Quick Scripts

All scripts are saved as Godot resource files (.tres). This allows them to be edited direct;y from the Godot project editor if necessary, although trying to edit the actual script text this way isn't recommended as it is a a small label sized text box in the Godot UI, so not easy to do for large multi-line text information. I would prefer scripts have their own custom .gdms extension, but further investigation to see if I can write a custom Godot Editor plugin to facilitate editing in the Godot UI needs to happen, before this will occur.

### ***Auto-Save***
The editor can be configured to auto-save the current script being edited every X minutes. At the moment the duration must be set manually through a configuration variable, but will be optionally exposed to the end user in a future update. If there is a need, I can also configure this to every X seconds, instead of minutes.

If a user realises they have made a recent mistake and wish to revert to the auto-save, there is a _revert_ menu item under the _File_ menu. There is however no history to auto-saves. Once a new auto-save is saved, the previous version is gone. This could be a potential future update to have an auto-save history.

### ***Quick Scripts***
Similar to the auto-save, a quick script is a user-controlled snapshot of the current script state. There are three quick script slots available to save or load by clicking on the required slot button. This is a quick way to make changes and test out code safely, with the ability to quickly save and re-load one of the three available quick-script saves, without having to go through the _File->Save/Load_ process instead. Users should be aware however that to provide minimal interruption to the coders flow, the save is immediate, so will overwrite the save slot requested, with no questions asked. Similarly, the load immediately loads up the script saved in that quick-script slot, overwriting what is on the screen, although it will activate and auto-save first if the script has been changed since loading, so the user does have one shot at recovering their overwritten script if they loaded a saved on by accident.

At the moment, there is no indication of what is in these slots before saving/loading. A future update will provide a little more context around the contents of the quick scripts, but the form of this is yet to be decided.

Quick Scripts are stored in a _save_ sub-directory of the _user:://_ directory. They have their own class type of QuickScripts, rather than the UserScript class of user scripts, so should not be saved & loaded via the normal file save/load menu items at this time. *note the issue is not trapped currently and will cause a Godot error is attempted. This will be fixed as a priority in an upcoming release*. A future enhancement may see these combined into a generic GDMSScript class. While this is highly desirable, it would be a compatibility breaking change, so is not without consequences. *** ***Early adopters please be aware of this*** ***

### ***User Scripts***
The scripts being edited can be saved and loaded via options under the _File_ menu. These scripts are stored in the *user://* folder that Godot provides as standard. The file dialog is a standard Godot [FileDialog](https://docs.godotengine.org/en/stable/classes/class_filedialog.html) class with basic configuration. At the moment, the user has choice where under this structure they put the script files. You may want to use this folder for your own software purposes and restrict user scripts to a certain location. Checkout the Godot documentation on this class if you wish to further modify the dialog behaviour.

### ***Menu Bar***
#### File Menu
As mentioned above, the _File_ menu allows users to _Save_, _Save As_ and _Load_ their scripts from the Godot file system, using the standard Godot FileDialog. This should be fairly self-explanatory. Note there is a check upon trying to load a new script, if the current script has been changed, to confirm the changes are to be discarded.

The other current option available is the _Revert to Autosave_ menu option. This will load up the last auto-saved script. Note the unsaved changes check is not currently done on a revert.

#### Script Themes
Script Themes are a current feature of the Godot CodeEdit node, but at the moment can only be configured manually via the ScriptTheme.gd Godot GDScript and the script_theme.tres resource file, stored under the _custom_ file in the project tree. The menu option is there to allow the end user to load, save and edit their own custom colours in future. This is an optional feature, so low priority currently.

### ***DevTools***
The DevTools menu should only appear for you, the developer, while coding your program. It is intended to be an easy way to modify the GDMSCoder configuration values. This is an example of where this editor is useful for more than just GDMiniScript editing.

#### Load/Save Aliases
The _Load Alias_ and _Save Alias_ menu options do exactly what they save - load and save alias scripts. Aliases are in fact GDMiniScript scripts and are a core concept to you being able to expand GDMiniScript with your own GDScript functions. A separate page is required to fully explain, so proceed to [Expanding GDMiniScript](https://github.com/SynapticBytes/GDMSCoder/wiki/Expanding-GDMiniScript) page for more information.

#### Edit Configuration (yet to be implemented)
This option will allow you to load and edit the global configuration file which contains various parameters that control how GDMSCoder and GDMiniScript work. This will be explained in detail on the [Configuration](https://github.com/SynapticBytes/GDMSCoder/wiki/Configuration) page

#### Open Watch Window (optional, yet to be implemented)
This is a debugging idea of mine, to enable monitoring values being passed between GDMSCoder and GDMiniScript, to assist debugging. This may never be implemented, depending on whether there is a demand and feasibility.

#### Load/Save Expanders
This will be where the text expansion configuration resource can be loaded, edited and saved. Text expansions allow you to type a short text string followed by the expansion trigger key, and have that short string expanded into a longer string. For example, typing `fun` and pressing the `~` key, will replace the `fun` string with a function definition snippet, and position the carat at the first input parameter of the function.

This will be future functionality. Currently, there is a small number of expanders hard coded in the MiniScriptCode.gd script. Search for the definition of the `shortcut_mappings` variable to check out the current expansions possible. The expander character can also be configured here currently.

#### TestGlobal
This is purely a debugging function, also associated with the three testing buttons below the QuickScript buttons in the UI. This will likely be deleted before too long.
