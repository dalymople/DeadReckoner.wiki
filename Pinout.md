# DeadReckoner Pinout

## Raspberry Pi Header
<p align="center">
<img src="https://github.com/dalymople/DeadReckoner/blob/master/Images/RPi Module/pinout_header.jpg" alt="Header pinout" width="600"/>
</p>
<p>The header is a 40 pin 2 row 0.2" pitch header, that mates with a standard Raspberry Pi header. For a reference on the pinout, please see <a href="https://pinout.xyz/">pinout.xyz</a>, pin 1 is marked on the bottom silkscreen and is shown in the image above (top view).</p>
<p>These pins are used for breaking out the power supply</p>
<ul>
<li> <b>+5V</b> (pin 2 and 4) This pin is required and provides power to the board via filtering caps and a +3v3 linear regulator. This line does not have to be super clean, but excess noise will impact the performance of your board. The average supply current with a passive antenna is ~25mA, active antenna's will increase the power consumption.</li>
<li><b>GND</b> (pins 6, 9, 14, 20, 25, 30, 34 and 39) This pin is required and is the power, signal and USB ground.</li>
</ul>
<p>All of the other signals are optional. <b>NB</b> these signals must be configured by jumpers and some are connected.</p>
<ul>
<li><b>SDA</b> (pin 3) I2C serial data</li>
<li><b>SCL</b> (pin 5) I2C serial clock</li>
<li><b>RX</b> (pin 8) Serial data into the GPS module</li>
<li><b>TX</b> (pin 10) Serial data from the GPS module</li>
<li><b>INT</b> (pin 11) External interrupt (configurable)</li>
<li><b>PPS</b> (pin 13) A configurable time pulse output, this is configurable to GPS time or UTC time and with a ride range of frequencies. It is also connected to the blue LED. </li>
<li><b>RST</b> (pin 15) Drive this pin low to hardware reset the module. Do not use as an enable line.</li>
<li><b>MOSI</b> (pin 19) SPI data to the GPS module</li>
<li><b>MISO</b> (pin 21) SPI data from the GPS module</li>
<li><b>SCK</b> (pin 23) SPI serial clock</li>
<li><b>CS</b> (pin 24) SPI chip select</li>
</ul>

## Wire Pads
<p align="center">
<img src="https://github.com/dalymople/DeadReckoner/blob/master/Images/RPi Module/pinout_wirepads.jpg" alt="Wire pads pinout" width="600"/>
</p>
<p> All of the wire pad connections are optional and provide an alternative way to break out the signals.<br><b>NB</b> these signals must be configured by jumpers and some are connected. See the above descriptions for the pin functions.</p>

## Antenna Connector
<p align="center">
<img src="https://github.com/dalymople/DeadReckoner/blob/master/Images/RPi Module/pinout_ufl.jpg" alt="Antenna pinout" width="600"/>
</p>
<p> The antenna connector is a uFL connector and is biased to support active antennas. An external antenna is required as there is no internal antenna in this module.<br><b>NB</b> this connector is small and delicate! Use strain relief and avoid repeatedly connecting and disconnecting cables.</p>

## USB Connector
<p align="center">
<img src="https://github.com/dalymople/DeadReckoner/blob/master/Images/RPi Module/pinout_usb.jpg" alt="USB pinout" width="600"/>
</p>
<p>The USB connector allows the module to be connected to a computer (or other USB host). When this connector is connected it will enumerate as a com port and light the USB led. In order to prevent back feeding into the header pins, the device cannot be powered from the USB port alone.</p>
<p><b>NB</b> Please be careful with this connector, it will take normal use but it is not bullet proof. When removing a cable, pull the cable straight out of the connecter without twisting it up or down.</p>

## Battery Connector
<p align="center">
<img src="https://github.com/dalymople/DeadReckoner/blob/master/Images/RPi Module/pinout_battery.jpg" alt="USB pinout" width="600"/>
</p>
<p>The battery connector allows for the connection of a 12mm diameter backup battery (CR1220 or CR1225). The plus symbol on the connector shows the correct battery orientation.<br>
The battery prevents the volatile memory from being wiped on power down which leads too much faster position fixes. If the module has not moved since power down, the dead reckoning behaviour will allow navigation to start immediately even without a GPS position fix.</p>