This are the known printers to work with per layer settings and advanced tools like Dynamic layer heights, or other tools that change each layer parameters individually.
More printers are compatible, but this is the list we know so far.
**Please note you need to have your printer firmware up to date!**

* All printers that really follow a gcode file (UVtools GCode tab, if text is present then is compatible)
* All printers with generic chitu firmware >= version 4.3.9
* Phrozen Sonic Mini 4K [ctb]
* Phrozen Sonic 4K [ctb]
* Phrozen Mighty 4K [ctb]
* Elegoo Saturn [ctb]
* Elegoo Mars 2 Pro [ctb]
* Creality LD 006 [ctb]
* Nova3D Elfin [cws - gcode]
* Nova3D Elfin2 Mono SE [cws - gcode]
* Nova3D Bene4 [cws - gcode]
* Nova3D Bene4 Mono [cws - gcode]
* Uniz IBEE [zcodex - gcode]

# How to test if your printer is compatible:

1. Slice or re-use any file
1. Open file on UVtools
1. Go to: Tools - Edit Print Parameters
1. Tick the "Change settings per a layer range"
1. Untick the "Synchronize"
1. Select - All Layers
1. On "From", start at layer 1
1. On "Exposure time" set to 2 seconds
1. Hit apply 
1. Save file and transfer to printer
1. Remove the vat from printer
1. Start the print job

## What to expect

- If your printer is **unable**, then it will print the layers as configured on slicer, with the global bottom exposure for bottoms and normal exposure for other layers. The 2s exposure from second layer and forward won't be respected.
- If your printer is **able**, the first layer should exposure for the time set on slicer for bottom layers, but all the rest layers should exposure with 2 seconds.

If you find your printer compatible and not on the list, please report so we can add.