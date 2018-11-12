# Hummer-bot
![hummer-bot.png](https://github.com/keywish/keywish-hummer-bot/raw/master/hummer-bot.png)
# Introduction
Hummer-Bot is a multi-function car, it is based on the Arduino UNO R3 and the L298N motor drive module. You can freely install various sensor modules such as servo, ultrasonic, infrared obstacle avoidance, infrared tracking, etc. It can trace and avoid obstacles automatically, and it supports multiple remote control methods: infrared remote control, Bluetooth APP, PS2 handle (optional). And we will provide CD with the best tutorial including the programs and codes which bring you to the robot car world. It is the best choice for electronics enthusiasts, makers, and Arduino enthusiasts.
# Features
* 3-channel infrared tracking modules
* 2 sets of infrared obstacle avoidance modules
* ultrasonic obstacle avoidance with servo
* 2-channel DC motor drive
* Real-time battery power detection
* Infrared remote control
* Bluetooth app control
* PS2 handle control (optional)
# Component List  
![](http://m.qpic.cn/psb?/V12aIGgQ4GTykt/xvUMsJJtot6yj5P1DXTxY6jDoDqVZvqkQoEgKcwfZqk!/b/dFIBAAAAAAAA&bo=EAAQABAAEAADCSw!&rf=viewer_4)
[Component list video demo](https://www.youtube.com/watch?v=xoyr-iGFl1g)  
![](http://m.qpic.cn/psb?/V12aIGgQ4GTykt/EJ0VnBGFYMWsqWjl4jwtk2kRiN8x.zKnNWAr8tzKIF8!/b/dDcBAAAAAAAA&bo=LgM3Ay4DNwMDCSw!&rf=viewer_4) 
# Technical Specifications
* **Controller:** ATmega328
* **Power supply:** 2 rechargeable lithium batteries:3000mZh/7.4v
* **Workinging voltage:** 7.2v--8.4v
* **Drive mode:** Four-wheel drive (TT DC geared motor)
* **Size:**	
* **Weight:**
# Introduction of each part
![](http://m.qpic.cn/psb?/V12aIGgQ4GTykt/xvUMsJJtot6yj5P1DXTxY6jDoDqVZvqkQoEgKcwfZqk!/b/dFIBAAAAAAAA&bo=EAAQABAAEAADCSw!&rf=viewer_4)[Function video demo](https://www.youtube.com/watch?v=1qj2kNGm4S0)</br>
* **Infrared emission tube:** emits infrared signals for obstacle detection, etc.
* **Infrared receiving tube:** receiving infrared signal emitted by infrared transmitting tube
* **Tracking sensor:** black and white sensor, used to identify black and white trolley tracks
* **Ultrasonic module:** transmitting ultrasonic waves for detecting distance and obstacle avoidance
* **Bluetooth module:** used to communicate with mobile phone APP remote control robot car
* **Servo:** can be rotated 180° and combined with ultrasonic module for multi-directional ranging and obstacle avoidance
* **Motor:** make the car forward or backward by controlling the different actions of the motor
* **Battery box switch:** control car power supply
* **Power socket:** power the robot car
# Description of controller pin 
* Motor drive circuit   
  "D6" of Arduino UNO R3 -- "IN1" of L298N  
  "D10" of Arduino UNO R3 -- "IN2" of L298N   
  "D5" of Arduino UNO R3 -- "IN3" of L298N    
  "D9" of Arduino UNO R3 -- "IN4" of L298N   
* Tracking circuit  
  "A0" of Arduino UNO R3 -- "OUT" of left tracking sensor   
  "A1" of Arduino UNO R3 -- "OUT" of right middle sensor   
  "A2" of Arduino UNO R3 -- "OUT" of right tracking sensor  
* Infrared obstacle avoidance circuit   
  "A3" of Arduino UNO R3 -- "OUT" of left infrared obstacle avoidance sensor     
  "A4" of Arduino UNO R3 -- "OUT" of right infrared obstacle avoidance sensor     
* ultrasonic obstacle avoidance with servo circuit    
  "D13" of Arduino UNO R3 -- Servo signal line    
  "D2" of Arduino UNO R3 -- "Trig" of ultrasonic sensor    
  "D3" of Arduino UNO R3 -- "Echo" of ultrasonic sensor   
* Infrared remote control    
  "D12" of Arduino UNO R3 -- "OUT" of infrared receiver module  
# Installation and use
We provide detailed installation instructions and codes for each module.  
![](http://m.qpic.cn/psb?/V12aIGgQ4GTykt/xvUMsJJtot6yj5P1DXTxY6jDoDqVZvqkQoEgKcwfZqk!/b/dFIBAAAAAAAA&bo=EAAQABAAEAADCSw!&rf=viewer_4)[Assembly Video demo](https://www.youtube.com/watch?v=fuo3Ugoi9Cs)  
![](http://a3.qpic.cn/psb?/V12aIGgQ4GTykt/39PvxeveTQecpZ16n756gf1jvSKYIbPIQAIlhhArcG8!/m/dFIBAAAAAAAAnull&bo=DAAOAAwADgADCSw!&rf=photolist&t=5)[Download instruction manual](https://github.com/keywish/keywish-hummer-bot/raw/master/Hummer-Bot-instruction-manual.pdf)    
![](http://a2.qpic.cn/psb?/V12aIGgQ4GTykt/SrjkuEEEzCTEyHNZT1fGhUhjcyZPXaU4Nsg3drS2pcw!/m/dDEBAAAAAAAAnull&bo=EQATABEAEwADCSw!&rf=photolist&t=5)[Download Bluetooth APK](https://github.com/keywish/keywish-hummer-bot/raw/master/keywish-robot.apk)  
![](http://a1.qpic.cn/psb?/V12aIGgQ4GTykt/f1lunKmArWI9bH9Y7pcb5pyYSV*7Oyjbar4TQgSjQA8!/m/dDABAAAAAAAAnull&bo=DgAKAA4ACgADCSw!&rf=photolist&t=5)[Download summary information](https://github.com/keywish/keywish-hummer-bot.git)   
The download method is shown below：  
![](https://github.com/keywish/keywish-hummer-bot/raw/master/Image.png)  
# Buy Link
[Buy on Amazon](https://www.amazon.com/dp/B078WM15DK)  
[Buy on AliExpress](https://www.aliexpress.com/item/Keywish-Smart-Car-Hummer-Bot-Controlled-By-App-For-Arduino-UNO-R3-Starter-Kit-With-Tutorial/32848379748.html?spm=2114.search0104.3.34.2e254236y5p1lx&ws_ab_test=searchweb0_0,searchweb201602_1_10152_10151_10065_10344_10068_10342_10325_10343_10546_10340_10548_10341_10084_10083_10618_10307_5711211_10313_10059_10534_100031_10103_10627_10626_10624_10623_10622_5722411_10621_10620_10811_5711311,searchweb201603_25,ppcSwitch_5&algo_expid=8cb714ad-b661-4c80-ad0b-0adf5bde678e-5&algo_pvid=8cb714ad-b661-4c80-ad0b-0adf5bde678e&priceBeautifyAB=0"悬停显示")

# Please Contact Us
  Technical support email:：abbott@keywish-robot.com     
  Sales email：cici@keywish-robot.com  
