UVtools has grown and now it has very functions which can intimidate new commers. Most of the time you only need validate your file to print with success, make sure there are no errors that lead to uncured resin on vat. Advanced tools have a unique use and are not required by most of us, still I encourage users to explore them, read what they do and see where you can take advantage of them. So, with that in mind this guide will present the steps we think that are the must do for every user.
1. Open file on UVtools and find/detect issues, that’s done by click on the “yellow whell”, 3th icon. If It now auto-detect, click on “Detect” button.
1. If there are issues on the list click on “Repair”, default settings are ok but if you know what you are doing you can play with them. (This step also fixes some problems caused by slicers and smooth the model if you have unconnected or random adjacent pixels)
1. After repair the issues will be re-detected and show any possible leftovers, now you must take action against them:
    * If island is a false-positive, not a real island and you know it’s safe to print it, just click on “Ignore” button and it will be discarded 
    * If an island with a single or few pixels and you know it’s not needed, remove it
    * If an island is a real potential problem you can use the pixel editor mode and add one or more supports to it, but keep in mind if you have a very large island maybe the best would be going back to slicer and fix from there
    * Repeat these steps until you’ve cleared the list
1. Go to: Tools – Calculator, change to Light-Off delay tab, and click on “Set these parameters on file”, this step will only be required on printers that support light-off delay. (If you latter change lift height and speed you need to re-run this). This will ensure resin is stabilized before start curing a new layer, resulting in better quality print.
1. **(If you have a solid raft):** Go to: Tools – Raft relief, and hit apply. This will relief a solid raft with vent holes to reduce FEP suction, save resin and easier to remove the prints.
1. **(If you print directly on plate):** Use “Morph - Erode” or “Pixel dimming” to offset the elephant foot, this requires a test per printer/resin/exposure time combo to find the optimal vale to use. 
1. By now you have everything to get a successful print, send file to printer and start printing

Notes: As you going you will notice that are things that you can improve on your workflow, like elephant foot and XY calibration, those can be inserted/fixed after the repairs are made.
