***Expanding GDMiniScript with gdms.call() and Aliases***

As well as being a bridge between MiniScript and Godot, allowing MiniScript scripts to run in the Godot environment, GDMiniScript allows you, the developer, to customise the MiniScript language by adding your own functions that do something you want your end users to be able to control. MiniScript has no native UI commands, as it is system and environment agnostic. Apart from the MiniScript `print` command, which even then has to be customised in every environment, as no two languages or operating system treat printing the same way, MiniScript has no built in user interface functions. It doesn't know whether it is running on a headless Raspberry Pi with has no user interaction, in a DOS emulator which only has text input & output via a keyboard, on a tablet using touch controls for input, or on a VR Headset, where the outputs are anything but conventional.

So, you may want your own function for your users to write that, for example, controls Godot Sprites. While I could do this for you, but adding a custom Intrinsic to the GDMiniScript extension, I don't plan at this stage on re-implementing every Godot feature as a GDMiniScript function for end users to use. So I have provided the mechanism for you to use my generic gdms.call() method in the GDMiniScript extension, to be able to call back to GDScript and execute and function you want to write yourself. Additionally, to simplify the cognitive load on your end users scripting, the use of Aliases withing the MiniScript scripts will simplify things for your users, so they don't have to remember complicated gdms.call function calls.

***A Simple Example***

Jumping straight in, here a simple of example that I have implemented to demonstrate, in GDMSCoder.

We want to expand MiniScript and add a function to display a popup window on the screen, with some arbitrary text, and have it disappear after a certain number of seconds. So you write some GDScript code to do this, as you normally would, taking the display string and display time as inputs. The gdms.call to trigger your GDScript method might be something like this.

`gdms.call("my_popup", {"message":message, "display_time":display_time}, call_wait_time)`

This looks complicated, but to be generic enough to match any GDScript function call, there are good reasons. In this example, `my_popup` is the name of you GDScript function to be called. The next parameter, which is the parameters to your GDScript function, everything surrounded by the braces, is passed through as a Dictionary. This means any number of parameters of any type can be passed through as one parameter. The final parameter, `call_wait_time`, is a safety mechanism to time out calls after a set duration, to avoid scripts locking up GDScript code. This is still a work-in-process solution that should hopefully be unnecessary for most cases and may change in future versions.

So, that could be a bit complicated for end users, who may never have programmed before, to figure out. This is where we use Aliases to make things much nicer on your end users.

An Alias is a simple MiniScript function that wraps the gdms.call() method in a more friends function call format, and optionally can add some extra value directly in the MiniScript code. You setup an Alias file as part of developing your project, containing all of the Aliases you wish to offer your end users. It is a separately runable GDMiniSCript script. When your users script is executed, the GDMiniScript extension picks up your alias file, and injects it into the users script before it is compiled for the MiniScript interpreter. So it actually runs as part of the user script, they just never see it. In this example, the alias would look something like this : -

```
pop = function(message, display_time)
	call_wait_time = 0
	return gdms.call("my_popup", {"message":message, "display_time":display_time}, call_wait_time)
end function
```
and instead of the complicated gdms.call() syntax above, your users would simply write

`pop("Welcome to my custom popup",3)`
