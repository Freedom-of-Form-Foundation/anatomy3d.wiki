# Setting up Godot 3
For our initial demo program, we have decided to use the game engine [Godot 3](https://godotengine.org/) as a frontend to render our output. It is free and open source, and you can install it on all major platforms. Although we intend to keep the frontend separate from the AnatomyEngine backend, it is currently combined in one project for ease of development. The AnatomyEngine (without the GUI) should eventually compile separately as well, but for now let's focus on getting everything working together.

## Installing Godot 3
First, you need to download Godot 3 from the website, at [https://godotengine.org/download](https://godotengine.org/download) for your respective platform. You will see that there are two versions, the "Standard version" and the "Mono version". Since we develop in C#, **you will need to download the version with `C#`-support**. This is the "Mono version". Mono an open-source, cross-platform framework for C#. Click the "64-bit" or "32-bit" button to download the Godot 3 game engine. Most users will need the "64-bit" version.

### Installing MSBuild on Windows
In order to compile properly, you will need to have the latest version of `MSBuild` installed as well, which you can install from the Mono Project. Follow the instructions on [https://www.mono-project.com/download/stable/](https://www.mono-project.com/download/stable/) for your platform.

Alternatively, on MX Linux (and probably most other Linuxes), install Mono-complete and mono-xbuild using your package manager or terminal. (Further steps may be required, unknown at present)

(Note: you might need to reboot your PC after installing the latest Mono version.)

Now Godot 3 should be ready to run. Click the executable file you have downloaded for Godot and see the game engine!

### Download the repository
Download the repository. One way to do this is by making an empty folder and running `git clone https://github.com/Freedom-of-Form-Foundation/anatomy3d.git` inside the folder to download the repository. Alternatively, use the download button and unzip the file.

### Opening the project in Godot 3
Under the `gui` folder, right-click the `project.godot` file and select "Open with...". Browse to where you installed the Godot executable and select it. Now the project will open in Godot 3. Take a moment while Godot loads the project.

Alternatively, open Godot 3 and when prompted to load a project, click `Import` on the right-hand side of the window. Browse to the project folder, and under the `gui` folder, select the `project.godot` file to load it.

### Running the code
Click the 'play' button in the top-right corner of the window to build and run the program.

# Developing using MonoDevelop
Since a lot of the code-base is written in C#, you may want to use an IDE such as MonoDevelop to write code. To do this efficiently, you can follow the next steps to ensure it works nicely with Godot.

### Install MonoDevelop
Follow the instructions on https://www.monodevelop.com/download/ to install MonoDevelop.

### Set up Godot integration
To integrate with Godot, install the Godot extension for MonoDevelop. First, [download the appropriate .mpack file](https://github.com/godotengine/godot-monodevelop-addin/releases/tag/v1.1). Next, within MonoDevelop, in the top menu, go to Tools->Extensions to open the Extension Manager. A new window should pop up. Within this window, click "Install from file..." and select the .mpack file you just downloaded. You will be asked to confirm the install, click "Install".

Now the Godot plugin should be installed. You may need to restart MonoDevelop for the changes to take effect.

### Load MonoDevelop with the right project file
To load the entire project, you must load the .sln file. This is located in the folder "anatomy3d/gui/AnatomyProject.sln". Either double-click this file to open it with MonoDevelop, or load this file from within MonoDevelop itself.