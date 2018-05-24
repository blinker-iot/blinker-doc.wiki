# blinker-js
Blinker node.js library for hardware. Works with Raspberry Pi, Banana Pi, linux.  

# What's Blinker
[Blinker](https://blinker-iot.com/) is a platform with iOS and Android apps to control embedded hardware like Arduino. You can easily build graphic interfaces for all your projects by simply dragging and dropping widgets.  
  
# Currently supported hardware
* Raspberry Pi boards
* Banana Pi boards  
* Linux boards
  
# Connection types
* Bluetooth Smart (BLE 4.0)  
* WiFi  
* MQTT  
  
# Prerequisites
You should have the following ready before beginning with hardware:
* [Node.js](https://github.com/nodesource/distributions) v8.x or newer  
[Install Node.js on Raspberry Pi](https://www.w3schools.com/nodejs/nodejs_raspberrypi.asp)  

* Install the [ws](https://github.com/websockets/ws)  
`npm install ws -g`  

* Install the [node-mdns-js](https://github.com/mdns-js/node-mdns-js)  
`npm install mdns-js -g`   

* Install the [MQTT.js](https://github.com/mqttjs/MQTT.js)  
`npm install mqtt -g`   

* Install the [blinker-js](https://github.com/blinker-iot/blinker-js)  
Download then `npm link`  