Welcome to the Arduino wiki!
* Following contents include English only.
    * 日本語ページはこちら: [[ホーム]]
* Information on Arduino systems that run on a variety of RL78 family boards is collected here.
* [Arduino](https://www.arduino.cc/) system comprises “Arduino board” hardware and “Arduino IDE” software.
----
# Topics
* Apr 14, 2026 [RL78/F25 FPB Arduino library v.0.5.0](https://github.com/renesas/ArduinoCore-rl78f25_fpb/releases/tag/rl78-0.5.0-pre-release) has been released.
* Mar 10, 2026 Added the following [notes](notes).
  * Upload may fail when Arduino IDE Serial Monitor is open
* Dec 25, 2025 Added the following [notes](notes).
  * Overflow occurs when converting numbers with decimal points to strings of 20+ characters using the dtostrf function or the String member functions
* Dec 24, 2025 [RL78/G23-128p FPB Arduino library v.1.2.1](https://github.com/renesas/ArduinoCore-rl78g23_fpb_128p/releases/tag/rl78-1.2.1) has been released.
* Nov 28, 2025 [RL78/G22 FPB Arduino library v.2.6.0](https://github.com/renesas/ArduinoCore-rl78g22_fpb/releases/tag/rl78-2.6.0) has been released.
* Oct 22, 2025 Add the following to the [Sample sketches](Sample sketches)
  * RL78/G23-128p FPB ServoMotor (Arduino™ Sketch)
* Oct 10, 2025 [RL78/G23-64p FPB Arduino library v.2.6.0](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/releases/tag/rl78-2.6.0) has been released.
* Sep 30, 2025 Add the following to the [Sample sketches](Sample sketches)
  * RL78/G23-128p FPB SDCard (Arduino™ Sketch)
* Aug 27, 2025 [FPB-RL78L23 FPB Arduino library v.1.0.0](https://github.com/renesas/ArduinoCore-rl78l23_fpb/releases/tag/rl78-1.0.0) has been released.
* Jul 31, 2025 [RL78/G23-64p FPB Arduino library v.2.5.0](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/releases/tag/rl78-2.5.0) has been released.
* Jul 31, 2025 Added instructions on how to debug using the Arduino IDE [here](https://github.com/renesas/Arduino/wiki#if-you-want-to-debug-a-program-created-with-arduino-ide).
* Jul 31, 2025 Added the following [notes](notes).
  * After calling tone() and noTone(), the digital output by digitalWrite() may not be controlled properly for the pins specified by these functions.
  * When tone() is called with a specific pin, the frequency of the square wave that was previously output by tone() from another pin is not correctly maintained.
* Jun 11, 2025 Add the following to the [[Sample sketches]]
  * RL78/G23 Line Trace Car Sample Sketch (Arduino™ sketch)
* May 30, 2025 [RL78/G23-64p FPB Arduino library v.2.4.2](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/releases/tag/rl78-2.4.2) has been released.
* May 9, 2025 [RL78/G22 FPB Arduino library v.2.5.0](https://github.com/renesas/ArduinoCore-rl78g22_fpb/releases/tag/rl78-2.5.0) has been released.
* Mar 18, 2025 Added "[Quick_Start_Guide_Arduino_IDE_Ver2_macOS](Quick_Start_Guide_Arduino_IDE_Ver2_macOS)"
* Jan 31, 2025 [RL78/G24 FPB Arduino library v.1.2.0](https://github.com/renesas/ArduinoCore-rl78g24_fpb/releases/tag/rl78-1.2.0) has been released.
* Jan 31, 2025 [RL78/G23-128p FPB Arduino library v.1.2.0](https://github.com/renesas/ArduinoCore-rl78g23_fpb_128p/releases/tag/rl78-1.2.0) has been released.
* Jan 31, 2025 [RL78/G23-64p FPB Arduino library v.2.4.1](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/releases/tag/rl78-2.4.1) has been released.
* Jan 31, 2025 [RL78/G22 FPB Arduino library v.2.4.1](https://github.com/renesas/ArduinoCore-rl78g22_fpb/releases/tag/rl78-2.4.1) has been released.
* Jan 31, 2025 [RL78/G16 FPB Arduino library v.1.2.0](https://github.com/renesas/ArduinoCore-rl78g16_fpb/releases/tag/rl78-1.2.0) has been released.
* Jan 31, 2025 [RL78/G15 FPB Arduino library v.1.2.2](https://github.com/renesas/ArduinoCore-rl78g15_fpb_20p/releases/tag/rl78-1.2.2) has been released.
* Jan 31, 2025 Added the following [notes](notes).
  * Including certain header files causes build errors due to duplicate functions.
* [Click here](past-history) for past history

# List of Supported Boards
* The table below shows the Fast Prototyping Boards that are compatible with the Arduino IDE.
* Depending on the Fast Prototyping Board, it may be necessary to set "Additional boards manager URL".
* Please refer to the quick start guide for each board for how to set the "Additional boards manager URL".

| Fast Prototyping Board | Supproted OS |Additional boards manager URL |
|-------|-----------|------------|
|[RL78/G24](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards#rl78g24-fast-prototyping-board)| Windows 10 or later<br>Ubuntu 22.04 or later<br>macOS Sonoma 14.4 on Apple M2 |[RL78/G24 boards manager URL](https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_renesas_rl78g24_fpb_index.json)|
|[RL78/G23-128p](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards#rl78g23-128p-fast-prototyping-board)| Windows 11 or later<br>Ubuntu 22.04 or later<br>macOS Sonoma 14.4 on Apple M2 |[RL78/G23-128p boards manager URL](https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_renesas_rl78g23_fpb_p128_index.json)|
|[RL78/G23-64p](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards#rl78g23-64p-fast-prototyping-board)| Windows 11 or later<br>Ubuntu 22.04 or later<br>macOS Sonoma 14.4 on Apple M2 |[RL78/G23-64p boards manager URL](https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_renesas_rl78g23_fpb_p64_index.json)|
|[RL78/G22](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards#rl78g22-fast-prototyping-board)| Windows 11 or later<br>Ubuntu 22.04 or later<br>macOS Sonoma 14.4 on Apple M2 |[RL78/G22 boards manager URL](https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_renesas_rl78g22_fpb_index.json)|
|[RL78/G16](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards#rl78g16-fast-prototyping-board)| Windows 10 or later<br>Ubuntu 22.04 or later<br>macOS Sonoma 14.4 on Apple M2 |[RL78/G16 boards manager URL](https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_renesas_rl78g16_fpb_index.json)|
|[RL78/G15](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards#rl78g15-fast-prototyping-board)| Windows 10 or later |[RL78/G15 boards manager URL](https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_index_rl78g15_fpb_p20_bundled.json)|
|[RL78/L23](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards#rl78l23-fast-prototyping-board)| Windows 10 or later<br>Ubuntu 20.04 or later<br>macOS Sonoma 14.4 on Apple M2 |[RL78/L23 boards manager URL](https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_renesas_rl78l23_fpb_index.json)|
|[RL78/F25](https://github.com/renesas/Arduino/wiki/List-of-Supported-Boards#rl78f25-fast-prototyping-board)| Windows 11 or later<br>Ubuntu 22.04 or later<br>macOS Sonoma 14.4 on Apple M2 |[RL78/F25 boards manager URL](https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_renesas_rl78f25_fpb_index.json)|

Note1: Please use Arduino IDE 1.8.19 when using the RL78/G15 Fast Prototyping Board.
# Quick Start Guide
* A [Quick Start Guide](Quick-Start-Guide) has been prepared to enable users to start trying out an Arduino system running on the supported board right away.
* Using the Quick Start Guide for reference, you can start coding for the Arduino environment and run a sample program that flashes LEDs at fixed intervals right away after obtaining the board.

# Sample sketches
* Renesas provides [sample sketches](sample-sketches) of each FPB.
* For sample sketches, we publish sketches with specific sensors.

# Tutorial Video
* [Renesas web site](https://www.renesas.com/us/en/video/rl78-arduino-quick-start-guide-rl78-arduino-arduino-ide-2-quick-start-guide)
* [YouTube](https://www.youtube.com/watch?v=PY5Yet85XeM)

# API List
* The Arduino library includes code for controlling the IIC bus, A/D converter functionality, etc., and using the Arduino IDE you can easily add code referencing the APIs in the[API List](API List)in order to make use of the MCU’s peripheral functions.
* For example, it is a simple matter to implement extensions such as adding a sensor module to the IIC bus of the RL78/G23-64p Fast Prototyping Board in order to read sensor data. 
* In the Arduino source code Arduino pin numbers are used to specify which pins on the board are used.
  * The available Arduino pin numbers differ depending on the board, so refer to “Arduino pin list” under the [Supported Boards](List-of-Supported-Boards) item when creating Arduino sketches.
* The API List will be expanded further moving forward.

# If you want to debug a program created with Arduino IDE.
* Debugger functions such as step execution and register value inspection using the Arduino IDE.
  * For instructions, please refer to the section below:
    * How to debug using the Arduino IDE ([Windows](https://github.com/renesas/Arduino/wiki/How-to-debug-using-the-Arduino-IDE(Windows)), [Linux](https://github.com/renesas/Arduino/wiki/How-to-debug-using-the-Arduino-IDE(Linux)), [Mac](https://github.com/renesas/Arduino/wiki/How-to-debug-using-the-Arduino-IDE(Mac)))
* Debugger functions such as step execution and checking the value of variables are available using e2 studio.
  *  Please refer to this page for [How to migrate from Arduino IDE to e2 studio](How-to-migrate-from-ArduinoIDE-to-e2studio)

# Knowledge Base(FAQ)
* [[Knowledge Base(FAQ)]]

# Notes
* Please refer to this page for [Notes](Notes) when trying out the RL78 Arduino environment.