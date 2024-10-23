# Architecture
GDMSCoder consists of two primary components a Godot GDExtension .dll file called GDMiniScript, and a Godot project written in GDScript.

# Components
## GDMiniScript
GDMiniScript is a GDExtension, a windows .DLL created in C++. This extension is an interface between the Godot engine, and the scripting language MiniScript, written by Joe Strout. MiniScript is a small but powerful scripting language that can easily be embedded into many other programs, to offer end-user scripting capabilities.

GDMiniScript manages the calls from GDScript to the MiniScript engine, and adds some of its own unique elements to take advantage of what Godot offers, that can be used in conjunction with the MiniScript language. This makes it a custom superset of the MiniScript language to make it easy for GDScript programmers to offer the end users of their software, the ability to write their own scripts to interface with and control the Godot program.

Coding games are a perfect example of how this would be used - think of games like Screeps, TIS-100, Robocode and Code Wars. This is not the only application for GDMiniScript however. Anywhere you want your end users to be able to add logic to your program, automate tasks, make decisions, or manipulate data, are possible. The limit is your imagination in what you want to allow your end users to do with your program’s data and functionality.
