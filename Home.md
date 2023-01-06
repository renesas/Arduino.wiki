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

# Supported Boards
## RL78/G23-64p Fast Prototyping Board
* [Product](https://www.renesas.com/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus/rtk7rlg230clg000bj-rl78g23-64p-fast-prototyping-board)
* [Manual](https://www.renesas.com/document/man/rl78g23-64p-fast-prototyping-board-users-manual?language=ja&r=1496646)
* [Schematic](https://www.renesas.com/document/sch/rl78g23-64p-fast-prototyping-board-schematics?language=en&r=1496646)
* [Purchasing information](https://www.renesas.com/buy-sample/check-inventory/result?show_price=1&exact=1&partno=RTK7RLG230CLG000BJ)
* [Arduino pin list](RL78G23-64pin-Fast-Prototyping-Board)

# List of Supported Boards
## * [RL78/G23-64p Fast Prototyping Board](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards)
## * [RL78/G15-20p Fast Prototyping Board](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards)

# Quick Start Guide
* A [Quick Start Guide](Quick-Start-Guide) has been prepared to enable users to start trying out an Arduino system running on the RL78/G23-64p Fast Prototyping Board right away.
* Using the Quick Start Guide for reference, you can start coding for the Arduino environment and run a sample program that flashes LEDs at fixed intervals right away after obtaining the board.
* The Quick Start Guide refers specifically to the RL78/G23-64p Fast Prototyping Board, but it can be used as a basis for running similar sample programs on other boards. (The Quick Start Guide contains appropriate comments regarding information that is dependent on specific boards.)

# Tutorial Video
* Renesas web site
  * https://www.renesas.com/video/rl78-arduino-quick-start-guide
* YouTube
  * Now registering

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
* [Notes](Notes) is a summary of points to note when trying the RL78 Arduino environment.