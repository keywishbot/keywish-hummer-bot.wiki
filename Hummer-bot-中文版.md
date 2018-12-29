# Hummer-bot
![hummer-bot.png](https://github.com/keywish/keywish-hummer-bot/raw/master/hummer-bot.png)
# 产品简介
   Hummer-Bot是一款多功能可编程智能小车，主控板采用Arduino UNO板，电机驱动采用L298N电机驱动模块。可自由安装舵机、超声波避障模块、红外避障模块、红外循迹模块等各种传感器模块，可自动循迹，避障，支持多种遥控方式:红外遥控、蓝牙APP、PS2手柄(可选)。配套完整的资料，包括程序源码、安装教程，使用说明和配套APP，把你带到机器人汽车世界。Hummer-Bot是电子爱好者、制造商和Arduino爱好者的最佳选择。
# 产品特点
* 3通道红外循迹模块，循迹准确</br>
* 2路红外避障模块</br>
* 前置舵机+超声避障模块，灵活避障</br>
* 可驱动4个直流电机，动力强劲</br>
* 2块可充电锂电池:1800mAh/3.7v，电池寿命更长</br>
* 实时电池电量检测</br>
* 支持红外遥控，</br>
* 支持蓝牙app控制，多模式自由切换</br>
* PS2手柄控制（可选)</br>
* 亚克力板车身，结实耐用。
# 元器件清单
![](http://m.qpic.cn/psb?/V12aIGgQ4GTykt/xvUMsJJtot6yj5P1DXTxY6jDoDqVZvqkQoEgKcwfZqk!/b/dFIBAAAAAAAA&bo=EAAQABAAEAADCSw!&rf=viewer_4)
[元器件清单视频演示在线播放](https://www.youtube.com/watch?v=xoyr-iGFl1g)  
![](http://m.qpic.cn/psb?/V12aIGgQ4GTykt/PurMQo7m1VY7n00wBUl8sZph5epame3YyISiMPBjN4A!/b/dDMBAAAAAAAA&bo=MQM1AzEDNQMDCSw!&rf=viewer_4)
# 技术规格
* 控制器：ATmega328
* 供电方式：2节3000mZh,7.4v可充电锂电池
* 工作电压：7.2v--8.4V
* 驱动方式：四轮驱动（TT直流减速电机）
* 尺寸：	
* 重量：
# 各部分功能介绍</br>
![](http://m.qpic.cn/psb?/V12aIGgQ4GTykt/xvUMsJJtot6yj5P1DXTxY6jDoDqVZvqkQoEgKcwfZqk!/b/dFIBAAAAAAAA&bo=EAAQABAAEAADCSw!&rf=viewer_4)[功能演示视频在线播放](https://www.youtube.com/watch?v=1qj2kNGm4S0)</br>
* 红外发射管：发射红外信号，用于障碍物探测等
* 红外接收管：接收红外发射管发射出的红外信号
* 寻迹传感器: 黑白色传感器, 用来识别黑白色小车跑道
* 超声波模块：发射超声波用于探测距离和避障
* 蓝牙模块：用于和手机APP通讯遥控小车
* 舵机：可以旋转180°和超声波模块进行结合，用于多方位测距和避障
* 电机：通过控制电机的不同动作，使小车前进后退或转弯
* 电池盒开关：开关小车电源
* 电源插口：给整个小车供电
# 控制器引脚说明
* 电机驱动电路部分  
  Arduino UNO R3的"D6"--L298N的"IN1"
  Arduino UNO R3的"D10"--L298N的"IN2"   
  Arduino UNO R3的"D5"--L298N的"IN3"  
  Arduino UNO R3的"D9"--L298N的"IN4"  
* 寻迹电路部分  
  Arduino UNO R3的"A0"--左边的寻迹传感器的"OUT"  
  Arduino UNO R3的"A1"--中间的寻迹传感器的"OUT"  
  Arduino UNO R3的"A2"--右边的寻迹传感器的"OUT"  
* 红外避障电路部分  
  Arduino UNO R3的"A3"--左边的红外避障传感器的"OUT"  
  Arduino UNO R3的"A4"--右边的红外避障传感器的"OUT"  
* 带舵机的超声避障电路部分  
  Arduino UNO R3的"D13"--舵机的信号线  
  Arduino UNO R3的"D2"--超声波传感器的"Trig"  
  Arduino UNO R3的"D3"--超声波传感器的"Echo"  
* 红外遥控电路部分  
  Arduino UNO R3的"D12"--红外接收头的"OUT"  
# 安装与使用
我们提供了详细的安装说明，以及各个模块的例程代码。  
![](http://m.qpic.cn/psb?/V12aIGgQ4GTykt/xvUMsJJtot6yj5P1DXTxY6jDoDqVZvqkQoEgKcwfZqk!/b/dFIBAAAAAAAA&bo=EAAQABAAEAADCSw!&rf=viewer_4)[安装演示视频在线播放](https://www.youtube.com/watch?v=fuo3Ugoi9Cs)  
![](http://a3.qpic.cn/psb?/V12aIGgQ4GTykt/39PvxeveTQecpZ16n756gf1jvSKYIbPIQAIlhhArcG8!/m/dFIBAAAAAAAAnull&bo=DAAOAAwADgADCSw!&rf=photolist&t=5)[点击下载使用说明](https://github.com/keywish/keywish-hummer-bot/raw/master/Hummer-Bot-instruction-manual.pdf)     
![](http://a2.qpic.cn/psb?/V12aIGgQ4GTykt/SrjkuEEEzCTEyHNZT1fGhUhjcyZPXaU4Nsg3drS2pcw!/m/dDEBAAAAAAAAnull&bo=EQATABEAEwADCSw!&rf=photolist&t=5)[点击下载蓝牙APK](https://github.com/keywish/keywish-hummer-bot/raw/master/keywish-robot.apk)  
![](http://a1.qpic.cn/psb?/V12aIGgQ4GTykt/f1lunKmArWI9bH9Y7pcb5pyYSV*7Oyjbar4TQgSjQA8!/m/dDABAAAAAAAAnull&bo=DgAKAA4ACgADCSw!&rf=photolist&t=5)[点击下载汇总资料](https://github.com/keywish/keywish-hummer-bot.git)   
下载方法如下图所示：  
![](https://github.com/keywish/keywish-hummer-bot/raw/master/Image.png)  
# 购买链接
[亚马逊平台购买](https://www.amazon.com/dp/B078WM15DK)  
[速卖通平台购买](https://www.aliexpress.com/item/Keywish-Smart-Car-Hummer-Bot-Controlled-By-App-For-Arduino-UNO-R3-Starter-Kit-With-Tutorial/32848379748.html?spm=2114.search0104.3.34.2e254236y5p1lx&ws_ab_test=searchweb0_0,searchweb201602_1_10152_10151_10065_10344_10068_10342_10325_10343_10546_10340_10548_10341_10084_10083_10618_10307_5711211_10313_10059_10534_100031_10103_10627_10626_10624_10623_10622_5722411_10621_10620_10811_5711311,searchweb201603_25,ppcSwitch_5&algo_expid=8cb714ad-b661-4c80-ad0b-0adf5bde678e-5&algo_pvid=8cb714ad-b661-4c80-ad0b-0adf5bde678e&priceBeautifyAB=0"悬停显示")

# 联系我们
  技术支持邮箱：abbott@keywish-robot.com     
  销售人员邮箱：cici@keywish-robot.com  