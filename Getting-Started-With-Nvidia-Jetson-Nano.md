<h2>Where to Buy Nvidia Jetson Nano</h2>
<p align="center">
<img src="https://www.nvidia.com/content/dam/en-zz/Solutions/intelligent-machines/jetson-store/nvidia-jetson-nano-dev-kit-2c50-D.png" width=420>
</p>
<br>
<a href="https://www.nvidia.com/en-us/autonomous-machines/jetson-store/">Link to NVIDIA Jetson Store<a/>
<br><br>
<p><strong>NOTE:</strong> The developer kit does not include power supply, camera, or any other accessories.
See <a href="https://github.com/KyleGaither/Autonomous_3D_Jeep/wiki/Bill-Of-Materials-list">Build of Materials List</a>
for purchase links to additional required hardware
</p>


<h2>Installing Latest Version of Jetpack for Jetson Nano</h2>
<p><Download the latest Version of JetPack(4.3 at time of writing) and flash OS using Balena Etcher</p>
<p><a href="https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#write">Nvidia's installation guide</a> covers all platforms and is easy to follow. This tutorial includes an optional section on how to use Nvidia SDK Manager to install the DeepStream library on Nano. Learning how to use SDK Manager will make transition to more powerful hardware such as the <strong>Jetson TX2</strong> and <strong>Jetson Xavier</strong> much easier. Below is a condensed tutorial of the Nvidia Installation guide on Windows after SD Card Formatter has been installed</p>
<ol>
  <li>
  If SD card is brand new, choose the quick format option. quick format is significantly faster than overwrite format. If SD card has been used as an OS for Raspberry Pi or other applications, choose overwrite format.
  <p align="center">
  <img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/sd-card-formatting.jpg?raw=true" height=300>
  </p>
  </li>
</ol>


<h2>Nvidia SDK Manager Tutorial: Optional</h2>
<p><strong>IMPORTANT:</strong> Nvidia SDK Manager requires a running installation of the Ubuntu Linux operating system(Ubuntu 18.04LTS) on the Jetson and host machine in order to use the auto installation feature. The JetPack Installation flashed using Etcher meets this requirement and it is not recommended to use a virtual Ubuntu machine for SDK manager due to restrictions of USB devices on virtual machines. <strong>A first boot of the Jetson is required before using SDK manager</strong>. A guide for dual booting Native Windows and Ubuntu 18.04 without partitioning will be added later. Forgoing the auto installation feature requires jumper headers and significantly more experience using embedded hardware.</p>
<h3>Perquisites</h3>
<ol>
  <li>A Host Machine running Ubuntu 18.04LTS </li>
  <li>Jetson Nano with latest Jetpack version installed and <strong>booted at least once.</strong>
  <p><strong>NOTE:</strong> First Boot means home screen shown below was reached prior to using Nvidia SDK. This means a username and password was created. Username and password is needed for auto-installation feature
  <img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/firstBoot_homescreen.png?raw=true">
  </p>
  </li>
  <li>A micro USB cable. If powering the nano from micro USB, ensure the cable is capable of supplying 2.5 amps and can transmit data. The micro USB cable is used by the SDK Manager for local communication protocol. </li>
</ol>


<h4>Downloading Nvidia SDK to Ubuntu Host Machine</h4>
<ul>
  <li>On Ubuntu Host Machine, Download the Nvidia SDK manager from the <a href="https://developer.nvidia.com/embedded/downloads">Jetson     Download Center.</a>
  <p><strong>IMPORTANT:</strong> An Nvidia Developer Account is required to use SDK Manager. Developer Account is free with a valid email.
  </li>
</ul>

<h4>Flashing Jetson Nano OS with DeepStream Using NVIDIA SDK Manager</h4>
<ol>
  <li>
  Open the SDK Manager from the Ubuntu Launchpad located at the bottom left corner of the screen or from the applications folder. A Picture of the Application Logo is shown below.
  <p align="center">
  <img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/SDK_screenshot2.png?raw=true" width=200>
  </p>
  </li>

  <li>
  Login to SDK Manager using Nvidia Developer Account. A screen shot of the login screen is shown below.
  <p align="center">
  <img src="https://github.com/KyleGaither/Autonomous_3D_Jeep/blob/master/images/SDKmanagerLogin.png?raw=true" width=600
  </p>
  </li>
  
  <li>
  Select the Jetson Nano Developer Kit under the Target Hardware section
  <p align="center">
  </li>