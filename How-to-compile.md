# Setting up Godot 3
For our initial demo program, we have decided to use the game engine [Godot 3](https://godotengine.org/) as a frontend to render our output. It is free and open source, and you can install it on all major platforms. Although we intend to keep the frontend separate from the AnatomyEngine backend, it is currently combined in one project for ease of development. The AnatomyEngine (without the GUI) should eventually compile separately as well, but for now let's focus on getting everything working together.

## Installing Godot 3
First, you need to download Godot 3 from the website, at [https://godotengine.org/download](https://godotengine.org/download) for your respective platform. You will see that there are two versions, the "Standard version" and the "Mono version". Since we develop in C#, **you will need to download the version with `C#`-support**. This is the "Mono version". Mono an open-source, cross-platform framework for C#. Click the "64-bit" or "32-bit" button to download the Godot 3 game engine. Most users will need the "64-bit" version.

### Installing MSBuild
In order to compile properly, you will need to have the latest version of `MSBuild` installed as well, which you can install from the Mono Project. Follow the instructions on [https://www.mono-project.com/download/stable/](https://www.mono-project.com/download/stable/) for your platform.

(Note: you might need to reboot your PC after installing the latest Mono version.)

Now Godot 3 should be ready to run. Click the executable file you have downloaded for Godot and see the game engine!

