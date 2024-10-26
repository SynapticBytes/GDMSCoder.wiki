# GDMiniScript Setup in a Godot Project
GDMiniScript is a GDExtension written in C++ and built for Windows as a 64-bit .dll file. GDExtensions are added to your Godot Project as a new node type. It is automatically setup in GDMSCoder. If you are using the extension with your own project outside of GDMSCoder, use the following steps to install it.

1. Copy the following two files into your Godot /bin directory
- gdminiscript.gdextension
- gdminiscript.windows.64.release.dll (this file name may change depending on the build type, architecture and platform being built for)

2. Check the file name and path in the .gdextension file matches the location and name of the .dll file

3. Within your Godot project, add a new child node to your main scene, choosing the node type of GDMiniScript

and that's it! The GDMiniScript GDExtension is now installed and active within your Godot project. Of course, there's more setup required to be able to do anything useful. This is where all of the pre-built scripts and resources in GDMSCoder have done the hard work and built a working environment to fully utilise GDMiniScript. But, you can completely write your own code and build your own UI from scratch, and still use GDMiniScript extension to execute your own GDMiniScript scripts.

# Architecture
## GDMiniScript vs MiniScript
### Intrinsics
### Data Store
### Globals
### Aliases
### Configuration Options
### Aliases

## Initialisation & Code loop

# API Reference
