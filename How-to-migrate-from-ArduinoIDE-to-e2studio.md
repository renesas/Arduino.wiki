# Summary
* Arduino IDE does not allow you to use debugger functions such as step execution or checking the value of an arbitrary variable, but you can use debugger functions by migrating to e<sup>2</sup> studio.
* This guide explains how to migrate from Arduino IDE to e<sup>2</sup> studio and start the debugger.

# Operating environment
* The operating environment at the time this guide was prepared was as follows.
  * e<sup>2</sup> studio : 2024-10
  * Arduino IDE : v2.3.3
  * LLVM compiler : 17.0.1.202406
  * RL78/G23 Arduino library : v2.4.0
  * SdFat library : v2.2.2
  * Stepper library : v1.1.3

# Instructions for downloading a project made with e<sup>2</sup> studio
* Please download the Fast Prototyping Board project that is compatible with Arduino IDE from below.  

  | Fast Prototyping Board | e<sup>2</sup> studio Project | Version of LLVM compiler at the time of operation check |
  |-------|-------|-------|
  |RL78/G24|[RL78/G24 Project](https://github.com/renesas/ArduinoCore-rl78g24_fpb/releases/download/rl78-1.2.0/RL78G24_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202409| 
  |RL78/G23-128p|[RL78/G23-128p Project](https://github.com/renesas/ArduinoCore-rl78g23_fpb_128p/releases/download/rl78-1.2.0/RL78G23_128p_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202409| 
  |RL78/G23-64p|[RL78/G23-64p Project](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/releases/download/rl78-2.6.0/RL78G23_64p_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202506| 
  |RL78/G22|[RL78/G22 Project](https://github.com/renesas/ArduinoCore-rl78g22_fpb/releases/download/rl78-2.6.0/RL78G22_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202506| 
  |RL78/G16|[RL78/G16 Project](https://github.com/renesas/ArduinoCore-rl78g16_fpb/releases/download/rl78-1.2.0/RL78G16_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202409| 
  |RL78/G15|[RL78/G15 Project](https://github.com/renesas/ArduinoCore-rl78g15_fpb_20p/releases/download/rl78-1.2.2/RL78G15_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202406| 
  |RL78/L23|[RL78/L23 Project](https://github.com/renesas/ArduinoCore-rl78l23_fpb/releases/download/rl78-1.0.0/RL78L23_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202412| 

    *  If you do not have e<sup>2</sup> studio installed, you can download it from the following site.  
        *  https://www.renesas.com/ja/software-tool/e-studio#downloads

    *  If you have not installed the version of LLVM compiler that we have confirmed works, you can download it from the following site.  
        *  https://llvm-gcc-renesas.com/ja/rl78/rl78-download-toolchains/

# To import a downloaded project
* From the e<sup>2</sup> studio menu bar, click [File] → [Import] → [Existing Project into Workspace] → [Next].
* Switch to [Select archive file:], click [Browse] to open the downloaded project, then click [Finish] to import the project.
    * <img src="./data/ea_001_Migration_from_arduinoide_to_e2studio.png" width="350">

# To change the version of the LLVM compiler
* Right-click the imported project and click [Properties] to display the Properties window.
* On the Properties window, click [C/C++ Build], then [Settings], then [Toolchain].
* Change the version of LLVM compiler from [Change Toolchain] and click [Apply and Close].
  * <img src="./data/ea_002_Migration_from_arduinoide_to_e2studio.png" width="350">

# Steps to add a program and start debugging
* If you build the downloaded project as is, an error will occur.
* How to add a program:  
  * Copy the program created in Arduino IDE to the downloaded project to the src folder by drag & drop.    
    * <img src="./data/ea_003_Migration_from_arduinoide_to_e2studio.png" width="350">

  *  Select [Copy files] and click [OK].
     * <img src="./data/ea_004_Migration_from_arduinoide_to_e2studio.png" width="350">
       * <img src="./data/ea_005_Migration_from_arduinoide_to_e2studio.png" width="300">
 
   * .ino files must be renamed to .cpp extension.
   * To change the extension, right-click on the .ino file and click [Rename].
   * Change the extension from .ino to .cpp and click [OK]. 
     * <img src="./data/ea_006_Migration_from_arduinoide_to_e2studio.png" width="350">
       * <img src="./data/ea_007_Migration_from_arduinoide_to_e2studio.png" width="300">

* If you use SdFat library or Stepper library: 
    * Please download the source code from the link below.  
      * SdFat : https://github.com/greiman/SdFat/archive/refs/tags/2.2.2.zip  
      * Stepper : https://github.com/arduino-libraries/Stepper/archive/refs/tags/1.1.3.zip

  *  Unzip the downloaded source code and copy the src folder to the SdFat or Stepper folder by drag & drop.  
       * <img src="./data/ea_008_Migration_from_arduinoide_to_e2studio.png" width="350">
       * <img src="./data/ea_009_Migration_from_arduinoide_to_e2studio.png" width="350">

  *  Select [Copy files and folders] and click [OK].
       * <img src="./data/ea_010_Migration_from_arduinoide_to_e2studio.png" width="350">

* Build Method: 
  * By default, all standard libraries are excluded from the build.
  * To use a standard library, place the cursor over the folder of the standard library you wish to use, right-click, uncheck [Exclude resource from build] under [Properties] and click [Apply].
     * <img src="./data/ea_011_Migration_from_arduinoide_to_e2studio.png" width="350">
  * To use SoftwareSerial as an example, right-click on the SoftwareSerial folder, and under [Properties] uncheck [Exclude resource from build] and click [Apply].
     *  <img src="./data/ea_012_Migration_from_arduinoide_to_e2studio.png" width="350">
  * Click [Project] → [Build Project] to build.

* How to start the debugger:
  * Click [Run] → [Debug Configurations] → [Debugger] and select [COM Port (RL78)] for Debug hardware.
  * Then select the Connechion Settings tab and select the COM port number to use.
  * Click [Debug] to start the debugger.
    * <img src="./data/ea_013_Migration_from_arduinoide_to_e2studio.png" width="350">
