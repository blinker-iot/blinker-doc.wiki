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

# Blinker Api
## Configuration
### Blinker.begin()
Call **Blinker.begin()** to configure Blinker:
```
Blinker.begin(...)
```
Choose different parameters based on the type of connection you use  
  
BLE:
```
const blinker = require('/usr/lib/node_modules/blinker');
const Blinker = new blinker('BLINKER_BLE');

Blinker.begin();
```  
> Node.js BLE support need to do  

<!-- >SerialBLE Modules:  
>**Blinker.begin()** will config SoftWareSerial with default settings.  
>  
>Blinker.begin();// default settings digital pins 2(RX) 3(TX) and baudrate 9600 bps  
>Blinker.begin(4, 5);// config digital pins 4(RX) 5(TX) with default baudrate 9600 bps  
>Blinker.begin(4, 5, 115200);// config digital pins 4(RX) 5(TX) and baudrate 115200 bps   -->
  
WiFi:
```
const blinker = require('/usr/lib/node_modules/blinker');
const Blinker = new blinker('BLINKER_WIFI');

Blinker.begin();
```  
  
MQTT:
```
const blinker = require('/usr/lib/node_modules/blinker');
const Blinker = new blinker('BLINKER_MQTT');

Blinker.begin();
```

**begin()** is basically doing these steps:  
1.Configure hardware  
2.Wait for connection app  

## Connection management
<!-- ### Blinker.connect()
This function will try onnecting to app.  
Return true when connected, return false if timeout reached.  
Default timeout is 10 seconds.
```
result = Blinker.connect()  
  

timeout = 30000 # ms  
result = Blinker.connect(timeout)
```
### Blinker.disconnect()
Disconnect **Blinker** connection
```
Blinker.disconnect()
``` -->
### Blinker.connected()
Get the status of **Blinker** connection
```
Blinker.on('connected', function() {
    console.log('device connected!');
});
``` 
<!-- Blinker.connected() --> 
<!-- ### Blinker.run()
This function should be called frequently to process incoming commands and perform of Blinker connection. It is usually called in main
```
if __name__ == '__main__':  
    while True:  
        Blinker.run()
``` -->
## Data management
<!-- ### Blinker.available()
Return true when data already arrived and stored in the receive buffer
```
if Blinker.available():  
    print('data available')  
else:  
    print('none data')
``` -->
### Blinker.read()
This function to reads characters from Blinker into a string.
```
Blinker.read(function(data){
    console.log('read data: ', data);
});
```
`*max read data bytes is 256bytes`
### Blinker.print()
Prints data to Blinker app
```
Blinker.print(data)
```
<!-- Prints a Json data to Blinkrt app, eg: {"temp":30.2}
```
Blinker.print("temp", 30.2)
```  
Prints a Json data with unit to Blinkrt app, eg: {"temp":"30.2 °C"}
```
Blinker.print("temp", 30.2, "°C");
``` -->
>Json data can display in the Blinker TEXT widget  

```
*max send data bytes is 128bytes  
*when use MQTT, print interval need more than 1s   
eg:  
Blinker.print("hello");  
Blinker.delay(1000);  
Blinker.print("world);  
```  

### Blinker.beginFormat() && Blinker.endFormat()
when use **beginFormat** , each data you **print** will format as Json data and save in send buffer. The buffer will send when use **endFormat**.
```
Blinker.beginFormat();  
Blinker.print({"Hello":"Blinker"});
Blinker.print({"start":"end"});
Blinker.print({"number":123});
Blinker.endFormat();
```
>when endFormat, will send Json data {"Hello":"Blinker","start":"end","number":123}  


### Blinker.notify()
when use **notify** . Sending data begins with exclamation point, will send notification to app,  otherwise Json data will be sent to app.  

send notify
```
Blinker.notify("!notify");
```
send Json data, eg: {"notice":"notify"}
```
Blinker.notify("notify");
```  

