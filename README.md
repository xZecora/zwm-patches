# zwm patches
A collection of patches I'm gradually making for my window manager for functionality I appreciate but don't want in the main branch \
Some patches require manual editing to actually be implemented if you are applying several at once. \
Currently, none of these will apply correctly and need to be remade from scratch after a drastic overhaul of some source code. The logic should be the same and can be implemented with technical know-how, but the patches themselves cannot be applied normally for the time being.

# prjmgr

Make sure you move prjmgr up a directory. It only comes in this repo because I can't justify its own repo. Also note it is mainly for development as it only makes individually patched versions, though it may at somepoint to otherwise. It is helpful if you wish to support this or the main repo however.

# Applying Patches
Simply copy them into the source code directory on your machine and run
```bash
patch -i <patch-file-name>
```

# Updating Patches
Patches are currently being updated to work with the latest release of zwm.
- [x] Autostart
- [x] Leadkey
- [x] Bar Offset
- [x] Horizontal Bar Offset
- [x] Borders
- [x] Gaps
- [x] Swap on Move
- [ ] Vitrial's Config

# Patches
## Autostart
Reads a bash script at a location specified and executes it on start
## Leadkey
Gives ratpoison like hotkeys, i.e. press a leader before the others are active, now holds on until a valid command is given, would recommend a filler hotkey that does nothing
## Bar Offset
Creates a gap at the top/bottom of the screen (specified in your `config.h`) to leave space for any bars your would like to add.
## Horizontal Bar Offset
Creates a gap at the left/right of the screen (specified in your `config.h`) to leave space for any bars your would like to add.
## Borders
Adds borders, change colors and size in `config.h`.
## Gaps
Adds... um... gaps. You know what this is. Tweak in `config.h`.
## Vitrial's Config
This is my setup, It basically includes all the patches with custom settings in one easy to apply patch, no manual patching by hand.
## Swap on Move
Switches the focused workspace when you move windows, purely personal preference if you like this or not, so I made it optional.

# Planned Patches
## Sloppy Mouse (WIP)
Lets you use the mouse to focus the window - for the mouse enthusiasts

# Bugs
- ~~Swap on Move patch follows window but window doesn't display and disappears into the void.~~
- Borders has a problem where a gradually increasing gap appears in the bottom right as you create more and more windows. Happens faster with odd border widths. Appears after 4th window when width is 3.
    - Look into fibonacci patch for dwm, could have solution.
    - Will say that this patch is working becaus its not often you actually get down to this size

# Making patches
If anyone wants to make some patches and send them my way but isn't sure how, simply making you changes in corresponding files on a clean copy of zwm, typically `zwm.c` and `config.def.h` and run
```bash
git diff > <patch-file-name>
```
Then just make a fork of this repo, toss that file in it, and send me a pull request.
