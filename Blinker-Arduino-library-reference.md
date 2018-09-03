# blinker-library
Blinker library for embedded hardware. Works with Arduino, ESP8266, ESP32.  

# What's Blinker
[Blinker](https://blinker.app/) is a platform with iOS and Android apps to control embedded hardware like Arduino. You can easily build graphic interfaces for all your projects by simply dragging and dropping widgets.  
  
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
<!-- >Json data can display in the Blinker TEXT widget     -->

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

## heartbeat
The app periodically sends a heartbeat packet to the device, and the device returns the current state of the device after receiving the heartbeat packet.
If the user has a custom state that needs to be returned when the heartbeat packet is received, the following function can be called:  
**Blinker.attachHeartbeat()**  
Callback function returned by user-defined state:
```
void heartbeat()
{
    if (switch_state) BUILTIN_SWITCH.print("on");
    else BUILTIN_SWITCH.print("off");
}
```
Registration callback function:
```
Blinker.attachHeartbeat(heartbeat);
```

## App Widgets
### BlinkerButton
The button components can be set in the app. Button/Switch/Custom Three modes:  
- **button** mode support Tap / long press / release (tap / pre / pup) three actions  
- **Switch** mode support on/off Two actions  
- **Custom** mode support Custom command Send  

**Function**:  
- attach()  
    *BlinkerButton.attach()*  
    Registration callback function of this button, which is called when the instruction is received.  
- icon()  
    *BlinkerButton.icon()*  
    Set the icon of the button displayed in the app, [icon list and icon name] (https://fontawesome.com/)  
- color()  
    *BlinkerButton.color()*  
    Set the color of the button displayed in the app, [HTML Color Table] (http://www.w3school.com.cn/tags/html_ref_colornames.asp)  
- text()  
    *BlinkerButton.text()*  
    Set the name or description displayed in the button  
    *BlinkerButton.text(text1)*  
    Descriptive text  
    *BlinkerButton.text(text1, text2)*  
    Two paragraph descriptions  
- print()  
    *BlinkerButton.print()*  
    Send the current state of the button (usually used in the feedback state of the switch mode), and send the above settings to the APP    

Initialize, create object  
```arduino
#define BUTTON_1 "ButtonKey"

BlinkerButton Button1(BUTTON_1);
```
Callback function for handling **button** received data  
```arduino
Void button1_callback(const String & state)
{
     digitalWrite(LED_BUILTIN, !digitalRead(LED_BUILTIN));
     BLINKER_LOG2("get button state: ", state);

     Button1.icon("icon_1");
     Button1.color("#FFFFFF");
     Button1.text("Your button name or describe");
     Button1.print("on");
}
```

Register callback function in **setup()**
```arduino
Button1.attach(button1_callback);
```  

> In the callback function, the value of **state** is:  
> - **button**: "tap" (tap); "pre" (long press); "pup" (release)  
> - **Switch** : "on" (open); "off" (off)  
> - **Custom ** : User-set value  
>  
> * You can also register a callback function when creating an object:  
>> BlinkerButton Button1(BUTTON_1, button1_callback);  

### BlinkerRGB  
RGB widget for reading/setting RGB and brightness values   

**Function**:  
- attach()   
    *BlinkerRGB.attach()*  
    Set the callback function of the RGB widget, which will be called when the instruction is received.  
- brightness()  
    *BlinkerRGB.brightness()*  
    Set the brightness value of the RGB widget  
- print()  
    *BlinkerRGB.print()*  
    Send the RGB value and brightness value required by the user to the APP  
    *BlinkerRGB.print(R, G, B)*  
    Send RGB and the brightness value of the previous setting  
    *BlinkerRGB.print(R, G, B, Brightness)*  
    Send RGB and brightness values  

Initialize, create object
```arduino
#define RGB_1 "RGBKey"

BlinkerRGB RGB1 (RGB_1);
```
Callback function for handling **RGB** received data
```arduino
Void rgb1_callback(uint8_t r_value, uint8_t g_value,
                    Uint8_t b_value, uint8_t bright_value)
{
    digitalWrite(LED_BUILTIN, !digitalRead(LED_BUILTIN));
    BLINKER_LOG2("R value: ", r_value);
    BLINKER_LOG2("G value: ", g_value);
    BLINKER_LOG2("B value: ", b_value);
    BLINKER_LOG2("Rrightness value: ", bright_value);
}
```

Register callback function in **setup()**
```arduino
RGB1.attach(rgb1_callback);
```
> * You can also register a callback function when creating an object:  
>> BlinkerRGB RGB1 (RGB_1, rgb1_callback);  

### BlinkerSlider
Slider assembly for reading/setting sliders

**Function**:
- attach()  
     *BlinkerSlider.attach()*  
     Set the callback function of the slider widget, which will be called when the instruction is received.  
- color()  
     *BlinkerSlider.color()*  
     Set the color of the slider assembly  
- print()  
     *BlinkerSlider.print()*  
     Send the user's required slider value and the color to the APP  

Initialize, create object
```arduino
#define Slider_1 "SliderKey"

BlinkerSlider Slider1(Slider_1);
```
Callback function for handling **RGB** received data
```arduino
Void slider1_callback(int32_t value)
{
     digitalWrite(LED_BUILTIN, !digitalRead(LED_BUILTIN));
     BLINKER_LOG2("get slider value: ", value);
}
```

Register callback function in **setup()**
```arduino
Slider1.attach(slider1_callback);
```  
> * You can also register a callback function when creating an object:  
>> Slider1(Slider_1, slider1_callback);  

### BlinkerNumber
nubmer widget, used to send data to APP, display digital data

**Function**:
- icon()  
     *BlinkerNumber.icon()*  
     Set the icon displayed in the nubmer widget, [see icon list and corresponding icon name] (https://fontawesome.com/)  
- color()  
     *BlinkerNumber.color()*  
     Set the color of the nubmer widget, [HTML color table] (http://www.w3school.com.cn/tags/html_ref_colornames.asp)  
- unit()  
     *BlinkerNumber.unit()*  
     Set the unit of the numeric value displayed in the nubmer widget  
- print()  
     *BlinkerNumber.print()*  
     Send the current value of the nubmer widget and send the above settings to the APP   

Initialize, create object
```arduino
#define NUM_1 "NUMKey"

BlinkerNumber NUM1(NUM_1);
```

### BlinkerText
Text widget, used to send data to APP, display text data  

**Function**:  
- print()  
     *BlinkerText.print()*  
     Send text to APP  
     *BlinkerText.print(text1)*  
     Send a paragraph of text  
     *BlinkerText.print(text1, text2)*  
     Send two paragraphs of text  

Initialize, create object
```arduino
#define TEXTE_1 "TextKey"

BlinkerText Text1(TEXTE_1);
```

### BlinkerJoystick
Joystick widget, reading data from the joystick X Y axis  

**Function**:  
- attach()  
     *BlinkerJoystick.attach()*  
     Set the callback function of the Joystick widget, which will be called when the instruction is received.  

Initialize, create object
```arduino
#define JOY_1 "JOYKey"

BlinkerJoystick JOY1(JOY_1);
```

Callback function for handling **BlinkerJoystick** received data
```arduino
Void joystick1_callback(uint8_t xAxis, uint8_t yAxis)
{
     BLINKER_LOG2("Joystick1 X axis: ", xAxis);
     BLINKER_LOG2("Joystick1 Y axis: ", yAxis);
}
```

Register callback function in **setup()**
```arduino
JOY1.attach(joystick1_callback);
```
> * You can also register a callback function when creating an object:  
>> BlinkerJoystick JOY1(JOY_1, joystick1_callback);  

### BUILTIN_SWITCH
Switch widget, read/set the state of the default switch  

**Function**:  
- attach()  
     *BUILTIN_SWITCH.attach()*  
     Set the callback function of the Switch widget, which will be called when the instruction is received.  
- print()  
     *BUILTIN_SWITCH.print()*  
     Send the current state of the Switch widget(used mostly for feedback switch status) to APP  

Callback function for handling **BUILTIN_SWITCH** received data
```arduino
Void switch_callback(const String & state)
{
     digitalWrite(LED_BUILTIN, !digitalRead(LED_BUILTIN));
     BLINKER_LOG2("get switch state: ", state);

     BUILTIN_SWITCH.print("on");
}
```

Register callback function in **setup()**
```arduino
BUILTIN_SWITCH.attach(switch_callback);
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

## Bridge
**Bridge** can be used for **MQTT** Device-to-Device communication(no app control).
### Blinker.bridge()
Fill in the **authKey** that requires the **Bridge** bridged communication device to establish the bridge function. If the bridge succeeds, it will return true. If the bridge fails, it will return false.
```
char bridgeKey[] = "Your MQTT Secret Key of bridge to device";

bool state = Blinker.bridge(bridgeKey);
```
> The device that establishes bridge communication must belong to the same user's device, and one Diy device can establish bridge communication with up to 4 Diy devices.  

### Blinker.bridgeAvailable()
Check if there is any data received from the bridge device
```
char bridgeKey[] = "Your MQTT Secret Key of bridge to device";

bool result = Blinker.bridgeAvailable(bridgeKey);
```
### Blinker.bridgeRead()
This function to reads characters from Blinker into a string.
```
char bridgeKey[] = "Your MQTT Secret Key of bridge to device";

String data = Blinker.bridgeRead(bridgeKey);
```
`*max read data bytes is 256bytes`
### Blinker.bridgePrint()
<!-- 发送数据
```
Blinker.print(data);
``` -->
Prints a Json data to Blinkrt app, eg: {text1:data}
```
char bridgeKey[] = "Your MQTT Secret Key of bridge to device";

Blinker.bridgePrint(bridgeKey, text1, data);
```  
Prints a Json data with unit to Blinkrt app, eg: {"temp":"30.2 °C"}
```
char bridgeKey[] = "Your MQTT Secret Key of bridge to device";

Blinker.bridgePrint(bridgeKey, "temp", 30.2, "°C");
```
<!-- >发送的Json数据可以在 Blinker APP 的 TEXT 组件中显示   -->

```
*max send data bytes is 128bytes  
*when use MQTT, bridgePrint interval need more than 1min  
例:  
Blinker.bridgePrint(bridgeKey, "hello");  
Blinker.delay(60000);  
Blinker.bridgePrint(bridgeKey, "world);  
```  

### Blinker.bridgeBeginFormat()&&Blinker.bridgeEndFormat()
when use beginFormat , each data you print will format as Json data and save in send buffer. The buffer will send when use endFormat.
```
Blinker.bridgeBeginFormat();  
Blinker.bridgePrint(bridgeKey, "Hello","Blinker");
Blinker.bridgePrint(bridgeKey,"start","end");
Blinker.bridgePrint(bridgeKey, "number",123);
Blinker.bridgeEndFormat();
```
>when endFormat, will send Json data: {"Hello":"Blinker","start":"end","number":123}  
>*When accessing in MQTT mode, it is recommended to use beginFormat/endFormat for data transmission except for 1 min interval.  

## Cloud
### Blinker.cloudUpdate()
Upload configuration information to the cloud
```
Blinker.cloudUpdate("Hello blinker!");
```
> max upload data bytes is 256 bytes  

### Blinker.cloudGet()
Get the configuration information of the cloud
```
String cloud_data = Blinker.cloudGet();

BLINKER_LOG2("Blinker.cloudGet(): ", cloud_data);
```
## SMS
WiFi/MQTT device can send a SMS to device owner phone with **Blinker.sms()** .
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

## Weather
WiFi/MQTT device can use **Blinker.weather()** inquire the weather.
```
String weather_default = Blinker.weather();//By default, inquire the weather where the device IP is located

String weather_chengdu = Blinker.weather("chengdu");//Inquire the current weather conditions in Chengdu

String weather_beijing = Blinker.weather("beijing");//Inquire the current weather conditions in Beijing
```

```
String location = "chengdu";//The incoming parameter is the corresponding city pinyin / English
String weather = Blinker.weather(location);
```
**Return information in the field and information description**

| Parameters | Description | Examples |
| - | - | - |
| fl | Somatosensory temperature, default unit: Celsius | 23 |
| tmp | Temperature, default unit: Celsius | 21 |
| cond_code | Live Weather Status Code | 100 |
| cond_txt | Live Weather Description | Clear |
| Wind_deg | Wind Direction 360 | 305 |
| Wind_dir | Wind Direction | Northwest |
| wind_sc | Wind Power | 3 |
| Wind_spd | Wind speed, km/h | 15 |
| hum | Relative Humidity | 40 |
| Pcpn | Precipitation | 0 |
| vis | Live Weather Status Code | 100 |
| cloud | Cloudiness | 23 |

**Weather code comparison table**

| Parameters | Chinese | English |
| - | - | - | 
| 100 | 晴 | Sunny/Clear | 
| 101 | 多云 | Cloudy | 
| 102 | 少云 | Few Clouds |
| 103 | 晴间多云 | Partly Cloudy |
| 104 | 阴 | Overcast |
| 200 | 有风 | Windy |
| 201 | 平静 | Calm |
| 202 | 微风 | Light Breeze 
| 203 | 和风 | Moderate/Gentle Breeze |
| 204 | 清风 | Fresh Breeze |
| 205 | 强风/劲风 | Strong Breeze |
| 206 | 疾风 | High Wind, Near Gale |
| 207 | 大风 | Gale |
| 208 | 烈风 | Strong Gale |
| 209 | 风暴 | Storm |
| 210 | 狂爆风 | Violent Storm |
| 211 | 飓风 | Hurricane |
| 212 | 龙卷风 | Tornado |
| 213 | 热带风暴 | Tropical Storm |
| 300 | 阵雨 | Shower Rain |
| 301 | 强阵雨 | Heavy Shower Rain |
| 302 | 雷阵雨 | Thundershower |
| 303 | 强雷阵雨 | Heavy Thunderstorm |
| 304 | 雷阵雨伴有冰雹 | Thundershower with hail |
| 305 | 小雨 | Light Rain |
| 306 | 中雨 | Moderate Rain |
| 307 | 大雨 | Heavy Rain |
| 308 | 极端降雨 | Extreme Rain |
| 309 | 毛毛雨/细雨 | Drizzle Rain |
| 310 | 暴雨 | Storm |
| 311 | 大暴雨 | Heavy Storm |
| 312 | 特大暴雨 | Severe Storm |
| 313 | 冻雨 | Freezing Rain |
| 314 | 小到中雨 | Light to moderate rain |
| 315 | 中到大雨 | Moderate to heavy rain |
| 316 | 大到暴雨 | Heavy rain to storm |
| 317 | 暴雨到大暴雨 | Storm to heavy storm |
| 318 | 大暴雨到特大暴雨 | Heavy to severe storm |
| 399 | 雨 | Rain |
| 400 | 小雪 | Light Snow |
| 401 | 中雪 | Moderate Snow |
| 402 | 大雪 | Heavy Snow |
| 403 | 暴雪 | Snowstorm |
| 404 | 雨夹雪 | Sleet |
| 405 | 雨雪天气 | Rain And Snow |
| 406 | 阵雨夹雪 | Shower Snow |
| 407 | 阵雪 | Snow Flurry |
| 408 | 小到中雪 | Light to moderate snow |
| 409 | 中到大雪 | Moderate to heavy snow |
| 410 | 大到暴雪 | Heavy snow to snowstorm |
| 499 | 雪 | Snow |
| 500 | 薄雾 | Mist |
| 501 | 雾 | Foggy |
| 502 | 霾 | Haze |
| 503 | 扬沙 | Sand |
| 504 | 浮尘 | Dust |
| 507 | 沙尘暴 | Duststorm |
| 508 | 强沙尘暴 | Sandstorm |
| 509 | 浓雾 | Dense fog |
| 510 | 强浓雾 | Strong fog |
| 511 | 中度霾 | Moderate haze |
| 512 | 重度霾 | Heavy haze |
| 513 | 严重霾 | Severe haze |
| 514 | 大雾 | Heavy fog |
| 515 | 特强浓雾 | Extra heavy fog |
| 900 | 热 | Hot |
| 901 | 冷 | Cold |
| 999 | 未知 | Unknown |

## AQI查询
WiFi/MQTT device can use **Blinker.aqi()** inquire the AQI.
```
String aqi_default = Blinker.aqi();//By default, inquire the air quality situation where the device IP is located

String aqi_chengdu = Blinker.aqi("chengdu");//Check the current air quality situation in Chengdu

String aqi_beijing = Blinker.aqi("beijing");//Check the current air quality situation in Beijing
```

```
String location = "chengdu";//The incoming parameter is the corresponding city pinyin / English
String aqi = Blinker.aqi(location);
```
**Return information in the field and information description**

| Parameters | Description | Examples |
| - | - | - |
|pub_time | Data release time, format yyyy-MM-dd HH:mm | 2017-03-20 12:30 |
| aqi | Air Quality Index, [Relationship between AQI and PM25] (https://en.wikipedia.org/wiki/Air_quality_index) | 74 |
Main | Major Contaminants | pm25 |
Qlty | Air quality, value range: excellent, good, mild pollution, moderate pollution, heavy pollution, serious pollution, [View calculation method] (https://en.wikipedia.org/wiki/Air_quality_index) | |
| pm10 | pm10 | 78 |
| pm25 | pm25 | 66 |
| no2 | nitrogen dioxide | 40 |
| so2 | sulfur dioxide | 30 |
| co | carbon monoxide | 15 |
| o3 | Ozone | 20 |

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
[ArduinoJson](https://github.com/bblanchon/ArduinoJson) - for Blinker to format Json data    
