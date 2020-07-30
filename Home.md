<img align="right" src="https://github.com/Joolee/nl.joolee.homey.espeasy/raw/master/assets/images/small.png">

[ESP Easy](https://www.letscontrolit.com/wiki/index.php?title=ESPEasy) is a firmware for ESP8266 boards like the WeMos D1 and NodeMCU. It allows you to quickly make custom devices with switches, sensors and other hardware for use in Domotica setups. [Homey](https://homey.app/) is a Domotica controller with support for a bunch of different protocols. This app binds them together by adding support to Homey for connecting with ESP Easy units.

# Usage
Follow these steps to start using ESP Easy together with Homey:
1. [Install ESP Easy](1.-Install-ESP-Easy)
2. [Install the Homey app](2.-Install-the-Homey-app)
3. [Configure Homey as controller](3.-Configure-Homey-as-controller)
4. [Add a "System info" device](4.-Add-a-"System-info"-device)
5. [Add unit to Homey](5.-Add-unit-to-Homey)
6. [Add sensor to Homey](6.-Add-sensor-to-Homey)
7. [Add GPIO device](7.-Add-GPIO-device)

# Get help
* Read this Wiki
* Get support in the [Forum](https://community.athom.com/t/esp-easy/30381)
* Report issues or feature requests in the [bug tracker](/Joolee/nl.joolee.homey.espeasy/issues)
* [Get a new device supported](Get-new-device-supported)

# Supported boards
The app has been developed and tested for NodeMCU V3 and NodeMCU ESP32 boards but it should work with all boards. The board below have their pin-layout listed in the GPIO pairing wizards and block potentially problematic pins from being used.
Additionally, two 'All ports' dummy boards can be selected to simply allow all ports to be selected.
* NodeMCU V3
* Wemos D1 Mini
* NodeMCU ESP32
* Lolin32 OLED
* ESP32 (All ports)
* ESP8266 (All ports)

you can select the board from a unit settings page.
If you run into any problems with other boards or want to have the pin-layout displayed in the GPIO pairing wizard, let me know in a [feature request](/Joolee/nl.joolee.homey.espeasy/issues)!

# Supported devices
## GPIO output devices
* Boolean
* Pulse
* PWM
* RTTTL
* Tone

## Extension boards
* MCP23017 (16x extra GPIO input/output pins)

## Input devices
* Switch Input (Only in "Switch" mode, type "Normal switch" and no special events)
	* P001 Switch input - Switch
	* P009 Switch input - MCP23017
	* P019 Switch input - PCF8574
	* P033 Generic - Dummy Device (Possible values -1, 0 and 1. See the [Wiki](6.-Add-sensor-to-Homey#user-content-whats-next) for more information)
* Analog Input
	* P002 Analog input - internal
	* P060 Analog input - MCP3221
	* P025 Analog input - ADS1115
	* P007 Analog input - PCF8591
* Pulse Counter
	* P003 Generic - Pulse counter
* Environment (Temperature, pressure, humidity)
	* P006 Environment - BMP085/180
	* P028 Environment - BMx280
	* P005 Environment - DHT11/12/22 SONOFF2301/7021
	* P034 Environment - DHT12 (I2C)
	* P004 Environment - DS18b20
	* P024 Environment - MLX90614
	* P032 Environment - MS5611 (GY-63)
	* P031 Environment - SHT1X
	* P014 Environment - SI7021/HTU21D
	* P039 Environment - Thermocouple
* P1 Energy Meter (http://www.esp8266thingies.nl/wp/)
	* P044 Communication - P1 Wifi Gateway

As my own use cases are limited, I need your input for Supporting more boards, devices and languages. [Read here](Get-new-device-supported) how you can help me!

# Shortcuts to the Wiki
You can use the following shortcuts to access the Wiki:
* https://git.io/homey-esp-wiki
* https://git.io/homey-esp-controller
* https://git.io/homey-esp-sysinfo
* https://git.io/homey-esp-idxs