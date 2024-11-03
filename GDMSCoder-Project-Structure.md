# Overview
GDMSCoder is written as a stand-alone editor and IDE for running GDMiniScript scripts and has just once main scene. To implement it in your own project, you will have to understand some Godot fundamentals such as how scenes work, auto-loads and signals. This documentation is written on the assumption that you understand these concepts enough to make the changes required to integrate into your code. Future versions of GDMSCoder will try to make the integration process a little easier, by bundling out the project structure into a more plug-and-play solution that doesn't require a lot of work to add to an existing Godot project.

Below are brief descriptions of the core components and concepts that make up the project, but in the end, reading through the code is the best way to understand how everything works in detail. The code is lightly commented currently as some of the internal structure is still a work in progress and subject to change, but more comments will be added as the implementation is enhanced and finalised towards a version 1 release.

# Main Node
The Main Node is a simple Node2D node that acts as the parent to all of the GDMSCoder nodes, and the attached Main.gd script handles the initial definition and setup of the environment that the editor and GDMiniScript extension requires. Processes performed are : -
  - Create instances of custom classes for QuickScripts, Config and Script_theme for child nodes to access
  - Setup global variables for the configuration parameters and loads the configuration file if it exists, otherwise initialises default values
  - Manage what happens with GDMiniScripts being edited, if the application quits
  - Sets up signals for Auto-save and QuickScript processing
  - Loads the configured Script_theme if there is one, otherwise sets up a default
  - Starts the Auto-save timer if one is configured
  - Sets up the functions for saving & loading Auto-save and QuickScripts

# MSController Node
MSController is the GDMiniScript GDExtension node. It extends GDMiniScript, enabling the extension to be used within your code. The expectation is that this node will have Godot `UniqueName` to allow it to be access from anywhere in the scene via this name. This allows you to make the MDMiniScript method calls using simple syntax such as 
>%MSController.load_aliases(_alias-script_)

This node also acts as the control point for signals passing between GDSCript and GDMiniScript. If you inspect the signals on this node, you will see the connects for the GDMiniScript bult-in Intrinsic functions, and see how they are linked to the GDScript methods that implement what happens when signalled by GDMiniScript.

As well as being the hook into the GDExtension, it also provides the following functionality in the attached MSController.gd GDScript : -
  - Loads your project specific aliases.tres resource file and sends it to GDMiniScript, to inject into the user scripts whenever they run. An aliases resource file is not mandatory, and will be ignored if it doesn't exist, so it's up to you if you wish to use this functionality, but I highly recommend it if you are providing your own custom GDMiniScript functions to your end users
  - Contains the GDScript functions you want to execute when your Alias functions are called by your end user scripts. In GDMSCoder, this is the simple `my_popup` function, so is fairly succinct. If you are using significant numbers of Alias functions, it may make more sense to break them out into their own scripts. In which case, you can use the code in MSController as shell functions to facilitate the interface with GDMiniScript, and pass the call values onto your own GDScript code living elsewhere in your project. This is a current architecture limitation in GDMiniScript that may be enhanced in future versions to make it easier to trigger your alias functions directly where they live in your project, without requiring this intermediate function definition.

