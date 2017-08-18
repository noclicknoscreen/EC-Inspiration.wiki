Arduino sketch

## Hardware used
Arduino Uno Wifi Dev Edition - http://www.arduino.org/products/boards/arduino-uno-wifi

NFC shield V2 from seedstudio - http://wiki.seeed.cc/NFC_Shield_V2.0/

## Requirements and dependecies :
* Arduino IDE 1.8.x
* Library WifiLink
* Library [Oscuino](https://github.com/CNMAT/OSC) (Lib ArdOsc is not enough because it doesn't read OSC bundles)

To use WifiLink with The arduino Dev Edition :
* do the firmware update, and follow the threads below
  * Regular Arduino threads : http://www.arduino.org/learning/tutorials/advanced-guides/how-to-change-the-firmware-on-an-arduino-uno-wifi
  * But, finally this one tutorial was the most useful : https://projetsdiy.fr/esptool-update-firmware-nodemcu-esp8266-osx/#.WXHLPYppzdQ

* NFC Library :
  * Seeduino : some issues
  * Arduino PN532 : https://github.com/adafruit/Adafruit-PN532

## OSC Commands
You can find the OSC Api for millumin here
https://github.com/anome/millumin-dev-kit/wiki/OSC-documentation

We directly send Millumin commands from the NFC reader, which are :

_/millumin/action/launchColumn [index or "name"]_

_/millumin/myElementName/... to target the element named "myElementName"_

_/millumin/layer:myLayerName/... to target the layer named "myLayerName"_


OSC Commands are embedded into UDP frames
