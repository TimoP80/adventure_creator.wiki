# Editor documentation

## AdventureCreatorIDE.exe

This GUI tool is used in creating the adventure games, they are saved to .xml format and then compiled to a binary .agf file for use with the interpreter.

To get started with creating an adventure, press the add node button and create a node named Start. This is the initial node that is displayed when the game starts. From here you can start creating new nodes to expand the game. In each node you have to provide several or just one choice for the user to make. Pressing Add Choice will add a new choice to the list, you can edit the description of the choice by changing the text labeled "Choice text". Each choice needs a target node and to create a new one easily, you can use the Create new node section and by pressing Create you create a new empty node that you can later fill in.

Nodes can also execute different commands, such as setting a value for variable, increasing a numeric value or decreasing a numeric value, display a message before moving to the target node and text prompt for asking user input for a variable value (such as asking the player name etc.) 

Commands are executed after the node text and choices have been displayed.

These commands are further explained in the Node Commands section.

## ACCompiler.exe

This is the program that is used to compile .xml files to .agf for use with ACEngine.exe. I am going to look into the possibility of integrating .agf files with the ACEngine.exe to create standalone adventures that have the game data embedded into the engine.

This program runs in the command prompt.

Usage: accompiler.exe <filename.xml>

## ACEngine.exe

This is the final program, the one that runs your text adventures. Later on I might be able to integrate agf files into a standalone executable that contains the engine and specific game data, but for now games are run using the command:

ACEngine.exe <adventurefile.agf>
