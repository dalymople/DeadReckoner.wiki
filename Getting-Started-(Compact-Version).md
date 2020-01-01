# How to setup your module!
<p>I recommend starting by hooking the module up to a pc and using the uBlox software to verify that the device is working properly and to configure the device.

## Step 1. Antenna connector
<p>Connect the antenna to the uFL connector. Small active patch antenna's will work, but a high quality antenna that handles multiple constellations (GPS, GLONASS, BeiDou and Galileo) with high gain will provide the bast signal.</p>
<p align="center">
<img src="https://github.com/dalymople/DeadReckoner/blob/master/Images/Compact Module/connect_ant.jpg" alt="Connecting antenna to the device." width="600"/>
</p>

## Step 2. Connect the usb cable
<p>The usb cable can be used to supply power to the compact module. Once connected the GPS module will automatically enumerate as a com port on your computer.</p>
<p align="center">
<img src="https://github.com/dalymople/DeadReckoner/blob/master/Images/Compact Module/connect_usb.jpg" alt="Connecting usb to the device." width="600"/>
</p>

### Serial Monitor
<p> If you open a serial monitor (Arduino or similar) and connect to the com port (9600 baud, NL termination) you should see NMEA sentences being printed. You can now send NMEA sentences back to the device to configure it, however there are so many settings this can be a bit daunting! The recommended method is to use the uBlox software called u-center. You can download this from <a href="https://www.u-blox.com/en/product/u-center">the uBlox website.</a> Oh, and this is Windows only... Sorry.</p>
<p align="center">
<img src="https://github.com/dalymople/DeadReckoner/blob/master/Images/serial_monitor.png" alt="Serial monitor screenshot" width="600"/>
</p>

### uBlox u-center
<p>If you have a PC and have u-center installed you can configure the device using that instead and get some quite detailed information and the device.</p>
1. First connect to the device
<p align="center">
<img src="https://github.com/dalymople/DeadReckoner/blob/master/Images/u-center_connect.jpg" alt="Connecting u-center to the device." width="600"/>
</p>
2. The `View` menu then gives heaps of options for inspecting the device behaviour, but perhaps the most useful is the `Configuration View` which lets you change all of the configuration options in GUI.
<p align="center">
<img src="https://github.com/dalymople/DeadReckoner/blob/master/Images/u-center_cfg.jpg" alt="Using u-center to configure the device." width="600"/>
</p>