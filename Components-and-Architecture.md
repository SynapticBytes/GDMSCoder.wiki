# Architecture
GDMSCoder consists of two primary components a Godot GDExtension .dll file called GDMiniScript, and a Godot project written in GDScript, which is primary focus of this repository, and will be referenced as GDMSCoder from now on, instead of using some more verbose reference such as “GDMSCoder Godot Project components” or similar. Hopefully the context in which it is referenced makes it clear whether we are discussing the whole repository, or just the Godot project components.

# Components
## [GDMiniScript](https://github.com/SynapticBytes/GDMSCoder/wiki/GDMiniScript)
GDMiniScript is a GDExtension, a windows .DLL created in C++. This extension is an interface between the Godot engine, and the scripting language [MiniScript](https://miniscript.org), written by [Joe Strout](https://github.com/JoeStrout). MiniScript is a small but powerful scripting language that can easily be embedded into many other programs, to offer end-user scripting capabilities.

GDMiniScript manages the calls from GDScript to the MiniScript engine, and adds some of its own unique elements to take advantage of what Godot offers, that can be used in conjunction with the MiniScript language. This makes it a custom superset of the MiniScript language to make it easy for GDScript programmers to offer the end users of their software, the ability to write their own scripts to interface with and control the Godot program.

Coding games are a perfect example of how this would be used - think of games like Screeps, TIS-100, Robocode and Code Wars. This is not the only application for GDMiniScript however. Anywhere you want your end users to be able to add logic to your program, automate tasks, make decisions, or manipulate data, are possible. The limit is your imagination in what you want to allow your end users to do with your program’s data and functionality.

To date, GDMiniScript is only written for the Windows operating system, and only supports development in GDScript. This may change in future versions if there is enough demand.

## GDMSCoder

As mentioned above, the GDMSCoder component of this repository refers to what you, as a software developer, will build around, develop and interact with when creating software in the Godot Engine Editor/IDE using GDScript as your development scripting language.

GDMSCoder is meant to be an examplar script editor and minimal IDE which can be embedded in you Godot software, to allow your end user the ability to write enhanced MiniScript scripts. It has the usual editor features such as saving and loading, custom themes and pretty formatting, hot key shortcuts, as well as some IDE features such as compile error checking and running of scripts. Optional features include a console log and a script log window, and even a special section for developer tools, to allow you to write your own custom extensions of the GDMiniScript language, within GDMiniScript, which is a foundational principal of implementation itself.

GDMSCoder is built, and can run, as a stand-alone program as well. Loading the project and running provides an environment where MiniScript code can be written and executed, with text output being displayed in the script log window. It also has a built-in test function to try out a GDMiniScript language extension which adds a Popup function, which can display a popup label on the screen. The built-in functionality will expand over time, with GDMSCoder becoming more capable of writing various stand-alone programs without having to do any GDScript coding at all.


