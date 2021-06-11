# Why use PrusaSlicer?
1. Good slice quality (Less problems and accurate)
1. Good auto support system
1. Good manual support placement with painter tool
1. Advanced options and freedom
1. Easy to use
1. Free
1. Opensource
1. Good community support
1. Regular updates
1. Stable

# Setup
1. Download: https://www.prusa3d.com/prusaslicer
1. Install and start
1. On configuration wizard select:
   1. **Prusa MSLA:** Original Prusa SL1 
   1. **SLA Materials:** Select all or only the ones you want to have (You can come back to select/deselect others)
   1. **View mode**: Expert mode
   1. Click Finish and close PrusaSlicer
1. Open UVtools
    1. Go to: Menu -> Help -> Install profiles into PrusaSlicer
    1. Select all print profiles
    1. Select the printers you wish to use
    1. Click install selected profiles
1. Reopen PrusaSlicer and confirm if selected profiles are there
1. Go to **Printer Settings:**
    1. Select your printer
    1. Confirm the settings
    1. Go to Notes and configure as you wish after the **START_CUSTOM_VALUES** placeholder
    1. Save printer under diferent name to keep the UVtools original printer unmodified
1. Go to **Print Settings:**
    1. Select the layer height you need from the **Universal** profiles
    1. Check configurations and change if required
1. Go to **Material Settings:**
    1. Pick a material to use, if not present just grab a similar
    1. Confirm the settings and if required change the perameters based on your printer and resin
    1. Save the new material
1. Import object into plate and prepare your print
1. Export the file to print as .sl1
1. Open the .sl1 generated file in UVtools
1. Convert the .sl1 file to your printer correct format: https://github.com/sn4k3/UVtools/wiki/Sliced-File-Conversion 
   (Note: Currently the .sl1 files are auto converted to the correct output once open on UVtools so this step is not required)