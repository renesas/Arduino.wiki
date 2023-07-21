Welcome to the Arduino wiki!
* Following contents include English only.
    * 日本語ページはこちら: [[ホーム]]
* Information on Arduino systems that run on a variety of RL78 family boards is collected here.
* [Arduino](https://www.arduino.cc/) system comprises “Arduino board” hardware and “Arduino IDE” software.
  * Reference: https://www.arduino.cc/en/Guide/Introduction
----
# Topics
* Jul 21, 2023 RL78/G23 Arduino library v.2.1.0 has been released.
* Jun 23, 2023 RL78/G16 Arduino library v.1.0.0 has been released.
* Jun 23, 2023 Updated tutorial video.

# List of Supported Boards
* The table below shows the Fast Prototyping Boards that are compatible with the Arduino IDE.
* Depending on the Fast Prototyping Board, it may be necessary to set "Additional boards manager URL".
* Please refer to the quick start guide for each board for how to set the "Additional boards manager URL".

| Board | IDE 2.0.4 or later | IDE 1.8.19 |Additional boards manager URL |
|-------|-----------|------------|------------|
|[RL78/G23-64p Fast Prototyping Board](List-of-Supported-Boards)| Library v2.0.0 or later | Library v2.0.0 or later |-|
|[RL78/G22 Fast Prototyping Board](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards#rl78g22-fast-prototyping-board)| Library v2.0.0 or later | Library v2.0.0 or later |-|
[RL78/G16 Fast Prototyping Board](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards#rl78g16-fast-prototyping-board)| Library v1.0.0 or later | Library v1.0.0 or later |[RL78/G16 boards manager URL](https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_renesas_rl78g16_fpb_index.json)|
[RL78/G15 Fast Prototyping Board](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards#rl78g15-fast-prototyping-board)| - | Library v1.0.0 or later |[RL78/G15 boards manager URL](https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_index_rl78g15_fpb_p20_bundled.json)|

Note: Please use Arduino IDE 1.8.19 when using the RL78/G15 Fast Prototyping Board.
# Quick Start Guide
* A [Quick Start Guide](Quick-Start-Guide) has been prepared to enable users to start trying out an Arduino system running on the supported board right away.
* Using the Quick Start Guide for reference, you can start coding for the Arduino environment and run a sample program that flashes LEDs at fixed intervals right away after obtaining the board.

# Sample sketche
* Renesas provides [sample sketches](sample-sketches) of each FPB.
* For sample sketches, we publish sketches with specific sensors.

# Tutorial Video
* [Renesas web site](https://www.renesas.com/us/en/video/rl78-arduino-quick-start-guide-rl78-arduino-arduino-ide-2-quick-start-guide)
* [YouTube](https://jpn01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DSbG8hqs5DEg&data=05%7C01%7Cmikiya.kobayashi.df%40renesas.com%7Cbc516e577c1d485f1afd08db04023670%7C53d82571da1947e49cb4625a166a4a2a%7C0%7C0%7C638108179769569758%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=5qRTcpthu3f0E7lbyAIl3jw6%2BOK%2FWNTGDZO9Sfq3Ze4%3D&reserved=0)

# API List
* The Arduino library includes code for controlling the IIC bus, A/D converter functionality, etc., and using the Arduino IDE you can easily add code referencing the APIs in the[API List](API List)in order to make use of the MCU’s peripheral functions.
* For example, it is a simple matter to implement extensions such as adding a sensor module to the IIC bus of the RL78/G23-64p Fast Prototyping Board in order to read sensor data. 
* In the Arduino source code Arduino pin numbers are used to specify which pins on the board are used.
  * The available Arduino pin numbers differ depending on the board, so refer to “Arduino pin list” under the [Supported Boards](List-of-Supported-Boards) item when creating Arduino sketches.
* The API List will be expanded further moving forward.

# Detailed Internal Debugging of the Arduino Library
* You can use e2 studio to carry out detailed internal debugging of the Arduino library.
  * Refer to the following for instructions on how to proceed.
    * [Under construction.]

# Notes
* Please refer to this page for [Notes](Notes) when trying out the RL78 Arduino environment.