## App Widgets
<!-- ### Blinker.wInit()
Init widget, **Button** **Slider** and **Toggle** widget recommended to initialize before use.
```
Blinker.wInit("ButtonName", W_BUTTON)  
Blinker.wInit("SliderName", W_SLIDER)  
Blinker.wInit("ToggleName", W_TOGGLE)//keyName, type  
```
>type:  
>W_BUTTON Button  
>W_SLIDER Slider  
>W_TOGGLE Toggle  
>W_RGB    RGB   -->

### Blinker.button() 
Device receives an update of **Button** state from app, return true when **Pressed**, return false when **Released**.
```
Blinker.button('ButtonKey', function(msg) {
    if (msg == 'tap') {
        console.log('Button tap!');
    }
    else if (msg == 'press') {
        console.log('Button pressed!');
    }
    else if (msg == 'pressup') {
        console.log('Button release!');
    }
});
```  
### Blinker.slider()
Return the latest update of **Slider** value from app
```
Blinker.slider('SliderKey', function(msg) {
    console.log('Slider read! ', msg);
});
```
### Blinker.toggle() 
Device receives an update of **Toggle** state from app, return true when **ON**, return false when **OFF**.
```
Blinker.toggle('ToggleKey', function(msg) {
    console.log('Toggle read! ', msg);
});
```
### Blinker.joystick()
Return the latest update of **Joystick** value from app
```
Blinker.joystick(function(msg) {
    console.log('Joystick read! ', msg);
    console.log('X read! ', msg[0].toString());
    console.log('Y read! ', msg[1].toString());
});
```
### Blinker.ahrs()
Send **AHRS** attach commond to Blinker
```
Blinker.attachAhrs()
```
Return the latest update of **AHRS** value from app
```
Blinker.ahrs(function(msg) {
    console.log('AHRS read! ', msg);
    console.log('YAW read! ', msg[0].toString());
    console.log('PITCH read! ', msg[1].toString());
    console.log('ROLL read! ', msg[2].toString());
});
```
Send **AHRS** detach commond to Blinker
```
Blinker.detachAhrs()
```
### Blinker.gps()
Return the latest update of **GPS** value from app
```
Blinker.gps(function(msg) {
    console.log('GPS read! ', msg);
    console.log('LANG read! ', msg[0].toString());
    console.log('LAT read! ', msg[1].toString());
});
```
> LONG for longitude  
> LAT for latitude  

### Blinker.rgb()
Return the latest update of **RGB** value from app
```
Blinker.rgb("RGBKEY",function rgb1(msg) {
    console.log('RGB read! ', msg);
    console.log('R read! ', msg[0].toString());
    console.log('G read! ', msg[1].toString());
    console.log('B read! ', msg[2].toString());
});
```
### Blinker.vibrate()
Send vibrate commond to Blinker, default vibration time is 500 milliseconds
```
Blinker.vibrate();  
Blinker.vibrate(255);
```
<!-- ## Delay
### Blinker.delay()
This function can process incoming commands and perform of Blinker connection when delay
```
Blinker.delay(500)
```   -->
## Debug
If you want debug output all detail :
```
const blinker = require('/usr/lib/node_modules/blinker');
const Blinker = new blinker('BLINKER_WIFI');

Blinker.setDebug('BLINKER_DEBUG_ALL');
Blinker.begin();
```
## LOG
After enabled debug, you can use **BLINKER_LOG()** to debug output:
```
Blinker.log("detail message 1")  
Blinker.log("detail message 1", " 2")  
```

  
# Thanks
[ws](https://github.com/websockets/ws) - for Blinker to build up a websocket server  
[node-mdns-js](https://github.com/mdns-js/node-mdns-js) - for Blinker to build up a mDNS service  
[MQTT.js](https://github.com/mqttjs/MQTT.js) - for Blinker to build up a MQTT Client  
[bluez](http://www.bluez.org/) - for Blinker to build up a BLE service  