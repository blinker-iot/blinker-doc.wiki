# blinker-py
Blinker python library for hardware. Works with Raspberry Pi, Banana Pi, linux.  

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
* [python3.x](https://www.python.org/downloads/) 
* Install the [simple-websocket-server](https://github.com/dpallot/simple-websocket-server)  
`pip3 install git+https://github.com/dpallot/simple-websocket-server.git`  

* Install the [python-zeroconf](https://github.com/jstasiak/python-zeroconf)  
`pip3 install zeroconf`   

* Install the [paho.mqtt.python](https://github.com/eclipse/paho.mqtt.python)  
`pip3 install paho-mqtt`

* Install the [requests](https://github.com/requests/requests)  
`pip3 install requests`  
  
* Install the [bluez](http://www.bluez.org/) 5.49 or newer  
[Adafruit install-bluez-on-the-raspberry-pi](https://learn.adafruit.com/install-bluez-on-the-raspberry-pi/installation)  

* Install the [dbus-python](https://pypi.org/project/dbus-python/#description)  
`pip3 install dbus-python`  

* Install the [PyGobject](https://pygobject.readthedocs.io/en/latest/)  
`pip3 install pygobject`  

* Install the [blinker-py](https://github.com/blinker-iot/blinker-py)  
`pip3 install git+https://github.com/blinker-iot/blinker-py.git`  



  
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
from Blinker import * 
  
Blinker.setMode(BLINKER_BLE)
Blinker.begin()
```  

<!-- >SerialBLE Modules:  
>**Blinker.begin()** will config SoftWareSerial with default settings.  
>  
>Blinker.begin();// default settings digital pins 2(RX) 3(TX) and baudrate 9600 bps  
>Blinker.begin(4, 5);// config digital pins 4(RX) 5(TX) with default baudrate 9600 bps  
>Blinker.begin(4, 5, 115200);// config digital pins 4(RX) 5(TX) and baudrate 115200 bps   -->
  
WiFi:
```
from Blinker import *  
  
Blinker.setMode(BLINKER_WIFI)  
Blinker.begin()
```  
  
MQTT:
```
from Blinker import *  
  
Blinker.setMode(BLINKER_MQTT)  
Blinker.begin()
```

**begin()** is basically doing these steps:  
1.Configure hardware  
2.Wait for connection app  

## Connection management
### Blinker.connect()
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
```
### Blinker.connected()
Get the status of **Blinker** connection
```
result = Blinker.connected()
```  
### Blinker.run()
This function should be called frequently to process incoming commands and perform of Blinker connection. It is usually called in main
```
if __name__ == '__main__':  
    while True:  
        Blinker.run()
```
## Data management
### Blinker.available()
Return true when data already arrived and stored in the receive buffer
```
if Blinker.available():  
    print('data available')  
else:  
    print('none data')
```
### Blinker.readString()
This function to reads characters from Blinker into a string.
```
data = Blinker.readString()
```
`*max read data bytes is 256bytes`
### Blinker.print()
Prints data to Blinker app
```
Blinker.print(data)
```
Prints a Json data to Blinkrt app, eg: {"temp":30.2}
```
Blinker.print("temp", 30.2)
```  
Prints a Json data with unit to Blinkrt app, eg: {"temp":"30.2 °C"}
```
Blinker.print("temp", 30.2, "°C");
```
>Json data can display in the Blinker TEXT widget  

```
*max send data bytes is 128bytes  
*when use MQTT, print interval need more than 1s   
eg:  
Blinker.print("hello")  
Blinker.delay(1000)  
Blinker.print("world)  
```  

### Blinker.beginFormat() && Blinker.endFormat()
when use **beginFormat** , each data you **print** will format as Json data and save in send buffer. The buffer will send when use **endFormat**.
```
Blinker.beginFormat()  
Blinker.print("Hello","Blinker")
Blinker.print("start","end")
Blinker.print("number",123)
Blinker.endFormat()
```
>when endFormat, will send Json data {"Hello":"Blinker","start":"end","number":123}  


### Blinker.notify()
when use **notify** . Sending data begins with exclamation point, will send notification to app,  otherwise Json data will be sent to app.  

send notify
```
Blinker.notify("!notify")
```
send Json data, eg: {"notice":"notify"}
```
Blinker.notify("notify")
```  

## App Widgets
### Blinker.wInit()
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
>W_RGB    RGB  

### Blinker.button() 
Device receives an update of **Button** state from app, return true when **Pressed**, return false when **Released**.
```
if Blinker.button("Button1"):  
    print('Button pressed!')  
else:  
    print('Button released!')
```  
### Blinker.slider()
Return the latest update of **Slider** value from app
```
result = Blinker.slider("Slider1")
```
### Blinker.toggle() 
Device receives an update of **Toggle** state from app, return true when **ON**, return false when **OFF**.
```
if Blinker.toggle("Toggle1"):  
    print('Toggle1 on!')  
else:  
    print('Toggle1 off!')
```
### Blinker.joystick()
Return the latest update of **Joystick** value from app
```
result_X = Blinker.joystick(J_Xaxis)  
result_Y = Blinker.joystick(J_Yaxis)
```
### Blinker.ahrs()
Send **AHRS** attach commond to Blinker
```
Blinker.attachAhrs()
```
Return the latest update of **AHRS** value from app
```
result_Yaw = Blinker.ahrs(Yaw)  
result_Roll = Blinker.ahrs(Roll)  
result_Pitch = Blinker.ahrs(Pitch)
```
Send **AHRS** detach commond to Blinker
```
Blinker.detachAhrs()
```
### Blinker.gps()
Return the latest update of **GPS** value from app
```
result_LONG = Blinker.gps(LONG)  
result_LAT = Blinker.gps(LAT)
```
> LONG for longitude  
> LAT for latitude  

### Blinker.rgb()
Return the latest update of **RGB** value from app
```
result_R = Blinker.rgb("RGBKEY", R)  
result_G = Blinker.rgb("RGBKEY", G)  
result_B = Blinker.rgb("RGBKEY", B)
```
### Blinker.vibrate()
Send vibrate commond to Blinker, default vibration time is 500 milliseconds
```
Blinker.vibrate()  
Blinker.vibrate(255)
```
## NTP time  
> NTP now just support WiFi/MQTT  

### Blinker.time()
Return ntp time
```
times = Blinker.time()
```
### Blinker.second()
Return time, seconds after the minute, successed: 0-59
```
sec = Blinker.second()
```
### Blinker.minute()
Return time, minutes after the hour, successed: 0-59
```
min = Blinker.minute()
```
### Blinker.hour()
Return time, hours since midnight, successed: 0-23
```
hour = Blinker.hour()
```
### Blinker.wday()
Return time, days since Sunday, successed: 0-6
```
wday = Blinker.wday()
```
### Blinker.mday()
Return time, day of the month, successed: 1-31
```
mday = Blinker.mday()
```
### Blinker.yday()
Return time, days since January 1, successed: 1-366
```
yday = Blinker.yday()
```
### Blinker.month()
Return time, months since January, successed: 1-12
```
month = Blinker.month()
```
### Blinker.year()
Return time, which year is now, successed: 201x
```
year = Blinker.year()
```
## Delay
### Blinker.delay()
This function can process incoming commands and perform of Blinker connection when delay
```
Blinker.delay(500)
```  
## Debug
If you want debug output all detail :
```
from Blinker import *  

Blinker.setMode(BLINKER_WIFI)  
Blinker.debugLevel(BLINKER_DEBUG_ALL)  
Blinker.begin()
```
## SMS
MQTT device can send a SMS to device owner phone with **Blinker.sms()** .
```
Blinker.sms("Hello blinker!")
```
>waring: limit is 10 text/day/owner, 20 word/text  
>At present, DIY users can only send messages to thier own phone.  
  
Will add functions. The paid users can set up 10 phone number on the app, user can send a message to one of them.
```
phone = "18712345678"
Blinker.sms("Hello blinker!", phone)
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
BLINKER_LOG("detail message 1")  
BLINKER_LOG("detail message 1", " 2")  
```
  
# Thanks
[simple-websocket-server](https://github.com/dpallot/simple-websocket-server) - for Blinker to build up a websocket server  
[python-zeroconf](https://github.com/jstasiak/python-zeroconf) - for Blinker to build up a mDNS service  
[paho.mqtt.python](https://github.com/eclipse/paho.mqtt.python) - for Blinker to build up a MQTT Client  
[requests](https://github.com/requests/requests) - for Blinker to send a web request  
[bluez](http://www.bluez.org/)  
[dbus-python](https://pypi.org/project/dbus-python/#description)  
[PyGobject](https://pygobject.readthedocs.io/en/latest/)  - for Blinker to build up a BLE service  
