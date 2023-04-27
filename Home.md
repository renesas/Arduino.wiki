Welcome to the Arduino wiki!
* Following contents include English only.
    * 日本語ページはこちら: [[ホーム]]

----

# Welcome!
* [Arduino](https://www.arduino.cc/) system comprises “Arduino board” hardware and “Arduino IDE” software.
  * Reference: https://en.wikipedia.org/wiki/Arduino
* Information on Arduino systems that run on a variety of Renesas MCU boards is collected here.
* For example, the 「[RL78/G23](https://www.renesas.com/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus/rl78g23-new-generation-rl78-general-purpose-microcontrollers-further-refined-low-power-performance-and)」Series is the smallest and most energy efficient Renesas product on which Arduino will run.
* The「[RL78/G23-64p Fast Prototyping Board](https://www.renesas.com/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus/rtk7rlg230clg000bj-rl78g23-64p-fast-prototyping-board)」, mounted with the RL78/G23, is a moderately priced product with good global availability.
* Moving forward, the Arduino library will continue to be expanded to include a variety of Renesas MCU boards.

## Arduino official and compatible boards
* Arduino and Renesas has established partnership since June, 2022.
  * https://www.renesas.com/about/press-room/renesas-announces-investment-popular-open-source-company-arduino-access-huge-developer-community
* Renesas had developed Arduino compatible boards before this partnership establishment.
* This GitHub contetnts are for these compatible boards.
* Please refer to the table below that includes Arduino develops official boards.
  * The official Arduino first board that has Renesas MCU [RA6M5](https://www.renesas.com/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ra6m5-200mhz-arm-cortex-m33-trustzone-highest-integration-ethernet-and-can-fd) is Portenta C33.


| Product Name | MCU | product link | software link | purchase link | setup guide/datasheet |
|-----|-----|-----|-----|-----|-----|
| Portenta C33 | [RA6M5](https://www.renesas.com/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ra6m5-200mhz-arm-cortex-m33-trustzone-highest-integration-ethernet-and-can-fd) | [link](https://www.arduino.cc/pro/hardware-product-portenta-c33/) | [link](https://www.arduino.cc/en/software) | [link(now preparing)](https://store-usa.arduino.cc/pages/portenta-c33) | [link](https://docs.arduino.cc/hardware/portenta-c33) |

# List of Supported Boards
## [RL78/G23-64p Fast Prototyping Board](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards)
## [RL78/G15-20p Fast Prototyping Board](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards#rl78g15-20p-fast-prototyping-board)
## [RL78/G22-48p Fast Prototyping Board](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards#rl78g22-48p-fast-prototyping-board)

# Quick Start Guide
* A [Quick Start Guide](Quick-Start-Guide) has been prepared to enable users to start trying out an Arduino system running on the RL78/G23-64p Fast Prototyping Board right away.
* Using the Quick Start Guide for reference, you can start coding for the Arduino environment and run a sample program that flashes LEDs at fixed intervals right away after obtaining the board.
* The Quick Start Guide refers specifically to the RL78/G23-64p Fast Prototyping Board, but it can be used as a basis for running similar sample programs on other boards. 
* For how to specify the Board Manager file for each board, see [[Specifying the Board Manager File]] on the Supported Boards page.

# Sample sketche
* Renesas provides [sample sketches](sample-sketches) of each FPB.
* For sample sketches, we publish sketches with specific sensors.

# Tutorial Video
* [Renesas web site](https://www.renesas.com/us/en/video/rl78-arduino-quick-start-guide)
* [YouTube](https://jpn01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DSbG8hqs5DEg&data=05%7C01%7Cmikiya.kobayashi.df%40renesas.com%7Cbc516e577c1d485f1afd08db04023670%7C53d82571da1947e49cb4625a166a4a2a%7C0%7C0%7C638108179769569758%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=5qRTcpthu3f0E7lbyAIl3jw6%2BOK%2FWNTGDZO9Sfq3Ze4%3D&reserved=0)

# API List
* The Arduino library includes code for controlling the IIC bus, A/D converter functionality, etc., and using the Arduino IDE you can easily add code referencing the APIs in the[API List](API List)in order to make use of the MCU’s peripheral functions.
* For example, it is a simple matter to implement extensions such as adding a sensor module to the IIC bus of the RL78/G23-64p Fast Prototyping Board in order to read sensor data. 
* In the Arduino source code Arduino pin numbers are used to specify which pins on the board are used.
  * The available Arduino pin numbers differ depending on the board, so refer to “Arduino pin list” under the [Supported Boards](./#%E5%AF%BE%E5%BF%9C%E3%83%9C%E3%83%BC%E3%83%89) item when creating Arduino sketches.
* The API List will be expanded further moving forward.

# Detailed Internal Debugging of the Arduino Library
* You can use e2 studio to carry out detailed internal debugging of the Arduino library.
  * Refer to the following for instructions on how to proceed.
    * [Under construction.]

# Notes
* [Notes](Notes) is a summary of points to note for each board when trying the RL78 Arduino environment.