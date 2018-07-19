The goal of this project is to deliver several libraries which cater to GUI development within audio plugins (VST, AU, LV2, etc) within Rust. Currently there are solutions outside the Rust ecosystem, but they are subject to heavy license agreements, often cumbersome to develop with, and often force the developer into language and environment choices they may not have otherwise chosen.

There are various approaches and they all have pros and cons. The aim of this document is to summarise them and bring newcomers up to speed with the state of development to encourage them to contribute.

## Plugin Standards
There are a number of plugin standards out there right now, and different major versions of these interfaces look nothing like previous versions. Unfortunately, as these standards further fragment, the more proprietary and confusing creating a plugin can become. 

### VST (Steinberg)
VST is the most common, and VST2x is vastly different to VST3. VST3 was released ten years ago now (in 2008) and still is not supported by the majority of DAWs. The 2x versions are much simpler to implement in another language and are widely supported across DAWs, so they make a much more logical choice for implementation.

### AudioUnit (Apple)
AudioUnit is only available on Apple platforms. v2 is very similar to VST from a practical and development standpoint, but v3 departs from this and follows an Apple framework approach which again is far more difficult to implement without Apple tools.

### LV2 (Open Source)
LV2 seems promising but is largely only supported on linux except for a few open source DAWs and audio editors.

All plugin host and plugin implementations are backwards compatible with previous versions (those who have implemented the new version can also use the old version, and plugins developed with the new version can be used in older DAWs). So, while the older plugins are lacking some nice features, there seems to be very little reason for most developers to bother updating to newer standards.

This is good for projects like rust-vst, as we believe standards should be free and open and not controlled by corporate interests, where doing so holds back the audio industry as a whole.

For the sake of this guide, since we have a VST2x implementation already, we will be focusing on vst-gui for now, but the information can be applied to multiple plugin types.

## How the DAW gives you a window within your plugin.
The DAW (host) handles creation, opening, and managing the window and merely passes a window handle to the plugin for the plugin to access it. The type of the window handle differs on all platforms, but, over the FFI call, it is encoded as a standard C void pointer. [void pointer in C - GeeksforGeeks](https://www.geeksforgeeks.org/void-pointer-c/)

On Windows, this is a [HWND](https://vvvv.org/documentation/hwnd-(windows)).

On MacOS, this is an [NSView](https://developer.apple.com/documentation/appkit/nsview?changes=_9) that has a direct (attached to an) NSWindow parent.

This gets messy very quickly. It would have been much wiser to have the plugin control its own window, and there are possibly reasons for this choice, but it creates confusing problems quickly. MacOS has a very different windowing and eventing system to Windows and has different rules. Also DAWs have historically presented the window slightly differently.

## Troubleshooting when developing plugin UIs.
Most GUI-related crashes with rust-vst occur because of unsafe operations on pointers that are actually nil pointers. For example, MacOS has an ARC memory model, which Rust does not control. That means, when you destroy an object that holds a nil pointer, it becomes orphaned data.

### Debugging
If you wish to debug within a DAW, you can't write to stdout, so `println!` is out. You'll need to set up a logging system like simplelogger and write to a text file you can monitor.

Another option is to use mrswatson and run the plugin on the cli. Then you can use `println!`, but be sure to remove it later when you want to test in a real daw. We are developing a testing tool in Rust at [GitHub - rust-dsp/cli-vst-host: A work in progress command line VST host written in rust.](https://github.com/rust-dsp/cli-vst-host)

### The DAW/plugin crashes when the plugin loads.
The DAW is likely trying to access a nil pointer.  Check that you have no `println!` macros in your plugin as this can also cause a crash in some DAWs.

### The DAW/plugin crashes when the window is opened or closed.
Check all of the handles you are utilising and make sure they are not creating or attaching objects to windows that are not yours or don't exist. When closing, make sure you destroy all objects first, then allow the DAW to destroy the window. This is probably the most common reason for plugins crashing.

## The options for GUI development.
There are currently several options we are considering for libraries. The main camps are:

### Using an embedded browser library.
This approach is probably the most controversial, given that current attempts at browser-embedded frameworks like Electron are clunky at best but also ubiquitous and fast to develop. This approach seems heavy handed for plugin development if done incorrectly.

Pros:
- Rapid development (just create HTML and CSS) and no re-skilling involved.
- Creating the plugin system is not too difficult, as it's mainly interfacing with a built-in library.
- Hundreds of man-hours of high-level UI work is available for free. Things we take for granted such as:
	- file support
		- fonts
		- images (vectors, png/jpg/gif/etc)
	- fancy drawing types
		- vector shapes with canvas or svg
		- drop shadows
		- curves
		- gradients
	- animations
	- advanced type/font handling
	- positioning and layout system all taken care of (harder and more opinionated than it sounds!)
	- scripting for free
	- event callbacks
	- performance optimisations
		- culling
		- drawing management
	- DOM

Cons:
- Every environment has different available libraries (MacOS has Webkit, windows has HTMLView, etc)
- Increases the size of the plugin
- Increases the memory use of the plugin
- A good one second delay between loading the library and seeing anything on the window.

The current browser framework possibilities are:

#### Webkit
This is probably the most obvious. It is open source, and included with MacOS. However, compiling and distributing for Windows and Linux is difficult.
