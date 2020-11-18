
# Manual - Contributing to the YALLAH project

This document is a chapter of the [YALLAH Manual](Home) series.
In this chapter we describe how to develop new features and functionalities that cleanly integrates with existing ones.

The software architecture of YALLAH, together with a set of guidelines, allows developers to implement new features which work on the same virtual character.

* The software architecture aims at supporting different real-time game engines.
* (Under investigation) An automated mechanism to prevent or manage conflicts between functionalities.

## Setting up the development environment

First, clone the YALLAH project and its Wiki into one directory:

```sh
mkdir YALLAH-dev
cd YALLAH-dev
git clone https://github.com/yallah-team/YALLAH.git
git clone https://github.com/yallah-team/YALLAH.wiki.git
```

Then, install all needed editors (many). We suggest the following tools:

* Visual Studio Code to maintain this documentation: <https://code.visualstudio.com/>
  * For MD formatting hints, you can use the markdownlint by David Anson: <https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint>
* Blender 3D editor: <https://www.blender.org/>
  * Currently supported v2.79
  * Download a zipped version (no installer) and unpack the blender files into the BlenderExe/directory. See the BlenderExe/README.txt with instructions.
* PyCharm for python (Blender plugin) editing. <https://www.jetbrains.com/pycharm/>
  * Open a new project and set the root to the BlenderScripts/ dir
  * Setup a new project interpreter using the python interpreter embedde in Blender (See the BlenderProjectTemplate project <https://github.com/fnunnari/BlenderProjectTemplate>, README section "Configure the python interpreter").
  * In the project tree: BlenderScripts/addons -> right click -> Mark Directory as ... -> Sources Root
* Unity 3D editor LTS: <https://unity3d.com/unity/qa/lts-releases>
  * Currently suported 2018.4 LTS
* The Blender add-on "ManuelBastioniLab"
  * Version 1.6.1a. You can find a stored version here: <https://cloud.dfki.de/owncloud/index.php/s/WxjR8X4MH7qGtxn>

When developing a new feature, you have two options:

1. Develop the new feature directly in the Unity project `UnityProjects/YallahTestbed`;
2. Deploy a new character into a new Unity project and there develop the new feature.
   * In this case, after testing the new feature, you might want to port the changes back to the git TestBed project. To check the difference between the two script trees, you can invoke: `diff -r -x "*.meta"  Scripts/ ../../path/back/to/UnityProjects/YallahTestbed/Assets/YALLAH/Scripts/ |less`

## Documentation

The documentation is mantained in the [YALLAH wiki pages](https://github.com/fnunnari/YALLAH/wiki). The wiki pages can be downloaded locally as git repository at the address: https://github.com/fnunnari/YALLAH.wiki.git.

_(We advise to edit the documenation locally, since images can be inserted as local files, rather than URLs.)_

## File organization

File hierarchy for the Blender add-on:

```txt
yallah/                         - the addon main directory
  __init__.py
  data/                         - dir for binary data (JSON datafiles, pictures, ...)
  features/                     - dir for the features 
    Test/                       - An example Test feature
      Setup.py                  - The mandatory Setup.py file that each feature dir must contain 
      ... other files
    Camera/
    EyeGaze/
    ...
  mblab_tools.py
  shape_key_utils.py
  vertex_utils.py
```

File hierarchy for the Unity assets:

TODO

## Guidelines to implement a new feature

Each feature will have its own directory in the YALLAH_FEATURES_DIR.
Each feature will keep its data binary files under its own directory.

The Setup.py file of a feature is supposed to be invoked in these conditions:

* Editor is in `Object` mode
* The MBLab character's MESH has been already finalized
* Active object is the character's MESH
* The only selected objects is the character's MESH

Advantages of this organization:

* Each Feature can be applied on its own by executing the Setup.py file in the editor. Easier to debug.
* It is possible to update the code of a Feature and re-apply without re-loading Blender.

## Relationship with MBLab

This is a list of things to change when you update to a new version of MBLab

* EyeGaze setup.
  * Blender: The script to Setup the eye bones contains the indices of two vertex for each of the eye balls.
  The vertices correspond to the center of the eyeball and to the center of the cornea.
  These vertices are programmatically selected before calling the "select linked" operator.
  If you switch MBLab version, check that the vertices still have the same index.
  * Unity: the script EyeHeadGazeLogic.cs contains the name of the blendshapes used to control the movement of the eyes.
  
* Test-to-speech phonemes.
  The MaryTTS script uses a table mapping marytts phoneme information into visemes (which are implemented as blendshapes).
  In the Haxe code `MaryTTSBlendsequencer.hx` this map is implemented as a Map: `static var PHONEMES_MAP: Map<String,String> = [...] ;`.
  If, between versions of MBLab, the list of the phonemes changes, this map has to be updated accordingly.
  
## Design patterns

A description of the design patterns used in this software package can be found in the following scientific publication: <https://www.researchgate.net/publication/333653249_Yet_another_low-level_agent_handler>

TODO: Adapter, Facade, ...

## An example

TODO

## Develop Multi-Platform Features Using Haxe and Meta-Programming

Some of the code in YALLAH is developed using the [Haxe](https://haxe.org/) meta-programming language.
The haxe code is then translated into C# code and copied into the Unity project.
The Haxe code is Unity-independent; it uses basic data types that are then adapted to the Unity using a specific wrapping class.
The advantage: if you switch (in future) to another game engine, you just translate the Haxe code to another language (e.g., C++ for Unreal Engine) and re-write only the adapter class.

* Install Haxe in you machine (i.e., have the `haxe` executable in your path)
* Write your haxe code (e.g., `MaryTTSBlendSequencer.hx`)
* `cd SharedHaxeClasses`
* run `make` to compile
* run `make install` to copy the code into `UnityProjects/YallahTestbed/Assets/YALLAH/Scripts/haxe_lib/`
* Write your wrapper (e.g., `Scripts/tts/MaryTTSController.cs`)

## Deploy

The script `Tools/buildSDK.command` automatically packs a new SDK release with the following files. (Mac-only, for the moment.)

Requirement. The wiki files must reside in a directory `YALLAH.wiki` at the same level of the main code repository:

```txt
MyCode/
    YALLAH/
        Tools/
        ...
    YALLAH.wiki/
        Home.md
        ...
```

The `buildSDK.command` creates and zips a directory with the following structure:

```txt
YALLAH_SDK-yymmdd/
  yallah.zip                          - The Blender addon
  YALLAH_Unity-yymmdd.unitypackage    - The Unity assets
  wiki.zip                            - A zip of the Wiki as pulled from the wiki repository
```

The script currently works only on MacOSX. At the top of the script, the variable `UNITY_EXE` must refer to a valid Unity installation. It is needed to automatically pack the unitypackage.

## Features

It follows a list of the _features_, aka _Motion Controllers_ developed for YALLAH. For each _feature_ there is here a brief technical description and optionally a link to a wiki page with a detailed description.

For each feature, its manual describes what the editing procedurally made in Blender and a description of the software ran in Unity.

* EyeBlink. There is no need of edits in Blender. The Motino Controller simply uses two BlendShapes to close the eye lids. The source code of the core logic is in Haxe. See `SharedHaxeClasses/EyeBlinker.hx`.
* Text-to-Speech. See the [Text-to-speech Contributor Page](Contributor%20-%20Text-to-speech).
* Locomotion -- TODO
* Eye Gaze -- TODO
* Material Fix for Real-time render -- TODO
* Camera motion -- TODO

## Content / Assets

We developed a set of pipelines to retrieve assets for our characters, described step-by-step in their own instructions page.

* [Acquiring Animations FromMixamo](Contributor%20-%20AcquiringAnimationsFromMixamo)
* [Acquiring Clothes From Fuse](Contributor%20-%20AcquiringClothesFromFuse)
* [Acquiring Clothes From MakeHuman](Contributor%20-%20AcquiringClothesFromMakeHuman)
