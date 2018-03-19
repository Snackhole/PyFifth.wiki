PyFifth can save several types of files:

* Character files (.char)
* Roll files (.roll)
* Creature files (.crea)
* Encounter files (.enc)
* NPC files (.npc)

Except they're really all the same kind of file, .zip files.  The only difference between any of these files and a regular .zip file is they have a different extension, and any .zip file program can thus open them.  I use 7-Zip, personally, and it can open them without even changing the extension.  Windows 10 and other operating systems can also open them natively if you do change the extension.

Generally, there's only one file inside each .zip file, and it's a .txt file containing all the saved data in JSON format.  Each line corresponds to a specific saved variable.  (Character files can also contain a .gif file, if you set a portrait before saving them.)

This means if you ever need to see or edit the contents of one of these files without using PyFifth, you can just open them up and change the data yourself with whatever programs you wish.

The reason they're saved like this is primarily for organization, so that PyFifth can zero in on what you're trying to open in a given mode, and so that the character file can bundle an image with its textual data.