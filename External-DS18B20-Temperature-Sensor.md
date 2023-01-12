<strong>The CWX Boards, </strong>includes on-board digital temperature sensor, however it would be great to also add an external temperature sensor, such on a greenhouse or room.

<img class="aligncenter wp-image-1826 " src="https://ditronix.net/wp-content/uploads/2022/03/CWX-1-IoT-STEM-SDK-1024x884.jpg" alt="" width="558" height="482" />

Using the I2C connector and sharing the I2C bus, it is very easy to add one to test, or more, one-wire digital temperature sensors as they only require one data line (3V3 and GND) to communicate with <strong>CWX</strong>.

The I2C interface on the CWX SDK already has a 10K resistor fitted to 3V3, so all you need to do is connect the sensor as shown below. <strong>A dedicated GPIO16 connection was added on PCB revisions 1.2204-106, which also has a 4k7 to VCC.</strong>
<ul>
 	<li><strong>Red</strong> = Power = <strong>3V3</strong></li>
 	<li><strong>Yellow</strong> = Data = <strong>SDA or GP16</strong></li>
 	<li><strong>Black</strong> = Ground = <strong>GND</strong></li>
</ul>
<img class="wp-image-1846 size-full aligncenter" src="https://ditronix.net/wp-content/uploads/2022/03/DS18S20-External-Probe-with-Connections.png" alt="" width="682" height="656" />

<strong>Features of the DS18B20</strong>
<ul>
 	<li>Easy to interface and control</li>
 	<li>Wide temperature range: -55 to 125°C</li>
 	<li>Accuracy +/-0.5 ºC (between the range -10ºC to 85ºC)</li>
 	<li>Temperature Limit Alarm Thresholds</li>
 	<li>Multiple sensors can share one pin</li>
 	<li>Unique 64 bit ID burned into each device</li>
 	<li>Cable is jacketed in PVC</li>
 	<li>Although not IP rated, these are Waterproof, Moisture Proof and Rustproof.</li>
 	<li>Usable with 3.0-5.0V supply.</li>
</ul>
&nbsp;

<strong>Example code </strong>

To be added

<strong>Example Output </strong>

Temperature for external DS18B20 Sensor: 0 23.81°C