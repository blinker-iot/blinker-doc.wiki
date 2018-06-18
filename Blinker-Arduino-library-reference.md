# blinker-library
Blinker library for embedded hardware. Works with Arduino, ESP8266, ESP32.  

# What's Blinker
[Blinker](https://blinker-iot.com/) is a platform with iOS and Android apps to control embedded hardware like Arduino. You can easily build graphic interfaces for all your projects by simply dragging and dropping widgets.  
  
# Currently supported hardware
* Arduino boards
    - Arduino Uno, Duemilanove
    - Arduino Nano, Mini, Pro Mini, Pro Micro, Due, Mega
* ESP8266 based boards with [esp8266/arduino](https://github.com/esp8266/arduino)  
* ESP32 based board with [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)  
  
# Connection types
* Bluetooth Smart (BLE 4.0)  
* WiFi  
* MQTT  
  
# Prerequisites
You should have the following ready before beginning with any board:
* [Arduino IDE](https://www.arduino.cc/en/Main/Software) 1.6.12 or later
* Install the [esp8266/arduino](https://github.com/esp8266/arduino) core via the Arduino IDE Boards Manager
* Install the [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32) cora following [Installation Instructions](https://github.com/espressif/arduino-esp32#installation-instructions) 
<!-- * Install the [WebSockets](https://github.com/Links2004/arduinoWebSockets) library via the Arduino Library Manager   -->
  
# Blinker Api
## Configuration
### Blinker.begin()
Call **Blinker.begin()** to configure Blinker:
```
Blinker.begin(...);
```
Choose different parameters based on the type of connection you use  
  
BLE:
```
#define BLINKER_BLE  
#include <Blinker.h>  
  
void setup() {  
    Blinker.begin();  
}
```  

>SerialBLE Modules:  
>**Blinker.begin()** will config Serial with default settings(use SoftwareSerial).  
>  
>Blinker.begin();// default settings digital pins 2(RX) 3(TX) and baudrate 9600 bps  
>Blinker.begin(4, 5);// config digital pins 4(RX) 5(TX) with default baudrate 9600 bps  
>Blinker.begin(4, 5, 115200);// config digital pins 4(RX) 5(TX) and baudrate 115200 bps  
>  
>if config Blinker.begin(0, 1);  
>0 1 is HardwareSerial RX TX, Blinker will use HardwareSerial to communicate with BLE module  
>Blinker.begin(15, 14);//Arduino MEGA 15, 14 is Serial3  
>  
>Warnning:  
>Arduino MEGA these IO can set as RX pin: 10, 11, 12, 13, 50, 51, 52, 53, 62, 63, 64, 65, 66, 67, 68, 69  
>Arduino Leonardo these IO can set as RX pin: 8, 9, 10, 11, 14, 15, 16  
  
WiFi:
```
#define BLINKER_WIFI  
#include <Blinker.h>  
  
void setup() {  
    Blinker.begin(ssid, pswd);  
}
```  
  
MQTT:
```
#define BLINKER_MQTT  
#include <Blinker.h>  
  
void setup() {  
    Blinker.begin(auth, ssid, pswd);  
}
```
> MQTT support hardware: WiFiduino, WiFiduino32, ESP8266, ESP32  

**begin()** is basically doing these steps:  
1.Configure hardware  
2.Wait for connection app  

## Connection management
### Blinker.connect()
This function will try onnecting to app.  
Return true when connected, return false if timeout reached.  
Default timeout is 10 seconds.
```
bool result = Blinker.connect();  
  

uint32_t timeout = 30000;//ms  
bool result = Blinker.connect(timeout);
```
### Blinker.disconnect()
Disconnect **Blinker** connection
```
Blinker.disconnect();
```
### Blinker.connected()
Get the status of **Blinker** connection
```
bool result = Blinker.connected();
```
### Blinker.run()
This function should be called frequently to process incoming commands and perform of Blinker connection. It is usually called in void loop() {}
```
void loop() {
    Blinker.run();
}
```
## Data management
### Blinker.available()
Return true when data already arrived and stored in the receive buffer
```
bool result = Blinker.available();
```
### Blinker.readString()
This function to reads characters from Blinker into a string.
```
String data = Blinker.readString();
```
`*max read data bytes is 256bytes`
### Blinker.print()
Prints data to Blinker app
```
Blinker.print(data);
```
Prints a Json data to Blinkrt app, eg: {"temp":30.2}
```
Blinker.print("temp", 30.2);
```  
Prints a Json data with unit to Blinkrt app, eg: {"temp":"30.2 °C"}
```
Blinker.print("temp", 30.2, "°C");
```
>Json data can display in the Blinker TEXT widget  

`*max send data bytes is 128bytes`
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
Blinker.print("Hello","Blinker");
Blinker.print("start","end");
Blinker.print("number",123);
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
### Blinker.wInit()
Init widget, **Button** **Slider** **Toggle** and **RGB** widget recommended to initialize before use.
```
Blinker.wInit("ButtonName", W_BUTTON);  
Blinker.wInit("SliderName", W_SLIDER);  
Blinker.wInit("ToggleName", W_TOGGLE);  
Blinker.wInit("ToggleName", W_RGB);//keyName, type  
```
>type:  
>W_BUTTON Button  
>W_SLIDER Slider  
>W_TOGGLE toggle  
>W_RGB RGB palette  
>The number is limit to 16 per widgets.

### Blinker.button() 
Device receives an update of **Button** state from app, return true when **Pressed**, return false when **Released**.
```
bool result = Blinker.button("Button1");
```  
### Blinker.slider()
Return the latest update of **Slider** value from app
```
uint8_t result = Blinker.slider("Slider1");
```
### Blinker.toggle() 
Device receives an update of **Toggle** state from app, return true when **ON**, return false when **OFF**.
```
bool result = Blinker.toggle("ToggleKey1");
```
### Blinker.joystick()
Return the latest update of **Joystick** value from app
```
uint8_t result_X = Blinker.joystick(J_Xaxis);
uint8_t result_Y = Blinker.joystick(J_Yaxis);
```
### Blinker.ahrs()
Send **AHRS** attach commond to Blinker
```
Blinker.attachAhrs();
```
Return the latest update of **AHRS** value from app
```
int16_t result_Yaw = Blinker.ahrs(Yaw);
int16_t result_Roll = Blinker.ahrs(Roll);
int16_t result_Pitch = Blinker.ahrs(Pitch);
```
Send **AHRS** detach commond to Blinker
```
Blinker.detachAhrs();
```
### Blinker.gps()
<!-- Send **GPS** fresh commond to Blinker
```
Blinker.freshGPS();
``` -->
Return the latest update of **GPS** value from app
```
String result_LONG = Blinker.gps(LONG);  
String result_LAT = Blinker.gps(LAT);
```
> LONG for longitude  
> LAT for latitude  

### Blinker.rgb()
Return the latest update of **RGB** value from app
```
uint8_t result_R = Blinker.rgb("RGBKEY", R);  
uint8_t result_G = Blinker.rgb("RGBKEY", G);  
uint8_t result_B = Blinker.rgb("RGBKEY", B);
```
### Blinker.vibrate()
Send vibrate commond to Blinker, default vibration time is 500 milliseconds
```
Blinker.vibrate();
Blinker.vibrate(255);  
```
## NTP time  
> NTP now just support WiFi/MQTT  
### Blinker.setTimezone()  
Set time zone, eg: Beijing +8:00  
```
Blinker.setTimezone(8.0);
```
### Blinker.time()
Return ntp time
```
uint32 times = Blinker.time();
```
### Blinker.second()
Return time, seconds after the minute, successed: 0-59, failed: -1
```
int8_t sec = Blinker.second();
```
### Blinker.minute()
Return time, minutes after the hour, successed: 0-59, failed: -1
```
int8_t min = Blinker.minute();
```
### Blinker.hour()
Return time, hours since midnight, successed: 0-23, failed: -1
```
int8_t hour = Blinker.hour();
```
### Blinker.wday()
Return time, days since Sunday, successed: 0-6, failed: -1
```
int8_t wday = Blinker.wday();
```
### Blinker.mday()
Return time, day of the month, successed: 1-31, failed: -1
```
int8_t mday = Blinker.mday();
```
### Blinker.yday()
Return time, days since January 1, successed: 1-366, failed: -1
```
int16_t yday = Blinker.yday();
```
### Blinker.month()
Return time, months since January, successed: 1-12, failed: -1
```
int8_t month = Blinker.month();
```
### Blinker.year()
Return time, which year is now, successed: 201x, failed: -1
```
int16_t year = Blinker.year();
```
## Delay
### Blinker.delay()
This function can process incoming commands and perform of Blinker connection when delay
```
Blinker.delay(500);
```  
## Debug
To enable debug prints on the Serial, add this on the top of your sketch:
```
#define BLINKER_PRINTER Serial
```
Init & enable Serial in `void setup()` :
```
Serial.begin(115200);
```
You can also use spare HardWareSerial or SoftWareSerial for debug output (you will need an adapter to connect to it with your PC).  
  
If you want debug output all detail :
```
#define BLINKER_PRINTER Serial
#define BLINKER_DEBUG_ALL  //add this behind
```
## SMS
MQTT device can send a SMS to device owner phone with **Blinker.sms()** .
```
Blinker.sms("Hello blinker! Button pressed!");
```
>waring: limit is 10 text/day/owner, 20 word/text  
>At present, DIY users can only send messages to thier own phone.  
  
Will add functions. The paid users can set up 10 phone number on the app, user can send a message to one of them.
```
char phone[] = "18712345678";
Blinker.sms("Hello blinker! Button pressed!", phone);
```

>**Warning**  
>- 禁止发送互联网金融相关的所有内容，包括验证码、系统通知和营销推广短信  
>- 系统通知类短信不支持营销内容  
>- 禁止发送涉及：色情、赌博、毒品、党政、维权、众筹、慈善募捐、宗教、迷信、股票、移民、面试招聘、博彩、贷款、催款、信用卡提额、投资理财、中奖、抽奖、一元夺宝、一元秒杀、A货、整形、烟酒、交友、暴力、恐吓、皮草、返利、代开发票、代理注册、代办证件、加群、加QQ或者加微信、贩卖个人信息、运营商策反、流量营销等信息的短信  
>- 营销推广短信除上述禁止内容外，另不支持：保险、房地产、教育、培训、游戏、美容、医疗、会所、酒吧、足浴、助考、商标注册、装修、建材、家私、会展、车展、房展等信息的短信  
>- 如出现违法违规或者损害到相关他人权益的,平台将保留最终追究的权利！请各会员严格遵守规范要求，加强自身业务安全，健康发送短信  


## LOG
After enabled debug, you can use **BLINKER_LOG()** to debug output:
```
BLINKER_LOG1("detail message 1");  
BLINKER_LOG2("detail message 1", " 2");  
BLINKER_LOG3("detail message 1", " 2", " 3");  
BLINKER_LOG4("detail message 1", " 2", " 3", " 4");  
BLINKER_LOG5("detail message 1", " 2", " 3", " 4", " 5");  
BLINKER_LOG6("detail message 1", " 2", " 3", " 4", " 5", " 6");  
```
  
# Thanks
[WebSockets](https://github.com/Links2004/arduinoWebSockets) - for Blinker to build up a websocket server  
[Adafruit_MQTT_Library](https://github.com/adafruit/Adafruit_MQTT_Library) - for Blinker to build up a mqtt client  
  
