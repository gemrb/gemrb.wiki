# Adding new strings (text) to the game
Strings are in dialog.tlk, indexed by their reference number (strref, string ref).

It's easiest to do it with NearInfinity or `weidu --strapp "some string"` from within the game dir (it will return the new strref). If you want to do it via NearInfinity:
- open the demo as a bg2 game
- Main menu: Search -> StringRef... -> Edit
- Add
- Input desired text and **don't forget to set at least the flag bit "Has text"**
- Save and note the strref 

# New animation limitations
Until [#1099](https://github.com/gemrb/gemrb/wiki/Asset-creation-notes) is implemented, all frames in any animation share the same 256 colour palette and support a single transparency. If you try to import a rich non-indexed image in NearInfinity to convert it to a BAM, make sure to check the preview, since it will make any palette problems completely obvious.

# Misc

See also https://github.com/gemrb/gemrb/wiki/Production-workflow-for-sprite-creation