# 使用esp8266、esp32&MQTT接入（待写）
## 1.准备工作
### 硬件准备  
WiFiduino 或 esp8266、esp32开发板  
可淘宝搜索 WiFiduino 自行购买  
### 软件准备  
**Arduino IDE需安装好esp8266扩展**  
安装方法可见：https://www.arduino.cn/thread-75969-1-1.html  

**下载并安装blinker APP**  
[android版下载](https://github.com/blinker-iot/app-release)  
ios版审核中，很快上线，敬请期待  

## 2.在app中添加设备，获取Secret Key  
点击选择Arduino>Mqtt接入

选择要接入的服务商

复制申请到的Secret Key  
  
  
## 3.下载blinker Arduino库，并上传例程  
[点击下载](https://github.com/blinker-iot/blinker-library/archive/master.zip)
  
**Windows：**将下载好的blinker库解压到 **我的电脑>文档>Arduino>libraries** 文件夹中  
**Mac OS：**将下载好的blinker库解压到 **文稿>Arduino>libraries** 文件夹中  
打开Arduino IDE，通过 **文件>示例>Blinker>Blinker_Button>Button_WiFi** 打开例程Button_WiFi  
再程序中找到保存WiFi名称和密码的变量，填入你要连接的WiFi名和密码，如：  
```
char auth[] = "th1unahep3cl95lz01fxgu4x"; //上一步中在app中获取到的SecretKey
char ssid[] = "abcdefg"; //你的WiFi热点名称
char pswd[] = "123456789"; //你的WiFi密码
```
编译并下载程序到WiFiduino，打开串口调试器  
如果看到输出“Connected”和IP地址，说明WiFiduino已成功连接到WiFi  
  
 
## 恭喜！一切就绪  
在APP中点击刚才你添加的设备，即可进入控制界面，点点按钮就可以控制Arduino上的LED灯开关  
另一个按钮也点下试试，放心，你的手机不会爆炸~  
<br />
<br />
  
***
## 想制作与众不同的物联网设备？  
了解下 [自定义界面](https://github.com/blinker-iot/blinker-doc/wiki/自定义界面) 和 [blinker库](https://github.com/blinker-iot/blinker-library) 吧  