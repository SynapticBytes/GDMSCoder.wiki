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
# Autoloads
## Auto Save & Quick Scripts

# MiniScriptCode Node
# Signals
# Resource Files

