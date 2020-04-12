<h1 align="center">Printing with MatterHackers NylonX</h1>
<p align="center">
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/NylonX.png?raw=true" height=400>
</p>
In order to make 3d printing with MatterHacker's carbon fiber NylonX easier, we're going to walk you through the steps needed to get your profiles correct, and printer tuned to print it the best. 
<br><br>

<h2>Marlin 2.0 changes</h2>
<p>In order to print with this filament there are a few lines at a minimum that you need to change to your printer firmware in order to print correctly. These 2 lines will increase your max temp limits. Other setting changes vary depending on if you have a direct drive setup or not, an ABL sensor, filament runout sensor, etc.</p>
<p>Line 453 and 461:</p>
<pre>
#define HEATER_0_MAXTEMP 300
</pre>
<pre>    
#define BED_MAXTEMP      150
</pre>


<h2> Slicer: Cura </h2>
If you don't already have Cura slicer installed you can download it <a href="https://ultimaker.com/software/ultimaker-cura">here</a> from their website. It is free and overall a very good slicer. 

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
 
<h2> Cura Print Settings </h2>
 As for print settings we recommend:
<h3> Quality </h3>
<li> Layer height: 0.2 </li>
<li> Initial Layer Height: 0.24 </li>
<h3> Shell </h3>
<li> Wall Line Count: 4 </li>
<li> Top Layers: 4 </li>
<li> Bottom Layers: 4 </li>
<h3> Infill </h3>
<li> Infill Density: 20% (or up to 30% on normal parts) </li>
<li> Infill Pattern: Cubic (personal preference) </li>
<h3> Material </h3>
<li> Printing Temperature: 255 C (or up to 260 C max) </li>
<li> Build Plate Temperature: 70 C (or down to 65 C min) </li>
<h3> Speed </h3>
<li> Print Speed: 20mm/s - 40mm/s (depends how small or large the print is) </li>
<li> Initial Layer Speed: 30 mm/s </li>
<h3> Travel </h3> 
<li> Enable Retraction: checked </li>
<li> Z Hop When Retracted: checked </li>
<h3> Cooling </h3>
<li> Enable Print Cooling: checked </li>
<li> Fan Speed: 100% (NOTE: It is IMPORTANT this is NOT for cooling the part, but cooling the hotend. The filament is not meant to be cooled by a fan like typical PLA.</li>
<h3> Support </h3>
<li> Generate support: NONE (the build files have build in support for prints) </li>
<h3> Build Plate Adhesion </h3>
<li> Build Plate Adhesion Type: Brim (helps keep the print from curling up) </li>
<br>
<h2>Drying your NylonX filament</h2>
<p>It is important to dry your NylonX otherwise it will not print correctly. We recommend the official PrintDry Filament Drying System on <a href="https://www.matterhackers.com/store/l/printdry-filament-drying-system/sk/MNXQRWQC?rcode=PPCADS&gclid=CjwKCAjw1cX0BRBmEiwAy9tKHosrghscUNi6sxr3Z5hE8TWJHhDAZpD7vby6vU-SyuljxkC95FlW0RoCK9QQAvD_BwE"> MatterHacker's website</a>. It is quite expensive at $124.99, but it does include a Filament storage vacuum sealed container with air removal pump.</p>
<p align="center"><img src="https://lh3.googleusercontent.com/DowsecDd91kP0MxZIaXsml8f5DKBDtMnySzFqc_5WakdFyF346ncNrZvyILMvYhBcYxiofMuAX9Y7xWgKlhwsZA=w640-h480-p-rw" width="50%" height="50%">
<p>However, if your budget is a bit tight for this project there is a cheaper alternative. The Flexzion Dehydrator for food on <a href="https://www.amazon.com/gp/product/B01J51JLCC/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1">amazon</a> will set you back only $40.95 exculding the Filament storage vacuum sealed container that you get with the PrintDry product. You will need to make some minor modifications to it. The dehydrator was meant for food and it therefore has many layers to hold the fruit. You're going to want to cut the layers to the end of the circle and place them back on top of each other. That way you now have abig hole in your filament dryer to put filament in. There are holes on the lid that you can feed your filament out of. </p>

<p align="center"><img src="https://images-na.ssl-images-amazon.com/images/I/71Plt15AEcL._AC_SL1500_.jpg" width="40%" height="40%"></p>

<h2> Printing errors and how to solve them </h2>
<li>The following error occured on our modified Creality CR-10. We believe this error had to do with a bad g-code slice. As you can see one side printed fine, but the other didn't. There were no layer shift in the print to make that a cause of failure. Sometimes these print fails happens and can't be avoided. This happened to be an overnight print. If you can catch a mid-print failing, stop it to reduce the waste of filament. 
</li>
<p>
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/print-fail-combined-1.png">
</p>
<br>
<li>The following error is due to a too high nozzle print temperature. We've experienced the best temp to be 255C. However, we have tried 260C and a few degrees hotter. This print was at 260C and maybe running a bit too fast. In order to avoid this issue print with at least 4 top and bottom layers. Also, print at 255C and depending on the size of print 25mm/s to 40mm/s print speed. 
</li>
<br>
<p>
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/print-fail-combined-2.png">
</p>

<h2>Successful Prints</h2>
<p>It is important to know that once you do get successful prints...they look incredible!</p>
<p>
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/good-prints-combined-2.png">
</p>
<p>
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/good-prints-combined-1.png">
</p>
<p>
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/good-prints-combined-3.png">
</p>
<p>
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/good-prints-combined-5.png">
</p>
<p>
<img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/good-prints-combined-4.png">
</p>
