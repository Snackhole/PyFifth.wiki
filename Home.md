![](https://github.com/Snackhole/PyFifth/blob/master/Wiki%20Images/Header.png)

|Contents|
|:-:|
|[Overview](#overview)|
|[Installation and Compatibility](#installation-and-compatibility)|
|[Modes](#modes)|
|[Miscellaneous Info](#miscellaneous-info)|

# [Overview](#overview)
PyFifth is a single app for 5th Edition Dungeons and Dragons with multiple modes.  When you first start the program, you'll be prompted to select a mode:

![](https://github.com/Snackhole/PyFifth/blob/master/Wiki%20Images/Select%20Mode.PNG)

Each mode is described in its own page on the wiki, though some (like the Dice Roller mode) also show up in other modes, sometimes with extended functionality.  To open multiple modes at once, just run the app as many times as you need to.

The color of buttons is important.  If you see something that isn't a button, but is the same light tan color as a button, that means it can be interacted with in a non-standard way, and if you hover over it a tooltip should appear explaining what you can do.  When in doubt about how to accomplish something or what you can do with the app, consult the documentation, and when in further doubt, feel free to ask questions.

One of the goals of PyFifth is to balance flexibility and convenience.  Given the choice between encoding a specific rule as a special case and just having an interface that can handle as much as possible, PyFifth generally goes for the latter option.  As a result, it essentially is a fancy notepad that does some fairly universal game-related math for you.  This helps with making it compatible with future rules and with homebrew rules.

These tools are not intended for beginners to the game.  They do not explain the rules in any way and do not guide character or encounter creation beyond having boxes to tick and put text in.  I made the app as a hobby in the process of learning Python (and programming in general) for my own use at the game table, and this repository will reflect those priorities.  If you want more features, feel free to suggest them, but I make no promises as to their implementation.  The same goes for bug reports and compatibility; if I can't reproduce the bug or if I don't think it's a big deal, it's up to you or someone else to fix for yourself.  In other words, support for this repository and its releases extends only so far as any issues impact my own use of it and the energy I want to put into fixing it and improving it.  I share this code just so that people can use it as they will, as-is.

# [Installation and Compatibility](#installation-and-compatibility)
PyFifth was written, tested, and frozen in Python 3.6.3 on Windows 10.  As such, there are two ways to run PyFifth.

The default way is to just download a .zip file of the desired version from the [releases page](https://github.com/Snackhole/PyFifth/releases), unzip it to any directory on a Windows 10 computer, and run the .exe.  This may or may not also work on Windows 7 and earlier; I have personally seen it work on one Windows 7 machine, but I'm also aware of an issue between the method used to freeze the script and certain Windows libraries that can cause code frozen on Windows 10 to only run on Windows 10.  Your mileage may vary there.

The alternative way is to download the .pyw file of the desired version from the releases page, install Python 3.6.3, and run the script with that version of Python.  Python can run on almost any desktop operating system, and many have it preinstalled, though probably not the exact version PyFifth was written in.  Where I was aware of a compatibility issue on Apple and Linux systems, I tried to make it work to the best of my knowledge, but I have neither the means nor the desire to test on those platforms, and so can make no promises.

If you try to run PyFifth on a different version of Python or on an OS different from Windows 10, you're in uncharted territory, but chances are good it can be made to work even if you encounter issues, assuming you know enough about Python to troubleshoot and modify the script in the context of your system.  Or know someone else who knows how to, I suppose.  (Or take it as a learning opportunity!)

# [Modes](#modes)
[Character Sheet](https://github.com/Snackhole/PyFifth/wiki/Character-Sheet)

[Hoard Sheet](https://github.com/Snackhole/PyFifth/wiki/Hoard-Sheet)

[Dice Roller](https://github.com/Snackhole/PyFifth/wiki/Dice-Roller)

[Encounter Manager](https://github.com/Snackhole/PyFifth/wiki/Encounter-Manager)

[Compact Initiative Order](https://github.com/Snackhole/PyFifth/wiki/Compact-Initiative-Order)

[NPC Sheet](https://github.com/Snackhole/PyFifth/wiki/NPC-Sheet)

[Creature Data Utility](https://github.com/Snackhole/PyFifth/wiki/Creature-Data-Utility)

[Coin Calculator](https://github.com/Snackhole/PyFifth/wiki/Coin-Calculator)

# [Miscellaneous Info](#miscellaneous-info)
[File Types](https://github.com/Snackhole/PyFifth/wiki/File-Types)

[Tips](https://github.com/Snackhole/PyFifth/wiki/Tips)