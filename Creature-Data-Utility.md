# Overview
The Creature Data Utility mode is a small editor for opening and saving Creature files (.crea).  Most of the time, you won't use this unless you need to keep and edit various .crea files as templates for putting together encounters.  It essentially serves as an equivalent to a creature's stat block.

![](https://github.com/Snackhole/PyFifth/blob/master/Wiki%20Images/Creature%20Data%20Utility.png)

Using it is pretty simple.  Type and save.

The File menu in the top left has New (Ctrl+N), Open (Ctrl+O), Save (Ctrl+S), Save As (Ctrl+Shift+S), and Exit commands. A saved file has the .crea extension, and includes every visible field. If you change the contents of a saved field, the window title will have an asterisk (*) appended to it, and you'll be prompted to save your work if you try to close the window.

# Other Modes
This interface shows up in other modes, sometimes with extended functionality.

In the Character Sheet mode, you can set creature data in the Features and Creature Stats list.  This is mostly useful for things like familiars and animal shapes.  There are additional buttons along the bottom:  Submit, Import, Export, and Cancel.  Importing and Exporting uses .crea files, as you would expect.

In the Encounter Manager mode, you can set creature stats per entry in the Initiative Order.  This has the same buttons along the bottom as in the Character Sheet mode, with the same functionality.  Additionally, the Name, Temp HP, Current HP, Max HP, and AC fields share their values with the same fields in the Initiative Order entry.

In the NPC Sheet mode, the Creature Data Utility interface is part of the main window, on the left.  It has the following additional functionality:

* Current HP:  Right-click to damage.  Shift+right-click to heal.  This takes Temp HP and Max HP into account.
* Ability Score Modifiers and Proficiency Bonus:  Scroll the mouse wheel or type to change a modifier.  These get used in calculating the stat modifiers for the preset rolls in the [Dice Roller](https://github.com/Snackhole/PyFifth/wiki/Dice-Roller).