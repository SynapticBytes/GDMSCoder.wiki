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
Some understanding of MiniScript would be very useful to gain a full understanding of what GDMiniScript is doing under the hood. I Suggest reading the excellent MiniScript manuals available at http://miniscript.org and joining the MiniScript discord if you wish to discuss the language in detail with the dedicated community. For now, I will provide a high-level overview in the context of GDMiniScript and hope it makes sense at that level.

The MiniScript interpreter takes the script code as a string of text, parses (or pseudo-compiles) it to check for obvious errors, and if none are found, it passes the compiled code along the the main game loop. This loop executes the script in a time-sliced manner, just like the _process method in Godot, running as much of the code as it can in it's allotted time slice each loop, then pausing and resuming from where it left off when the next loop begins, until it reaches the end of the script (or loops forever/until the host program stops the interpreter, if there is no end in the script itself).GDMiniScript attempts to mirror MiniScript in executing the script code, with it's own game loop calling the MiniScript interpreter when each _process loop would run in Godot. 

## Variables and MiniScript Globals
As mentioned above, the Godot and MiniScript data environments are not a 1:1 match, so GDMiniScript handles marshaling data types between the two environments with data conversion routines doing the hard work. However, as the data types are not 100% compatible, there are some assumptions made on data being passed around, and some types are just not compatible between the two so have restrictions. Most of these restrictions will be rare cases however, and as of pre-alpha 0.8.0, will be treated on a case-by-case basis from user report, to identify, prioritise and resolve issues if possible. Issues can be raised in this GitHub repo if users of GDMSCoder come across them and would like them addressed.

One thing to note is how variable scope in MiniScript works. Read the MiniScript manual for details, but for GDMiniScript purpose the use of the MiniScript `globals` environment is very important. This is the highest level of data container within MiniScript. Anything stored in globals is available from anywhere in MiniScript. GDMiniScript exposes access to the MiniScript `globals` environment, allowing it to be accessed from GDScript for both storage and retrieval of values across the two environments. An important point is that this environment is local to each executing MiniScript script run.

### Accessing MiniScript Globals from GDScript
There are currently two methods provided by GDMiniScript to GDScript, to allow access to variables in the current MiniScript Global Context.

#### get_ms_global & set_ms_global
Usage is best explained with the following trivial GDScript example

```
func _on_pressed():
	var global_value = %GDMSEditor.get_ms_global("test_var")
	text = str(global_value)
	%GDMSEditor.set_ms_global("godot_variant",global_value, true)
```

In this example, %GDMSEditor is the unique node name for the GDMiniScript extension. When the `_on_pressed` event is triggered, a variant variable is assigned the value of the MiniScript variable "test_var", if it exists, when the get_ms_global method is called. If the named variable does not exist in the Global context, a null value is returned. If  there is an error looking up the value due to unforeseen circumstances, the executing script will be stopped and a log message printed. 

When this method is called, if it is successful, a `gdms_global_received` signal will be emitted with parameter values of the variable name and variable value retrieved. This could be used by other nodes in your project, to trigger them (via the initial method call and the resulting signal) to process the global value.

The next line simply sets the current nodes `text` property. As the value returned is a variant, that value is then cast to a string to match the property type.

The last line of code uses the `set_ms_global` method to store the retrieved value back into the Global context, converting it from a Godot Variant type, to a MiniScript Value type in the process. The variable name stored to is "godot_variant". 

When this method is called, if it is successful, a `gdms_global_set` signal will be emitted with parameter values of the variable name and variable value set. This could be used by other nodes in your project, to notify them that a Global variable has been updated via GDScript.

Note the final boolean parameter to the call. This is auto_global flag. When this is false, a check will be performed before creating a new Global variable, to see if that variable already exists. If it does not exist in the Global context, the call will fail and return false. This avoids having GDScript code polluting the MiniScript Global context with new variables which are outside of the user script control. If auto_global is set to true, either an existing Global variable that matches the name will have its value updated, or a new variable with this name will be created, and the call will return true.

One other condition will return a false value from this call. If, for some reason, the GDMiniScript virtual machine does not exist, a false value will be returned and a log message printed.

Keep in mind when using this method, that you are updating variables that the user scripts also have access to, so you have to be careful that you are not overriding variable values that they are trying to use in their scripts.

### Preserving Globals

GDMiniScript takes the globals access one step further, and is able to preserve a copy of the MiniScript globals environment between execution of different script files. There is a configuration parameter for GDMiniScript, called `_preserve_globals` which when set to true, makes a copy of the globals when required, and restores it when a new script is executed. This allows preservation of environment data and sharing across multiple script invocations. Of course, this could lead to some data conflicts if not used carefully, so can be disabled if not necessary, and a while new variable context will be created each time a new script is run.

## GDMiniScript Data Store
On top of the MiniScript `globals` environment, GDMiniSCript has it's own internal data store, called, perhaps unoriginally, the `Store`. This store is used internally in GDMiniScript for several internal data management purposes, but has some use now, and will have more use in the future, to allow additional functionality to be built into GDMiniScript that does not necessarily need to interact with the MiniScript interpreter directly, and to allow your GDScript code to interact with GDMiniScript if end user scripts are not involved (for example, extension configuration data). To provide the simplest implementation, all variables are stores as Variants, so it is up to you to do any required type checking yourself.

### set_var, get_var and has_var
There are three methods available in the GDMiniScript extension to manipulate these Store variables, and their usage is very basic.

```
<GDMiniScriptNodeName>.set_var(variable_name: String, variable_value: Variant)
```

This simply saves the value of the variable `variable_value` into the named variable `variable_name`.

```
var stored_variable_value = <GDMiniScriptNodeName>.get_var(variable_name: String)
```

This returns the value in the stored variable, or null if the variable does not exist.

```
bool stored_variable_value = <GDMiniScriptNodeName>.has_var(variable_name: String)
```

This returns `true` or `false` depending on whether the named variable exists in the store

## Intrinsics
An Intrinsic in the context of GDMiniScript is an extension to the MiniScript language, adding custom function/method calls (from now on, I will use these terms interchangeably) that may add new functionality to the language to do things that native MiniScript does not do, such as adding Godot UI element control directly into MiniScript, or just act as the glue that joins the two interfaces of MiniScript and Godot together, such as moving data between the two language, which have slight different data and variable structures, so need some translation across the interface.

Currently, there are only three custom intrinsics built into GDMiniScript. For identification purposes to easily tell the difference between pure MiniScript code, and additional GDMiniScript extensions, each of these intrinsics is prefixed by the namespace _gdms._ : -
- gdms.print - prints a string to the GDMSCoder script log window
- gdms.log - prints a string to the GDMSCoder console windows
- gdms.call - the heart and soul of GDMiniScript. It's the glue that binds MiniScript code to your GDScript code, and is enhanced with the use of Aliases, allowing you to expand the language your end users write in their scripts. See the _Expanding GDMiniScript_ page for more details.

