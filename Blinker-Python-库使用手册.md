# blinker-py
Blinker python library for hardware. Works with Raspberry Pi, Banana Pi, linux.  

# Blinker 是什么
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

  
# Blinker接口函数
## 设备配置
### Blinker.begin()
使用 **Blinker.begin()** 来配置 Blinker:
```
Blinker.begin(...)
```
根据你使用的连接方式选择不同的参数用于配置Blinker  
  

BLE:
```
from Blinker import *  
  
Blinker.setMode(BLINKER_BLE)  
Blinker.begin()
```  
  
<!-- >串口蓝牙模块:  
>**Blinker.begin()** 将使用默认设置配置 SoftWareSerial   
>  
>Blinker.begin();// 默认设置: 数字IO 2(RX) 3(TX), 波特率 9600 bps  
>Blinker.begin(4, 5);// 设置数字IO 4(RX) 5(TX), 默认波特率 9600 bps  
>Blinker.begin(4, 5, 115200);// 设置数字IO 4(RX) 5(TX) 及波特率 115200 bps   -->
  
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
<!-- > MQTT 支持的硬件: WiFiduino, WiFiduino32, ESP8266, ESP32   -->

**begin()** 主要完成以下配置:  
1.初始化硬件设置;  
2.连接网络并广播设备信息等待app连接;
## 连接管理
### Blinker.connect()
建立 **Blinker** 设备间连接并返回连接状态, 默认超时时间为10秒
```
result = Blinker.connect()  
  

timeout = 30000 # ms  
result = Blinker.connect(timeout)
```
### Blinker.disconnect()
断开 **Blinker** 设备间连接
```
Blinker.disconnect()
```
### Blinker.connected()
返回 **Blinker** 设备间连接状态
```
result = Blinker.connected()
```  
### Blinker.run()
此函数需要频繁调用以保持设备间连接及处理收到的数据, 建议放在 **main** 函数中
```
if __name__ == '__main__':  
    while True:  
        Blinker.run()
```
## 数据管理
### Blinker.available()
检测是否有接收到数据
```
if Blinker.available():  
    print('data available')  
else:  
    print('none data')
```
### Blinker.readString()
读取接收到的数据
```
data = Blinker.readString()
```
`*读取数据最大为 256 字节`
### Blinker.print()
发送数据
```
Blinker.print(data)
```
发送一个Json数据, 如 {text1:data}
```
Blinker.print(text1, data)
```  
发送一个带单位的Json数据, eg: {"temp":"30.2 °C"}
```
Blinker.print("temp", 30.2, "°C")
```
>发送的Json数据可以在 Blinker APP 的 TEXT 组件中显示  

```
*发送数据最大为 128 字节  
*MQTT方式接入时, print需间隔1s以上  
例:  
Blinker.print("hello")  
Blinker.delay(1000)  
Blinker.print("world)  
```  

### Blinker.beginFormat() && Blinker.endFormat()
当使用 **beginFormat** 时, **print** 发送出的数据都将以 Json 格式存入发送数据中。 这个发送数据将在使用 **endFormat** 时发送出去。
```
Blinker.beginFormat()  
Blinker.print("Hello","Blinker")
Blinker.print("start","end")
Blinker.print("number",123)
Blinker.endFormat()
```
>使用 endFormat 后, 发送的 Json 数据: {"Hello":"Blinker","start":"end","number":123}  

### Blinker.notify()
使用 **notify** 时, 发送数据以感叹号开始, 将会发送消息通知到app, 否则将会发送Json数据到app  

发送通知
```
Blinker.notify("!notify")
```
发送Json数据, 如 {"notice":"notify"}
```
Blinker.notify("notify")
```

## App Widgets
### Blinker.wInit()
组件初始化, 建议在使用前初始化 **Button** 、**Slider** 、 **Toggle** 及 **RGB**
```
Blinker.wInit("ButtonName", W_BUTTON)  
Blinker.wInit("SliderName", W_SLIDER)  
Blinker.wInit("ToggleName", W_TOGGLE)
Blinker.wInit("RGBName", W_RGB)//键词, 类型  
```
>类型:  
>W_BUTTON 按键  
>W_SLIDER 滑动条  
>W_TOGGLE 开关  
>W_RGB    RGB调色板  


### Blinker.button() 
读取开关/按键数据, 按下(Pressed)时返回true, 松开(Released)时返回false
```
if Blinker.button("Button1"):  
    print('Button pressed!')  
else:  
    print('Button released!')
```
### Blinker.slider()
读取滑动条数据
```
result = Blinker.slider("Slider1")
```
### Blinker.toggle() 
读取拨动开关数据, 打开(ON)时返回true, 关闭(OFF)时返回false
```
if Blinker.toggle("Toggle1"):  
    print('Toggle1 on!')  
else:  
    print('Toggle1 off!')
```
### Blinker.joystick()
读取摇杆数据
```
result_X = Blinker.joystick(J_Xaxis)  
result_Y = Blinker.joystick(J_Yaxis)
```
### Blinker.ahrs()
开启手机 **AHRS** 功能
```
Blinker.attachAhrs()
```
读取 **AHRS** 数据
```
result_Yaw = Blinker.ahrs(Yaw)  
result_Roll = Blinker.ahrs(Roll)  
result_Pitch = Blinker.ahrs(Pitch)
```
关闭手机 **AHRS** 功能
```
Blinker.dettachAhrs()
```
### Blinker.gps()
<!-- 刷新手机 **GPS** 功能
```
Blinker.freshAhrs();
``` -->
读取 **GPS** 数据
```
result_LONG = Blinker.gps(LONG)  
result_LAT = Blinker.gps(LAT)
```
> LONG 经度  
> LAT 维度  

