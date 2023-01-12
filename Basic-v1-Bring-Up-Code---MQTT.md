This <strong>CWX-1</strong> Basic Bring Up Code (ThingSpeak), Wiki page, provides basic information to connect your computer to the CWX-1 and then flash some sample code which will read the sensors and update to Domoticz via MQTT.

&nbsp;

<strong>Overview</strong>

The original <strong>CWX 1 –  STEM SDK IoT (Compact Weather Station), </strong>contains a compact <a href="https://ditronix.net/download/bme280-pressure-humidity-temperature-sensor-datasheet/" target="_blank" rel="noopener">BME280</a> sensor which provides three readings, namely.
<ul>
 	<li><strong>Barometric Pressure</strong></li>
 	<li><strong>Temperature</strong></li>
 	<li><strong>Humidity</strong></li>
</ul>
In addition, a <a href="https://ditronix.net/download/sfh2440-ambient-light-sensor-datasheet/" target="_blank" rel="noopener">SFH2440</a> Ambient Light Sensor is fitted to measure ambient light level.
<ul>
 	<li><strong>Light Level</strong></li>
</ul>
These two sensors interface to an ESP-12S Series WiFi module, based on ESP8266 with built-in Flash.  The BME280 is connected to the I2C bus and the SFH2440 connects to the ESP's built-in ADC.

&nbsp;

<strong>Programming / Flashing UART Control</strong>

In order to ease programming, a simple two transistor circuit is added to the board which when connected to a USB to UART module, allows the host computer to control the DTR = Reset, and RTS = Boot Mode.  This makes recompiling and flashing so much simpler as you have no button pressing.

Our <a href="https://ditronix.net/shop/usb-2-0-to-uart-ttl-6-pin-3-3v-and-5v-power/">USB to UART module</a> has both of these connections.

&nbsp;

<a href="https://ditronix.net/wp-content/uploads/2022/03/USB-to-UART-Rear-Annotated.jpg"><img class="wp-image-1666 size-large aligncenter" src="https://ditronix.net/wp-content/uploads/2022/03/USB-to-UART-Rear-Annotated-e1647680214635-1024x337.jpg" alt="" width="760" height="250" /></a>

<img class="wp-image-1664 aligncenter" src="https://ditronix.net/wp-content/uploads/2022/03/UART-Control.png" alt="" width="375" height="375" />

<strong>Code Summary</strong>

The example bring up code will:
<ul>
 	<li>Setup the ESP prerequisites</li>
 	<li>Initialise WLAN</li>
 	<li>Initialise ThingSpeak Account / Channel</li>
 	<li>Initialise I/O</li>
 	<li>Loop (once every minute)
<ul>
 	<li>Read Temperature</li>
 	<li>Read Humidity</li>
 	<li>Read Pressure</li>
 	<li>Read Light</li>
 	<li>Update Domoticz via MQTT</li>
</ul>
</li>
</ul>
Note:
<ul>
 	<li>This bring-up example code does not enable power saving or sleep.</li>
 	<li>You will need to enter your WiFi SSID and Password.</li>
 	<li>You will need to enter your MQTT Server IP address and any login details.</li>
</ul>
&nbsp;

<strong>Domoticz</strong>

<a href="https://www.domoticz.com/wiki/MQTT" target="_blank" rel="noopener">https://www.domoticz.com/wiki/MQTT</a>

&nbsp;

<strong>Arduino IDE Setup</strong>

Once your ThingSpeak account and channel is configured, you can then load the example code into the Arduio IDE, Compile and Flash to the ESP.   The code has been annotated to be helpful in working through and should hopefully make sense.

Should you not have Arduino IDE installed, it can be easily <a href="https://www.arduino.cc/en/software" target="_blank" rel="noopener">downloaded</a> for Windows, Ubuntu, Linux, Mac etc via

Before you can compile the code, you will need to add the ESP8266 board and Libraries to the Arduino IDE.  Open Arduino IDE.
<ul>
 	<li>Board Manager
<ul>
 	<li>Tools &gt; Board &gt; Board Manager
<ul>
 	<li>type <strong>ESP8266</strong> in the search.  Click install the <strong>ESP8266 Communit</strong>y.</li>
</ul>
</li>
 	<li>Tools &gt; Board &gt; ESP8266 Boards. Select <strong>Generic ESP8266 Module</strong>.</li>
 	<li>Tools &gt; Manage Libraries.  This will open the Library Manager.
<ul>
 	<li>type <strong>PubSubClient</strong> in the search. Click install the <strong>PubSubClient by Nick O'Leary</strong></li>
 	<li>type <strong>BME280</strong> in the search. Click install the <strong>Adafruit BME280 Library</strong></li>
 	<li>type <strong>Uptime</strong> in the search. Click install the <strong>Uptime Library by Yiannis Bourkelis</strong></li>
</ul>
</li>
</ul>
</li>
</ul>
Your Arduino IDE should now be setup to load the example code and successfully flash to the CWX.

&nbsp;

<strong>Example Code</strong>

