# blinker-js
Blinker node.js library for hardware. Works with Raspberry Pi, Banana Pi, linux.  

# What's Blinker
[Blinker](https://blinker-iot.com/) 是一个运行在 IOS 和 Android 上用于控制嵌入式硬件的应用程序。你可以通过拖放控制组件，轻松地为你的项目建立图形化控制界面。  

# 目前支持的硬件
* Raspberry Pi boards
* Banana Pi boards  
* Linux boards
  
# 连接类型
* Bluetooth Smart (BLE 4.0)  
* WiFi  
* MQTT  
  
# 准备工作
开始使用前你需要做好如下准备:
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