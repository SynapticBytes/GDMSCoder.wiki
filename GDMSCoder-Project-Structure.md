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
## Auto Save & Quick Scripts

# MiniScriptCode Node
# Signals
# Resource Files