The below example is the CWX connected to the USB to UART. (Ignore the switch, which was used in development).

Ensure the header is plugged into the CWX the correct way round!

You will need to add sleep modes to this code in order to conserve power.

<span style="color: #ff0000;">Note: DO NOT connect the battery during programming - as the battery is not isolated from the programming header 3V3.  Your CWX will totally flash and run from the UART, with no external power.</span>

<a href="https://ditronix.net/wp-content/uploads/2022/03/CWX-12S-SDK-Programming-scaled.jpg"><img class="wp-image-1628 aligncenter" src="https://ditronix.net/wp-content/uploads/2022/03/CWX-12S-SDK-Programming-1024x754.jpg" alt="" width="506" height="373" /></a>

&nbsp;

Remember, the Arduino IDE has a Serial Debug Monitor built in.  If you select this, it will display the printed output in a separate window.   See Tools &gt; Serial Monitor.  (CTRL+SHIFT+M)

&nbsp;

[wpdm_package id='1899']

&nbsp;
<div class="wp-block-codemirror-blocks code-block ">
<pre class="CodeMirror" data-setting="{&quot;mode&quot;:&quot;clike&quot;,&quot;mime&quot;:&quot;text/x-csharp&quot;,&quot;theme&quot;:&quot;rubyblue&quot;,&quot;lineNumbers&quot;:false,&quot;lineWrapping&quot;:true,&quot;styleActiveLine&quot;:false,&quot;readOnly&quot;:true,&quot;align&quot;:&quot;&quot;}">/*
  Dave Williams, DitroniX 2019-2022 (ditronix.net)
  CWX 12S Compact Weather Station ESP12S SDK
  PCA v2204-106 - CWX-1_1.220406_Basic_Bring_Up_Test_Code_MQTT Firmware 1.220406 - 6th April 2022
  
  CWX-1 Compact Weather Station - MQTT Basic Test Code for Domoticz - No Sleep Version - subscribe("domoticz/in")
  
  The purpose of this test code is to cycle through the various main functions of the board as part of bring up testing.
 
  This test code is OPEN SOURCE and although is is not intended for real world use, it may be freely used, or modified as needed.
*/

#include "Arduino.h"
#include &lt;ESP8266WiFi.h&gt;
#include &lt;PubSubClient.h&gt;   // Search PubSubClient in Library (http://pubsubclient.knolleary.net/)
#include "Wire.h" 
#include &lt;Adafruit_BME280.h&gt;
#include &lt;Adafruit_Sensor.h&gt;

// ######### OBJECTS #########
Adafruit_BME280 bme; //BME280 connect to ESP8266 I2C (GPIO 4 = SDA, GPIO 5 = SCL)  // BME280 0x76 | BMP280 0x76 |  BMP180 0x77 

