# Overview
The Dice Roller mode does what it says:  Rolls dice.

![](https://github.com/Snackhole/PyFifth/blob/master/Wiki%20Images/Dice%20Roller.png)

You can type whatever roll you like into the text entry boxes, or you can use the mouse wheel to increase or decrease each field.  The type of die you roll will change between d4, d6, d8, d10, d12, d20, and d100 using the mouse wheel.  Other die types can be specified by typing, like d3 or d17 or any other positive integer.  For example, rolling three six-sided dice and adding one would be input as 3d6+1

To roll, just click the Roll button, and the results field will update with text displaying the entered roll, the results of each individual die plus the modifier, and the total result (the sum of the dice and the modifier).  If you need to quickly find out the average result of a given roll, click the Avg. Roll button, and the dice roller will actually roll the dice 100,000 times and average the result.  (It's usually within a couple hundredths of the theoretical result.)

On d20 rolls, the dice roller can notify you of natural rolls of 1 and 20 as crit fails and crits, respectively.  You can change the minimum value for a crit using the text box underneath the Avg. Roll button.

The File menu in the top left has New (Ctrl+N), Open (Ctrl+O), Save (Ctrl+S), Save As (Ctrl+Shift+S), and Exit commands.  A saved file has the .roll extension, and includes preset roll data, the Crit Min. field, and the results field.  If you change the contents of a saved field, the window title will have an asterisk (*) appended to it, and you'll be prompted to save your work if you try to close the window.

Left-clicking the results field will copy its contents to your clipboard, and right-clicking will cause it to ask if you want to clear its contents, which cannot be undone.

# Preset Rolls
The Dice Roller mode can save up to 50 preset rolls with names and a sort order.  The name of a preset roll will also appear in the results field if you roll it.

Left-click/right-click on the Name or Sort Order header to sort the fields in ascending/descending order by the corresponding column.  Shift-click on the headers to search for specific text (not case sensitive).

# Other Modes
The Dice Roller mode interface also shows up in the Character Sheet, NPC Sheet, and Encounter Manager modes, albeit slightly rearranged to make use of vertical space.  In the Character Sheet and NPC Sheet modes, it also gains additional functionality.

In both the Character Sheet and NPC Sheet modes, you can no longer directly type a preset roll's modifier.  Instead, left-clicking the modifier field will open a menu to set calculation parameters for the modifier.  (The Character Sheet mode will prompt you to set a level and ability scores first, if you haven't already.)

![](https://github.com/Snackhole/PyFifth/blob/master/Wiki%20Images/Preset%20Roll%20Stat%20Modifier.png)

Using this menu, you can add and subtract an arbitrary proportion of a character or NPC's ability modifiers and proficiency bonus to the calculated modifier, by multiplying them by the entered number.  Non-integer results of this multiplication are rounded down, unless you tick the Round Up box, and the values can't exceed any Min or Max you set.  Finally, the manual bonus field is added to the result.

For example, to calculate the modifier for a +1 longsword attack with which you are proficient, you would typically input the following:

![](https://github.com/Snackhole/PyFifth/blob/master/Wiki%20Images/Preset%20Roll%20Stat%20Modifier%20Example%20Values.png)

The modifier would thus be equal to ((1 x Strength Mod) + (1 x Proficiency Bonus) + 1).  With a Strength modifier of +3 and a proficiency bonus of +2, the result would be +6, which is what would show up in the preset roll's modifier field once you click submit.  If any of the values used in a modifier's calculation change, the modifier will also change accordingly every time you activate the command to update the mode's calculated statistics.

If you don't want to bother with calculating modifiers in this way while using the Character Sheet or NPC Sheet mode, you can just treat the Manual Modifier field as the sole entry, just like in the Dice Roller mode.

In the Character Sheet mode, you can also toggle a setting for the Lucky trait from halflings, which just adds text to a crit fail notification describing contexts in which you can reroll.

In modes that use the Dice Roller, you can also export a .roll file with the same saved data that the Dice Roller mode would save.  Crucially, however, you cannot export stat modifiers, because the modifiers don't exist outside the Character Sheet or NPC Sheet modes, and you will be warned on attempting to export from them that those variables will not be saved.

# Accuracy to Real Dice
Just so I felt confident I wasn't accidentally cheating at the game, I checked Python's pseudorandom generator with a couple of tests.  First, I verified the average results against theoretical values with a small program that runs a roll 1,000,000 times, and it was always spot on, give or take a few tiny decimals.  Second, I checked the distribution of the results with another program (also with 1,000,000 rolls) and found that it evenly distributes them as you would expect.

Python's pseudorandom numbers are generated with an implementation of the Mersenne Twister, which I will not pretend to understand in the slightest.  All I know is that it has a reputation as the gold standard of pseudorandom number generation, as of this writing.  [Wikipedia](https://en.wikipedia.org/wiki/Mersenne_Twister) notes that the following software systems use it as the default method for pseudorandom number generation:

> Microsoft Excel, GAUSS, GLib, GNU Multiple Precision Arithmetic Library, GNU Octave, GNU Scientific Library, gretl, IDL, Julia, CMU Common Lisp, Embeddable Common Lisp, Steel Bank Common Lisp, Maple, MATLAB, Free Pascal, PHP, Python, R, Ruby, SageMath, Scilab, Stata.

Seems good enough to me for D&D, at any rate.