<h1 align="center">Printing with MatterHackers NylonX</h1>
<p align="center">
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/NylonX.png?raw=true" height=300>
</p>
In order to make 3d printing with MatterHacker's carbon fiber NylonX easier, we're going to walk you through the steps needed to get your profiles correct, and printer tuned to print it the best. 
<br><br>
<h2> Slicer: Cura </h2>
If you don't already have Cura slicer installed you can download it [here](https://ultimaker.com/software/ultimaker-cura) from their website. It is free and overall a very good slicer. 

<h2> Cura Material Settings </h2>
<ol> 
<li>Navigate to the "Settings" section in the settings of Cura. Then "Extruder 1" -> "materials" -> "Manage Materials".

<p>
<img src="https://raw.githubusercontent.com/KyleGaither/Autonomous_3D_Jeep/master/images/cura-settings-steps.png" width="100%" height="100%">
</p>

There is a difference in filament density for NylonX compared to PLA. NylonX's density is 1.00, whereas PLA's is 1.24. <li>Click "Create" and change the "information" and "Print settings" tabs to the same as the images below.
<p>
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/cura-settings-combined.png" width="100%" height="100%">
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
### Build Plate Adhesion
* Build Plate Adhesion Type: Brim (helps keep the print from curling up)
<br>
<h2> Printing errors and how to solve them </h2>
<li>The following error occured on our modified Creality CR-10. We believe this error had to do with a bad g-code slice. As you can see one side printed fine, but the other didn't. There were no layer shift in the print to make that a cause of failure. Sometimes these print fails happens and can't be avoided. This happened to be an overnight print. If you can catch a mid-print failing, stop it to reduce the waste of filament. 
</li>
<p>
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/3dprinting-fail-1.jpg" width="50%" height="50%">
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/3dprinting-fail-2.jpg" width="50%" height="50%">
</p>
<br>
<li>The following error is due to a too high nozzle print temperature. We've experienced the best temp to be 255C. However, we have tried 260C and a few degrees hotter. This print was at 260C and maybe running a bit too fast. In order to avoid this issue print with at least 4 top and bottom layers. Also print at 255C and depending on the sixe of print 25mm/s to 40mm/s print speed. 
</li>
<br>
<p>
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/3dprinting-fail-4.jpg" width="50%" height="50%">
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/3dprinting-fail-5.jpg" width="50%" height="50%">
</p>