<h1 align="center">Printing with MatterHackers NylonX</h1>
<p align="center">
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/NylonX.png?raw=true" height=300>
</p>
In order to make 3d printing with MatterHacker's carbon fiber NylonX easier, we're going to walk you through the steps needed to get your profiles correct, and printer tuned to print it the best. 
<br><br>
## Slicer: Cura
If you don't already have Cura slicer installed you can download it [here](https://ultimaker.com/software/ultimaker-cura) from their website. It is free and overall a very good slicer. 

## Cura Material Settings
<ol> 
<li>Navigate to the "Settings" section in the settings of Cura. Then "Extruder 1" -> "materials" -> "Manage Materials".

<p>
<img src="https://raw.githubusercontent.com/KyleGaither/Autonomous_3D_Jeep/master/images/cura-settings-steps.png" width="50%" height="50%">
</p>

There is a difference in filament density for NylonX compared to PLA. NylonX's density is 1.00, whereas PLA's is 1.24. <li>Click "Create" and change the "information" and "Print settings" tabs to the same as the images below.
<p>
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/cura-information.png" width="50%" height="50%">
<img arc="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/cura-print-settings.png"width="50%" height="50%">
</p>
</ol>
 
## Cura Print Settings
 As for print settings we recommend:
### Quality
* Layer height: 0.2
* Initial Layer Height: 0.24
### Shell
* Wall Line Count: 4
* Top Layers: 4
* Bottom Layers: 4
### Infill
* Infill Density: 20% (or up to 30% on normal parts)
* Infill Pattern: Cubic (personal preference)
### Material
* Printing Temperature: 255 C (or up to 260 C max)
* Build Plate Temperature: 70 C (or down to 65 C min)
### Speed
* Print Speed: 20mm/s - 40mm/s (depends how small or large the print is)
* Inital Layer Speed: 30 mm/s
### Travel 
* Enable Retraction: checked
* Z Hop When Retracted: checked
### Cooling
* Enable Print Cooling: checked
* Fan Speed: 100% (NOTE: It is IMPORTANT this is NOT for cooling the part, but cooling the hotend. The filament is not meant to be cooled by a fan like typical PLA.
### Support
* Generate support: NONE (the build files have build in support for prints)
### Build PLate Adhesion
* Build Plate Adhesion Type: Brim (helps keep the print from curling up)