### Blinker.rgb()
读取 **RGB** 数据
```
result_R = Blinker.rgb("RGBKEY", R)
result_G = Blinker.rgb("RGBKEY", G)
result_B = Blinker.rgb("RGBKEY", B)
```
### Blinker.vibrate()
发送手机振动指令, 震动时间, 单位ms 毫秒, 数值范围0-1000, 默认为500
```
Blinker.vibrate()
Blinker.vibrate(255)  
```
## NTP time  
> NTP 目前仅试用于WiFi/MQTT接入  

### Blinker.time()
获取当前ntp时间, 单位为秒(s)
```
times = Blinker.time()
```
### Blinker.second()
获取当前时间秒数, 单位为秒(s), 获取成功时值: 0-59
```
sec = Blinker.second()
```
### Blinker.minute()
获取当前时间分钟数, 单位为分(m), 获取成功时值: 0-59
```
min = Blinker.minute()
```
### Blinker.hour()
获取当前时间小时数, 单位为小时(h), 获取成功时值: 0-23
```
hour = Blinker.hour()
```
### Blinker.wday()
获取当前时间为当周的日期, 单位为天(d), 获取成功时值: 0-6(依次为周日/一/二/三/四/五/六)
```
wday = Blinker.wday()
```
### Blinker.mday()
获取当前时间为当月第几天, 单位为天(d), 获取成功时值: 1-31
```
mday = Blinker.mday()
```
### Blinker.yday()
获取当前时间为当年第几天, 单位为天(d), 获取成功时值: 1-366
```
yday = Blinker.yday()
```
### Blinker.month()
获取当前时间为当年第几月, 单位为月(mon), 获取成功时值: 1-12
```
month = Blinker.month()
```
### Blinker.year()
获取当前时间对应年, 单位为年(y), 获取成功时值: 201x
```
year = Blinker.year()
```
## 设备延时
### Blinker.delay()
延时函数, 在延时过程中仍保持设备间连接及数据接收处理
```
Blinker.delay(500)
```
>*为了连接设备成功, 需要延时时务必使用该函数;  
>使用此函数可以在延时期间连接设备及接收数据并处理数据, 延时完成后才能执行后面的程序;  
## Debug
如果你想调试输出更多细节信息 :
```
from Blinker import *

Blinker.setMode(BLINKER_WIFI)
Blinker.debugLevel(BLINKER_DEBUG_ALL)
Blinker.begin()
```
## SMS短信
设备通过MQTT接入时可以使用 **Blinker.sms()** 默认向该设备所属用户注册对应的手机发送一条短信.
```
Blinker.sms("Hello blinker!")
```
>注: 每个用户短信使用限制为 10条/天/人, 20字/条  
>目前diy用户只能向设备所属用户注册对应的手机发送短信  
  
后期将增加功能，付费用户可以在app端设置10个短信接收手机号, 对其中一个手机号发送一条信息
```
phone = "18712345678"
Blinker.sms("Hello blinker!", phone)
```
>**注意**  
>- 禁止发送互联网金融相关的所有内容，包括验证码、系统通知和营销推广短信  
>- 系统通知类短信不支持营销内容  
>- 禁止发送涉及：色情、赌博、毒品、党政、维权、众筹、慈善募捐、宗教、迷信、股票、移民、面试招聘、博彩、贷款、催款、信用卡提额、投资理财、中奖、抽奖、一元夺宝、一元秒杀、A货、整形、烟酒、交友、暴力、恐吓、皮草、返利、代开发票、代理注册、代办证件、加群、加QQ或者加微信、贩卖个人信息、运营商策反、流量营销等信息的短信  
>- 营销推广短信除上述禁止内容外，另不支持：保险、房地产、教育、培训、游戏、美容、医疗、会所、酒吧、足浴、助考、商标注册、装修、建材、家私、会展、车展、房展等信息的短信  
>- 如出现违法违规或者损害到相关他人权益的,平台将保留最终追究的权利！请各会员严格遵守规范要求，加强自身业务安全，健康发送短信
## LOG
开启调试输出 (Debug) 后可以使用 **BLINKER_LOG()** 打印输出调试信息:
```
BLINKER_LOG("detail message 1")  
BLINKER_LOG("detail message 1", " 2")    
```

# 感谢
[simple-websocket-server](https://github.com/dpallot/simple-websocket-server) - Blinker 用这个库建立了一个 websocket 服务器  
[python-zeroconf](https://github.com/jstasiak/python-zeroconf) - Blinker 用这个库建立了一个 mDNS 服务  
[paho.mqtt.python](https://github.com/eclipse/paho.mqtt.python) - Blinker 用这个库建立了一个 MQTT Client  
[requests](https://github.com/requests/requests) - Blinker 用这个库发送网络请求  
[bluez](http://www.bluez.org/)  
[dbus-python](https://pypi.org/project/dbus-python/#description)  
[PyGobject](https://pygobject.readthedocs.io/en/latest/)  - Blinker 用这些库建立BLE服务  

