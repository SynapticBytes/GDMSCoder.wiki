# GDMiniScript Setup in a Godot Project
GDMiniScript is a GDExtension written in C++ and built for Windows as a 64-bit .dll file. GDExtensions are added to your Godot Project as a new node type. It is automatically setup in GDMSCoder. If you are using the extension with your own project outside of GDMSCoder, use the following steps to install it.

1. Copy the following two files into your Godot /bin directory
  - gdminiscript.gdextension
  - gdminiscript.windows.64.release.dll (this file name may change depending on the build type, architecture and platform being built for)

2. Check the file name and path in the .gdextension file matches the location and name of the .dll file

3. Within your Godot project, add a new child node to your main scene, choosing the node type of GDMiniScript

and that's it! The GDMiniScript GDExtension is now installed and active within your Godot project. Of course, there's more setup required to be able to do anything useful. This is where all of the pre-built scripts and resources in GDMSCoder have done the hard work and built a working environment to fully utilise GDMiniScript. But, you can completely write your own code and build your own UI from scratch, and still use GDMiniScript extension to execute your own GDMiniScript scripts. Read on through this documentation and the rest of the GDMSCoder to figure out how to build your own system from scratch, or to start with the base GDMSCoder project and extend it to meet your needs.

# Architecture
## GDMiniScript vs MiniScript
MiniScript is a great scripting language for embedded in just about any environment you can think of. The library as used in GDMiniScript is plain C++ code, so can be used anywhere you can build a C++ library for. GDMiniScript is founded on this core MiniScript library, and acts as a bridge between the MiniScript code and GDScript. GDMiniScript provides the full functionality of the MiniScript language and adds some additional custom language elements (instrinsics) to help work better with the Godot environment. Any MiniScript program which only uses text output can be loaded in Godot as as a string, and sent to the GDMiniScript extension, and have the result returned back to GDScript.

## GDMiniScript Environment and Process flow
Some understanding of MiniScript would be very useful to gaina  full understanding of what GDMiniScript is doing under the hood. I Suggest reading the excellent MiniScript manuals available at http://miniscript.org and joining the MiniScript discord if you wish to discuss the language in detail with the dedicated community. For now, I will provide a high-level overview in the context of GDMiniScript and hope it makes sense at that level.

The MiniScript interpreter takes the script code as a string of text, parses (or pseudo-compiles) it to check for obvious errors, and if none are found, it passes the compiled code along the the main game loop, where it executes the script in a time-sliced loop, running as much of the code as it can in it's alloted time slice each loop, then pausing and resuming from where it left off when the next loop begins, until it reaches the end of the script (or loops forever/until the host program stops the interpreter, if there is no end in the script itself).

GDMiniScript attempts to mirror MiniScript in the executes the script code.

## Intrinsics
An Intrinsic in the context of GDMiniScript is an extension to the MiniScript language, adding custom function/method calls that may add new functionality to the language to do things that native MiniScript does not do, such as adding Godot UI element control directly into MiniScript, or just act as the glue that joins the two interfaces of MiniScript and Godot together, such as moving data between the two language, which have slight different data and variable structures, so need some translation across the interface.

## Data Store
## Globals
## Aliases
## Configuration Options
## Aliases

## Initialisation & Code loop

# API Reference
