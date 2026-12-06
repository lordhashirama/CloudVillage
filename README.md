<h1 align="center">Cloud Village</h1>

<h2 align="left" ><ins>DISCLAIMER: This tool was created and refined with the use of AI. Everything generated from this tool, however, is the product of you, the user.</ins></h2>

Make animation mods for Marvel Rivals, all without opening Unreal! Swap any hero's animation for another's, or open it in the Animation Editor and change the motion on the hero's own model, then build it and get a finished mod. Every swap keeps the game's own timing, so hits, sounds and effects still land where they should.
The app reads the game directly, so there is nothing to export and no other modding tool to install aside from one necessary one (XZant's UAssetTool), which the app can download for you. It also keeps your installed mods in order: folders, On/Off switches, and adding mods from a download.

Windows 10 and 11. The source code comes with every download.

<h2 align="center">Download and Start</h2>

1. Download the `Cloud_Village` zip from the [latest release](../../releases/latest) and unzip it anywhere.
2. Install Python 3.14 or newer from [python.org](https://www.python.org/downloads/) if you don't have it.
3. Double-click `Cloud Village.exe`.
4. A setup guide opens and walks you through the rest!

<h2 align="center">What It Does</h2>

**Home.** your installed mods as cards: switch them on and off, sort them into folders, add new ones (.pak, .utoc and .ucas, or a .zip), check them against the game; Launch Marvel Rivals, or Launch Without Mods

**Mod Builder.** a mod in four steps: select the animation, select the motion to play in it (or a recipe from the Animation Editor), choose options, build and install. Emotes, abilities, movement, reactions and lobby animations, for every hero

**Animation Editor.** plays any of the hero's animations on the hero's own model and changes the motion: keys that turn, move and scale bones, your own clips (FBX through Blender, or clip files), held poses, leaps, whole combos, hiding the hero's weapons; saves recipes and exports FBX files

**Tools.** Read the Hero List, Self-Check, Check a Mod File, Compare Game Builds, Patch a Mod File

**Mod Updates.** after a game update: checks your animation mods against the new build and patches the ones that need it

**Folders made as you use the app:** runtime, cache, results, work, logs, tools, clips, recipes, poses, exports, settings.json. Everything the app keeps is inside this folder, so you can move it anywhere.

<h2 align="center">What It Never Does</h2>

It never changes a file of the game, and never touches the game's ~mods folder while Marvel Rivals or its launcher is running. It never writes over a file of yours or a mod, never takes a file of yours away without telling you first (removing sends a mod's files to the Recycle Bin, after a box that names them), never searches your computer until you press Auto Detect or Find Blender, never downloads anything until you press the button for it or say yes, and never starts the game unless you press Launch.

<h2 align="center">Thanks</h2>

The Village Hidden in the Clouds stands on the work of a lot of people. Thank you to every one of them.

- **XzantGaming (X-Zant)**, for UAssetTool, which opens the game's archives and packs every mod.
- **SpaceDepot**, for the property maps (rivals-depot) that let the game's files be read.
- **The ACL developers**, for the ACL animation codec (MIT), which packs edited motion the way the game does.
- **The Qt Company and the Qt for Python team**, for PySide6 (LGPL-3.0), the window Cloud Village is built on.
- **The Blender Foundation**, for Blender, which reads and writes FBX motion.
- **The Python developers**: Cloud Village is written in Python.

<h2 align="center">Cloud Village is a fan-made tool. It is not made, endorsed or supported by
NetEase or Marvel.</h2>