// ######### VARIABLES / DEFINES / STATIC #########

  // App
  String AppVersion = "v1.220406";
  String AppBuild = "DitroniX CWX 12S SDK PCA v2204-106";
  String AppName = "CWX Compact Weather Station - MQTT Test - No Sleep";

  // WLAN
  WiFiClient  espclient; 
  const char* ssid = "xxx";       // network SSID (name) 
  const char* password = "xxx";    // network password
  const uint32_t connectTimeoutMs = 5000; // WiFi connect timeout per AP. Increase when connecting takes longer.
  byte macaddress[6]; 

  // MQTT
  PubSubClient client(espclient);
  const uint8_t mqtt_server[] = {192, 168, 0, 10}; // MQTT Server IP Address
  const char* mqttUser = ""; // MQTT User - if applicable
  const char* mqttPassword = ""; // MQTT Password - if applicable
  unsigned long timerDelay = 5; // Every 1 mins
 
  // Variables
  char SensorResult[10];
  float SensorRAW;

  // **************** IO ****************
  
  // Define I2C (Expansion Port)
  #define I2C_SDA 4
  #define I2C_SCL 5  

  // **************** OUTPUTS **************** 
  #define LED_Status 2  // Define ESP Output Port LED
  
  // **************** INPUTS **************** 
  #define ADC A0  // Define ADC (0 DC - 1V DC)  

  // ######### FUNCTIONS #########

  // Scan I2C Devices
  void scan_i2c_devices() {
    Serial.print("Scanning I2C\t");
    byte count = 0;
    Serial.print("Found Devices: ");
    Serial.print(" Devices: ");
    for (byte i = 8; i &lt; 120; i++)
    {
    Wire.beginTransmission(i);
      if (Wire.endTransmission() == 0)
        {
        Serial.print(" (0x");
        Serial.print(i, HEX);
        Serial.print(")\t");
        count++;
        delay(1);
        }
    }      
    Serial.print("Found ");
    Serial.print(count, HEX);
    Serial.println(" Device(s)."); 
  } 

  // Initialise WLAN
  void InitialiseWLAN() {

    WiFi.mode(WIFI_STA); 
    
    if(WiFi.status() != WL_CONNECTED){  // Connect or reconnect to WiFi
      Serial.println("Attempting to connect to SSID: " + String(ssid));
    
      WiFi.begin(ssid, password); 
      
      // Let Stabalise
      delay(5000);     
    
      WiFi.setAutoReconnect(true);
      WiFi.persistent(false);
      
      Serial.println("WLAN SSID \t " + String(ssid)) + "(Wifi Station Mode)";
      Serial.printf("WLAN IP \t %s\n", WiFi.localIP().toString().c_str()); 
      Serial.printf("WLAN GW \t %s\n", WiFi.gatewayIP().toString().c_str());
      Serial.printf("WLAN MASK \t %s\n", WiFi.subnetMask().toString().c_str());
      Serial.println("WLAN MAC \t " + WiFi.macAddress());
      Serial.println("");
      }
  }  

  // Initialise Temperature Sensor
  void InitialiseTemperatureSensor(){ // BME280
    if (!bme.begin(0x76)) {
      Serial.println("Could not find a valid BME280 sensor, check wiring!");
      // while (1);
    }
  }

  // MQTT Callback
  void callback(char* topic, byte* message, unsigned int length) {
    Serial.print("Message arrived on topic: ");
    Serial.print(topic);
    Serial.print(". Message: ");
    String messageTemp;
    
    for (int i = 0; i &lt; length; i++) {
      Serial.print((char)message[i]);
      messageTemp += (char)message[i];
    }
    Serial.println(); 
  }

  void ReconnectMQTT() {
  
    // WLAN
    if(WiFi.status() != WL_CONNECTED){
      InitialiseWLAN(); 
      }
  
        // Stabalise
      delay(1000);  
      
      // Initialise MQTT Connection
      client.setServer(mqtt_server, 1883);
      client.setCallback(callback);
      Serial.println("Initialised MQTT");
            
    // Loop until we're reconnected
    while (!client.connected()) {
      Serial.print("Attempting MQTT connection...");
      // Attempt to connect
      if (client.connect("espclient")) {
        Serial.println("    MQTT Connected &amp; Subscribing");
        Serial.println(""); 
        // Subscribe
        client.subscribe("domoticz/in");  //Topic
      } else {
        Serial.print("      MQTT Failed, rc=");
        Serial.print(client.state());
        Serial.println(" try again in 5 seconds");
        // Wait 5 seconds before retrying
        delay(5000);
      }
    }
  }
  
  // ######### SETUP #########
  void setup() {
    
    //Stabalise
    delay(500);   
 
    // Initialize UART:
    Serial.begin(115200, SERIAL_8N1);  //115200  
    while (!Serial);
    Serial.println(""); 
    Serial.println(AppVersion + " Initialized");
    Serial.println(AppBuild);
    Serial.println(AppName);
    Serial.println(""); 

    // LED
    pinMode(LED_Status, OUTPUT);    
  
    // Initialize I2C 
    Wire.begin(I2C_SDA, I2C_SCL);
    scan_i2c_devices();    
    InitialiseTemperatureSensor();

    // WLAN
    if(WiFi.status() != WL_CONNECTED){InitialiseWLAN();}
    Serial.println(""); 
  }
  
  // ######### LOOP #########
  void loop() {

    // MQTT
    if (!client.connected()) { 
      ReconnectMQTT(); 
    } else {

      // WLAN Info
      Serial.printf("WLAN IP \t %s   MQTT Connected\n", WiFi.localIP().toString().c_str()); 
          
      // Temperature ÂºC and round to 1 decimal place
      SensorRAW = bme.readTemperature();
      dtostrf (SensorRAW, 5, 1, SensorResult);
      sprintf (SensorResult, "%s", SensorResult);
      Serial.print("Temperature (ÂºC): ");  Serial.println(SensorResult);
      client.publish("cwx/temperature", SensorResult);
          
      // Humity % and round to no decimal places
      SensorRAW = round(bme.readHumidity()); 
      dtostrf(SensorRAW,5,0,SensorResult);      
      Serial.print("Humidity (%): ");   Serial.println(SensorResult);
      client.publish("cwx/humidity", SensorResult);    
      
      // Pressure and round to no decimal places
      SensorRAW = (bme.readPressure() / 100.0F);
      dtostrf(SensorRAW,5,0,SensorResult); 
      Serial.print("Pressure (hPa): "); Serial.println(SensorResult);
      client.publish("cwx/pressure", SensorResult);  
      
      // Light Reading
      SensorRAW = analogRead(ADC);
      dtostrf(SensorRAW,5,0,SensorResult);
      Serial.print("Light: ");  Serial.print(SensorResult ); 
      Serial.println("");    
      client.publish("cwx/lightmeter", SensorResult);  
         
      Serial.println(""); 
      }
            
    // Hearbeat LED
    digitalWrite(LED_Status, LOW);   // turn the LED on (HIGH is the voltage level)
    delay(250);                       // wait for a second
    digitalWrite(LED_Status, HIGH);    // turn the LED off by making the voltage LOW

    // Loop Delay
    delay(timerDelay * 1000);

  }
</pre>
</div>
&nbsp;