# Autoloads
GDMSCoder uses a couple of [Autoload](https://docs.godotengine.org/en/stable/tutorials/best_practices/autoloads_versus_internal_nodes.html) scripts to facilitate singleton access to some features. This was done early in code development as a recommended way to avoid some global access issues. I'm no longer convinced this is the best way to handle these functions, but for the sake of progress, they work and I have not had time or reason to consider refactoring at this stage. However, this may change in future versions.

Two Autoload scripts exist to manage Quickscripts
***Auto.gd***
This script is not attached to any node. It is added in _Project->ProjectSettings->Globals_ where Autoloads are defined, which makes its functionality available across all scenes in the project. Within this script is defined the signals for Auto-save and QuickScripts and some fwork in progress functionality around tracking when Quickscripts are updated. This can largely be ignored for now, but is required with the GDMSCode in version 0.8.0 pre-alpha at least.

There is also a generic status logging function called `slog` which sends colour coded text strings to the LogView window, for use in debugging and to help display runtime log messages of various warning levels. This is currently in use in Main.gd to notify whenever an autosave of the currently open script is done, but can be used by any script if additional functionality needs to be logged in the in-game console log window.

***SaveLoadButtons.gd***
This script simply emits the signal to load or save the specific QuickScript depending on which QuickScript button is pressed. This code is definitely up for review in future, for moving within the main editor code, and possibly replacing the fixed three QuickScript slots, with a more generic way of handling QuickScripts. For now, it works, so if it isn't broken, I'm not fixing it yet.

## Auto Save & Quick Scripts
GDMSCoder implements two mechanisms to help GDMiniScript coders with the save/load process for their scripts.

***Auto Save***

The current script being edited in GDMSCoder will be automatically backed up every N minutes, where N is a number setup in the configuration parameters resource file. In additional to this parameter, there are two additional booleans that can be set to determine whether the last autosave is reloaded when GDMSCoder starts, and whether the current script is saved when the application quits.

These values can be set directly in the Godot IDE by editing the 'config.tres' file under the 'custom' folder. There is also plans for a future update to the 'DevTools' menu items, to allow editing these values while GDMSCoder is running.

Note the class of the AutaSave resource file is `QuickScripts`.

***Quick Scripts***

Quick Scripts (Class: QuickScripts) was designed to allow the person writing their GDMiniScript code to quickly save or load the current script with one button, instead of having to go through the 'File->Load/Save' menus just to try out code variations and revert back quickly, and also as a way to have some quickly accessible template code. As such, I wanted to have the quickest way possible to manage this process. There are three quick save slots available. The current implementation is therefore a set of six buttons. Three to save each slot, and three to load each slot. While this is a fixed limit, the other option of having a variable number of slots would require at least two button/mouse clicks to save & load. Time and feedback from the community will influence the future direction of how this should ultimately be implemented.

One compromise to again provide a speedy process is that there is limited feedback and validation of the save/load processes. This does mean that saving & loading are instant processes that overwrite the selected save slot with the current script, and similarly wipe out the currently edited script, reloading the save slot instantly. One feature was added to help when a load overwrites your script by accident. If enabled, the AutoSave will backup the existing script before it is overwritten. This means if you accidentally load a QuickSave script over top of your existing script, you have until the next AutoSave interval, to revert back to the script being edited before the QuickScript was loaded. But if not done before the next AutoSave interval is triggered, your previous edits are lost forever.

# MiniScriptCode Node
This is the main editor node which implements a Godot CodeEdit window, and enhances it with additional functionality. AS such, it is the most complicated part of GDMSCoder. Further documentation on all it's features will be added at a later date in a separate page

# Signals
There are a number of signals used across the code and within the GDMiniScript library itself, to control functionality. More documentation of these will be provided at a later date.

# Resource Files
Multiple Resource files (.tres) are used in GDMSCoder. Here's a quick overview: -
- Resources/Aliases.tres - contains the GDMiniScript alias code to be injected into each user script when it executes
- custom/config.tres - contains the configuration parameters used by GDMSCoder and GDMiniScript
- GDMSExamples/* - all of the .tres files in this folder are example UserScripts that users can load into the editor
- Script_Themes/* - the .tres files in this folder are the different script theme settings that will be available. This is a WIP not yet implemented and subject to change. The current theme is hard coded into the ScriptTheme.gd GDScript file under the Scripts folder
- user://save/quick_script_* - these files are the QuickScripts saved user scripts, where the * is replaced with the current QuickSave number. These are not directly editable by the user, however loading them into the editor is not currently trapped and will crash the program if attempted. This will be fixed in the next next major update to rejecting these files if an attempt is made to load them, or to try and hide them completely from the user

Some changes to this list are to be expected as functionality is refined. Names may change, locations may change, more resource files may be added, or some of the above may be consolidated.

