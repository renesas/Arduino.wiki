# Introduction
* This page describes how to perform debugging in the Arduino IDE.
* The following explanation assumes that the sketch you want to debug has already been created and compiled.
  * If this preparation has not been completed, please refer to the [Quick Start Guide](http://global-infra-jp-main.dgn.renesas.com/products/common/opensource/arduino/Arduino/-/wikis/Quick%20Start%20Guide) first.
  * Debugging is performed using Serial communication, so sketches that use Serial communication may not function correctly for debugging.
    * If debugging does not work properly, please either disable the code that performs Serial communication by commenting it out, or change the port used for Serial communication.
      * Serial (RxD0, TxD0) is used for debugging.

# Preparation
* Please install the following on your PC:
  * Python 3.10
    * On the installer screen, please check the box labeled 'Add Python 3.10 to PATH'.
  * [e2studio](https://www.renesas.com/en/software-tool/e-studio?srsltid=AfmBOoo6y6-JFcs99QDnTUxz_9mdEJslI2uuZflSk5DRNjFgwt49JdpY#overview) or [Visual Studio runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)

# Operating Environment
* The operating environment at the time this guide was created is as follows:
### RL78/G23-128p FPB
  * Arduino IDE: v2.3.6
  * RL78/G23-128p FPB Arduino Library: v1.2.1

### RL78/G23-64p FPB
  * Arduino IDE: v2.3.6
  * RL78/G23-64p FPB Arduino Library: v2.5.0

### RL78/G22 FPB
  * Arduino IDE: v2.3.6
  * RL78/G22 FPB Arduino Library: v2.6.0

# Creating debug_custom.json
* In the Arduino IDE editor, select “...” → “New Tab”.
<img width="800" height="276" alt="debug_custom_json作成_en" src="https://github.com/user-attachments/assets/e74cb6ef-9607-4eb3-89cd-5b937e592e03" />

* Enter “debug_custom.json” and press OK.
<img width="800" height="336" alt="debug_custom_json命名_en" src="https://github.com/user-attachments/assets/f1b11685-0e8c-4aec-bbc0-2d3b97e41fad" />

# Writing Debug Code in debug_custom.json
* Enter the following code:  
### RL78/G23-128p FPB
```
[
  {
    "configId": "renesas:rl78g23_fpb_p128:g23-fpb-128p",
    "showDevDebugOutput": "raw",
    "debuggerArgs": [
      "-ex",
      "set non-stop on",
      "-ex",
      "shell start /MIN /B startserver_COMPORT.bat R7F100GSN COMXX"
    ]
  }
]
```
### RL78/G23-64p FPB
```
[
  {
    "configId": "renesas:rl78g23_fpb_p64:g23-fpb-64p",
    "showDevDebugOutput": "raw",
    "debuggerArgs": [
      "-ex",
      "set non-stop on",
      "-ex",
      "shell start /MIN /B startserver_COMPORT.bat R7F100GLG COMXX"
    ]
  }
]
```
### RL78/G22 FPB
```
[
  {
    "configId": "renesas:rl78g22_fpb:g22-fpb-48p",
    "showDevDebugOutput": "raw",
    "debuggerArgs": [
      "-ex",
      "set non-stop on",
      "-ex",
      "shell start /MIN /B startserver_COMPORT.bat R7F102GGE COMXX"
    ]
  }
]
```

# Modifying debug_custom.json Code
* The above debug_custom.json code is a template, so you need to modify it according to your environment.
  * Change `COMXX` to the port number of the connected board.

# Setting Compiler Options
* Select “Sketch” → “Optimize for Debugging”.
  * This setting allows for more detailed debugging.
  * However, compared to the default settings, ROM/RAM size will increase.
  * It may also affect execution speed, so sketches, libraries, and functions that rely on software-based timing adjustments may not work correctly.
    * For example, in the RL78 Arduino library, this applies to the SoftwareSerial library and the pulseIn, delayMicroseconds functions.
* If these precautions have a significant impact, please uncheck "Optimize for Debugging" and proceed to the next step.

**Note: When using the RL78/G23-128p FPB, uncheck “Optimize for Debugging” before proceeding to the next step.  
　　　The program may not function correctly if this option remains enabled.**

<img width="799" height="273" alt="コンパイラオプション選択_en" src="https://github.com/user-attachments/assets/0c9082d2-5a7b-452a-85bd-9a908875ec7b" />

# Upload
* Select “Upload”.
<img width="799" height="273" alt="書き込み_en" src="https://github.com/user-attachments/assets/be35aaf6-d787-49bf-bd84-8b094ee48cd8" />

# Start Debugging
* Select “Start Debugging”.
<img width="798" height="273" alt="デバッグ開始_en" src="https://github.com/user-attachments/assets/1008546d-e28a-430b-a7ee-40b778c7a6b7" />

# Introduction to Debugging Features
* Debugging Commands:
  * Start Debugging: Start debugging.
  * Reset Device: Reset the device.
  * Continue: Execute the program.
  * Step Over: Execute the current line and stops at the next line.
  * Step Into: Enter the method of the current line and stops.
  * Step Out: Execute until the end of the current function and proceeds to the caller.
  * Restart: Restart the device.
  * Stop: Stop Debugging.

* Debug Information:
  * Call Stack: Displays the current source location and call stack information.
  * Variables: Displays variables.
    * Local: Displays local variables within the function.
    * Global: Not supported.
    * Static: Not supported.
    * Registers: Not supported.
  * Watch Expressions: Displays variable information by adding variable names.
    * Variables can be added from “Add Expression”.
  * Breakpoints: Displays information about set breakpoints.
    * You can set/remove breakpoints by left-clicking on the left side of the sketch line number.
  * CORTEX PERIPHERALS: Displays peripheral register information.
  * CORTEX REGISTERS: Not supported.