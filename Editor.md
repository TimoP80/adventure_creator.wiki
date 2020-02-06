# Editor documentation

## AdventureCreatorIDE.exe

This GUI tool is used in creating the adventure games, they are saved to .xml format and then compiled to a binary .agf file for use with the interpreter.

To get started with creating an adventure, press the add node button and create a node named Start. This is the initial node that is displayed when the game starts. From here you can start creating new nodes to expand the game. In each node you have to provide several or just one choice for the user to make. Pressing Add Choice will add a new choice to the list, you can edit the description of the choice by changing the text labeled "Choice text". Each choice needs a target node and to create a new one easily, you can use the Create new node section and by pressing Create you create a new empty node that you can later fill in. The node link is automatically assigned to the newly created node.

Nodes can also execute different commands, such as setting a value for variable, increasing a numeric value or decreasing a numeric value, display a message before moving to the target node and text prompt for asking user input for a variable value (such as asking the player name etc.) 

Commands are executed after the node text and choices have been displayed.

These commands are further explained in the [Node Commands](https://github.com/TimoP80/adventure_creator/wiki/Node-commands) section.

There is also a scripting language to provide more complex operations during gameplay. The scripting language is described in the [Scripting Language](https://github.com/TimoP80/adventure_creator/wiki/Scripting-language) section of this wiki.

## ACCompiler.exe

This is the program that is used to compile .xml files to .agf for use with ACEngine.exe. Later on the behaviour of the compiler might change so that it compiles the .agf file and copies ACEngine.exe to the name of the adventure game file, so that no parameters are required for executing the game. (For example, MyAdventure.agf and MyAdventure.exe)

This program runs in the command prompt.

Usage: accompiler.exe <filename.xml>

## ACEngine.exe

This is the final program, the one that runs your text adventures. Games are run using the command:

ACEngine.exe <adventurefile.agf>

As stated in the ACCompiler section, the behaviour will most likely change so that ACCompiler creates a copy of the engine with a corresponding .exe name from the game data file so that no parameters are required to run the game.
