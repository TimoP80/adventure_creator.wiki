The scripting language in Adventure Creator is similar to C but with some custom keywords. The language is called simply AdventureScript. The syntax is still rather limited but I will try to expand it in future releases with support for more complex expressions in command parameters and loop keywords such as while, for and repeat.

This is what a typical script might look like:

`void Main () {`

`DisplayMessage("Hello world");`

`}`

The full syntax for a typical script is as follows: ( [] denotes optional section)

`[ GlobalVariables: `

`var`
   `foo1 = 10;`  
   `foo2 = 15;`  
   `foo3 = "Test";`  
`]`

`Functions:`

`void Main () {`

`[_Commands, ..._]`

`[SetVar $Variable = <FunctionCall()|number|identifier|string>]`

`[RandomChance ( <probability> ) set target_node <nodename>]`

`}`


Only the Main function is required to be present in the script. Other functions can be called from the Main function. Currently only Main() is executed when a script is called from the XML structure. Scripts can be executed in node commands and choice commands. If you want an action to happen in a specific choice, you should put the script call to the choice commands. And if you want actions to occur when the node is displayed, the script call should be put to the node commands section.

Scripts can be flagged as boot scripts, multiple scripts can be executed when the game starts. They are executed in the order they appear in the script list. This is great for fancy intro screens and such.

Valid colors for TextBackground/TextColor:

`Black`

`Blue`

`Green`

`Cyan`

`Red`

`Magenta`

`Brown`

`LightGray`

`DarkGray`

`LightBlue`

`LightGreen`

`LightCyan`

`LightRed`

`LightMagenta`

`Yellow`

`White`

## List of functions available:

**GotoXY**(x, y)

Move the cursor to the desired point in the console window.
Instead of specifying a number, you can type WhereX or WhereY instead, these constants return the
current x and y position of the cursor.

**ClrScr**()

Clears the screen

**ClrEol**()

Clears to the end of line. Useful for setting a background color for one line.

**TextColor**(color)

Change the text color to one of the 15 available colors.

**TextBackground**(color)

Change the background color of the text to one of the 15 available colors.

**RandomFromList** (param1, param2, ...)

Select a value from the list. You can specify as many items as you like, there is no hard limit.
You can use either integer values or string values.

For example: 
`SetVar $Example = RandomFromList("Foo","Bar,"AnotherItem","YetAnotherItem");`

**DisplayMessage**(message1, message2, ...)

Displays a message with a carriage return after the line, corresponds to WriteLn in Pascal. You
can add variables to the message by concatenating them as separate parameters. 
For example:
`DisplayMessage("The value of this variable is ",Variable);`

**DisplayMessageNoLN**(message1, message2, ...)

Same as DisplayMessage but does not add a carriage return. Corresponds to Write in Pascal.

**WaitForKeyPress**()

Prompts the user to press any key.

**Delay**(amount)

This causes the program to sleep for a specified amount of milliseconds.

**Random**(range)

Returns a random number from the range specified. Must be used with SetVar commands.

**InitRandomChance**()

Initializes the random chance list. To be used in conjunction with the special RandomChance commands.

**ExecuteRandomChance**()

Runs the random chance selection routine. The resulting node is stored in a variable so you must use it like this:

`SetVar $TargetNode = ExecuteRandomChance();`

**ReadInput**()

Reads a string value from the user. Should be used with a SetVar command. The value is stored in the variable used.
Example:
`SetVar $Name = ReadInput();`

**Return**(value)

NOT USED YET!
This built in function is used in functions other than Main() in case you wish to return a value from a function. This is not implemented yet.

**SetCurrentNode**(nodename)

Changes the current node to the desired node. The node must exist so be careful when setting this value. Non-existent node names may cause errors.

**ReplaceVars**(varname)

Replaces variable values in the supplied variable. These variable names are prepended by the $-sign.

**PlaySound**(soundfilename)

Plays a specified music file, streamed from disk. These files are specified in the additional files section of the
adventure game file. They are unpacked to the default windows temp directory so you only need to supply the filename of the music file.

**PlayModule**(modulefilename)

Plays a music module, in .xm, .s3m, .mod or other format supported by the BASS library.

**PlayMusic**(musicfilename)

Plays an .mp3 or .flac file.

## Random List Functions

These random lists are useful for specifying random names, sentences etc. They are global so all scripts can see them. You could add a few boot scripts that initialize specific lists of stuff.

**InitRandomList**(name_id)

Initializes a list of random strings with the id <name_id>. This can be seen by other scripts because they are stored in a global variable. The id used to identify the list by name.

**AddToRandomList**(name_id, text)

Adds a string to the specified random string list.

**GetFromRandomList**(name_id)

Retrieves a random string from the list <name_id>.