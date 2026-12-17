# Fong315 · 峰哥

我做中文嵌入式教学工具。学单片机时，我喜欢把一个大问题拆到能在板子上看到结果的那一步。

I build Chinese-language tools for learning embedded systems. My projects pair guided troubleshooting with interactive ESP32 experiments.

### [STM32 汽车仪表盘实验课 · Digital Dashboard](https://github.com/Fong315/automotive-digital-dashboard)

从一帧 CAN 数据追到转速指针。可以先读接收函数，再对照发送端和 LVGL 界面，看看一个数值怎样变成一次刷新。

Explore 34 Keil projects for STM32F103. The [project inventory](https://github.com/Fong315/automotive-digital-dashboard/blob/main/PROJECTS.txt) lists dependencies omitted from the public edition.

### 在线工具 · Browser tools

无需安装，数据在浏览器本地处理。两个项目都采用 MIT 许可。

| 想解决的问题 | 在线使用 | 源码与测试 |
| --- | --- | --- |
| ESP32 已发布消息，为什么订阅规则匹配不上？ | [逐层检查 MQTT 主题](https://fong315.github.io/mqtt-topic-lab/) | [MQTT Topic Lab](https://github.com/Fong315/mqtt-topic-lab) |
| 温度有没有突变？哪几行采样丢了？ | [粘贴串口日志，绘图并导出 CSV](https://fong315.github.io/serial-log-plotter/) | [Serial Log Plotter](https://github.com/Fong315/serial-log-plotter) |

### [Embedded Skills · 单片机答疑助手](https://github.com/Fong315/fengge-embedded-skills)

有开发板，卡在某一步？告诉助手你的板型、代码和看到的现象。例如，串口显示 Wi-Fi 已连接，电脑端却收不到 MQTT 消息。让它一次给出一个检查步骤，等你反馈再继续。

I maintain the teaching guide, Python packaging scripts and validation checks for a portable agent skill, a WorkBuddy package and a standalone chat guide.

[安装指南](https://fong315.github.io/fengge-embedded-skills/installation.html) · [Examples](https://fong315.github.io/fengge-embedded-skills/examples.html) · [Contribute](https://github.com/Fong315/fengge-embedded-skills/blob/main/CONTRIBUTING.md)

### [Micro Lab · ESP32 交互实验室](https://fong315.github.io/esp32-micro-lab/)

还没有开发板？先在浏览器里转动 3D 模型，找到板载 LED，再试着跑通第一个点灯实验。

Explore an ESP32-S3 board and 21 simulated lessons in the browser, from LED control to camera projects.

[打开实验室](https://fong315.github.io/esp32-micro-lab/) · [Source code](https://github.com/Fong315/esp32-micro-lab)
