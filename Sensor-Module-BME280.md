The <strong>CWX</strong> uses a <a href="https://ditronix.net/download/bme280-pressure-humidity-temperature-sensor-datasheet/" target="_blank" rel="noopener"><strong>BME280</strong></a> High Precision Temperature, Humidity and Barometric Pressure Sensor.  This digital sensor module being contained on it's own PCB and interfaces to the standard I2C bus, such as used on most microcontrollers such as ESP8266 series, Arduino boards, Raspberry PI etc.

This <a href="https://ditronix.net/download/bme280-pressure-humidity-temperature-sensor-datasheet/" target="_blank" rel="noopener"><strong>BME280</strong></a> module is factory calibrated to provide a high accuracy reliable, stable and durable sensor for many microelectronic projects.
<ul>
 	<li>Temperature Range -40 to +85°C (with ±1.0°C accuracy)</li>
 	<li>Humidity Range 0-100% (with ±3% accuracy)</li>
 	<li>Pressure Range 300-1100 hPa (with ±1 hPa absolute accuracy)</li>
 	<li>Voltage Range 1.8 to 5V DC</li>
 	<li>I2C speed, up to 3.4 MHz</li>
 	<li>I2C Default Address 0x76 (can be changed by altering the S1 solder pads)</li>
</ul>
&nbsp;

<img class="aligncenter wp-image-1995" src="https://ditronix.net/wp-content/uploads/2022/04/BME280-PCB-Top.jpg" alt="" width="300" height="246" /><img class="aligncenter wp-image-1997" src="https://ditronix.net/wp-content/uploads/2022/04/BME280-PCB-Bottom.jpg" alt="" width="300" height="251" />

&nbsp;

This module can be interfaced to either 5V or 3V3 (3.3v), electronic projects, the <strong>CWX-1</strong> is 3V3 based.

These modules may be supplied configured as either 5V or 3V3, as shown in the below schematic.

&nbsp;

<img class="aligncenter size-large wp-image-1996" src="https://ditronix.net/wp-content/uploads/2022/04/BME280-Schematic-1024x803.jpg" alt="" width="760" height="596" />

&nbsp;

Using either default voltage selection, the <a href="https://ditronix.net/download/bme280-pressure-humidity-temperature-sensor-datasheet/" target="_blank" rel="noopener"><strong>BME280</strong></a> will still work on the <strong>CWX</strong>.

The fixed voltage regulator (U4), is a small LDO device and allows the <a href="https://ditronix.net/download/bme280-pressure-humidity-temperature-sensor-datasheet/" target="_blank" rel="noopener"><strong>BME280</strong></a> to work from a supply voltage range of circa 1.8 - 5V DC.

&nbsp;

<b>Possible Performance</b><strong> Improvements</strong>

Removing the LDO (<a href="https://ditronix.net/download/cystek-lm6206-3-0-ldo-datasheet/" target="_blank" rel="noopener">Cystek LM6206</a>-3.0 SOT23 Device), has been reported to:
<ul>
 	<li>Increase the battery life.
<ul>
 	<li><em>The LDO may have minuscule residue operating current and a valid point.</em>
<ul>
 	<li>According to the <a href="https://ditronix.net/download/cystek-lm6206-3-0-ldo-datasheet/" target="_blank" rel="noopener">datasheet</a>, this device can draw up to 15uA, but typically only 7uA.</li>
</ul>
</li>
</ul>
</li>
 	<li>Improve the temperature accuracy (due to potential heat from regulator)
<ul>
 	<li><em>This is very unlikely as the LDO is other side of PCB and opposite ends.</em></li>
</ul>
</li>
</ul>
This involves carefully removing the 3pin LDO device and shorting pins as shown, which we have done in preparation for some future testing.  Photo shows the LDO in place and on the right, the LDO removed and a short added.

<em>Note: This will require some fine soldering and ideally a magnifier of some description.</em>

&nbsp;

<img class="aligncenter size-large wp-image-2002" src="https://ditronix.net/wp-content/uploads/2022/04/BME280-Regulator-Removal-1024x455.jpg" alt="" width="760" height="338" />

&nbsp;

The current has been <a href="https://it-net.blog/?p=148&amp;lang=en" target="_blank" rel="noopener">reported to drop from around 7uA to 0.2uA in sleep mode</a>.   Looking at the LDO datasheet, this would seem reasonable.

The normal operating mode current has been reported to fluctuate around 700uA to 300uA.  The code is best written to keep the sensor in sleep mode as long as possible, during the loop cycle.

Both of these measurements are to be checked. Feedback welcomed.

&nbsp;

<strong>External</strong>

Other <a href="https://lastminuteengineers.com/bme280-arduino-tutorial/" target="_blank" rel="noopener">external reading</a> which may be of interest.

&nbsp;