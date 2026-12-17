# 峰哥 · Fong315

我做中文嵌入式教学。这里有三个系列的实验课、两个浏览器工具和一个单片机答疑助手。

I teach embedded systems in Chinese. Start with a simulated ESP32, or explore the 8051 and STM32 projects with your own board.

## 没有开发板？先让一盏灯闪起来

[![ESP32 模拟开发板与板载 LED 实验，点击进入](https://raw.githubusercontent.com/Fong315/esp32-micro-lab/main/preview.png)](https://fong315.github.io/esp32-micro-lab/#blink)

[点亮 LED](https://fong315.github.io/esp32-micro-lab/#blink) · [用按键控制它](https://fong315.github.io/esp32-micro-lab/#button) · [读取温湿度](https://fong315.github.io/esp32-micro-lab/#temperature) · [查看全部 21 节课](https://github.com/Fong315/esp32-micro-lab)

## 手上有板子？选一个实验

| 开发板 | 从这里开始 | 接下来可以做什么 |
| --- | --- | --- |
| [51 · 30 个 Keil 工程](https://github.com/Fong315/8051-mcu-lab) | [串口回环](https://github.com/Fong315/8051-mcu-lab/blob/main/6.4串口回环/main.c) | 读温湿度，用一个字节调节风扇档位 |
| [STM32 · 34 个 Keil 工程](https://github.com/Fong315/automotive-digital-dashboard) | [从 CAN 消息读出转速](https://github.com/Fong315/automotive-digital-dashboard/blob/main/36666666last/32Car_APP/BSP/Canif/can_handle.c) | 追踪转速值如何刷新到 LVGL 仪表盘 |

两个课程仓库保留了各阶段的工程。部分驱动、字库和启动文件需要在本地补入，具体步骤见各仓库 README。

## 实验卡住了？先检查一个现象

- **串口数据一直在滚动**。打开 [Serial Log Plotter](https://fong315.github.io/serial-log-plotter/)，点「51 智能家居」，切换湿度和温度曲线。[源码](https://github.com/Fong315/serial-log-plotter)
- **连上 Wi-Fi 却收不到消息**。在 [MQTT Topic Lab](https://fong315.github.io/mqtt-topic-lab/) 逐层比对订阅规则与发布主题。[源码](https://github.com/Fong315/mqtt-topic-lab)
- **不知道下一步查什么**。给[单片机答疑助手](https://github.com/Fong315/fengge-embedded-skills)提供板型、期望现象和脱敏日志，请它一次给出一个检查步骤。[安装指南](https://fong315.github.io/fengge-embedded-skills/installation.html)

欢迎在对应仓库提交 Issue。附上复现步骤、板型或浏览器版本和实际结果，记得删掉密码、令牌和个人信息。
