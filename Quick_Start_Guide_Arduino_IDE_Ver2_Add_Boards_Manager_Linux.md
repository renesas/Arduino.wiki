# Set udev rules for Renesas RL78 boards on Linux

* You can set the udev rules by running `post_install.sh` as root.

* Follow these steps:

   * Go to the [GitHub](https://github.com/renesas/Arduino).

   * Download the file to your computer.

   ![The "Download raw file" button on github.com](https://support.arduino.cc/hc/article_attachments/9005017123484)

   * Open your Download folder in Terminal:

   - **On Ubuntu:** Open the Files application and navigate to your Download folder. Right-click on an empty area inside the folder (not on a file) and select **Open in Terminal**.

   - Open Terminal, and navigate to your Download folder:

     `cd ~/Downloads`

   * Run this command:

     `chmod +x post_install.sh`  
     `sudo ./post_install.sh`

   * If prompted, enter your password, and press Enter again.


# Installing Arduino IDE
* https://www.arduino.cc/en/software
  * Download the version of Arduino IDE that matches the type of PC you are using.
    * The example below describes the procedure for “Linux ZIP file 64 bits (x86-64)”
      * At the time this Quick Start Guide was created, operation had been confirmed with version “Arduino IDE 2.3.2”

# Launching Arduino IDE
* Unzip the ZIP file and double-click the icon to launch the Arduino IDE.

# Specifying the Board Manager File for the Fast Prototyping Board
* Select File → Preferences and specify the following for Additional Boards Manager URLs:
  * For RL78/F25 : https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_renesas_rl78f25_fpb_index.json
![Linux_eng_0](data/q_010_Quick_start_guide_add_board_Linux_eng_0.png)

# Using Boards Manager to Install Tools
* Select Board Manager Icon.  
<img width="369" alt="OpenBoardManeger" src="https://github.com/renesas/Arduino/assets/99001808/fc364324-a65d-4a0d-a74b-dccd6c7b11e7">

* In the text entry box, enter "rl78" and perform a search, then click the Install button.
![Linux_eng_1](data/q_011_Quick_start_guide_add_board_Linux_eng_1.png)

* The compiler, Arduino library for Fast Prototyping Board, and board programming tool are downloaded and installed in Arduino IDE.

# Writing a sketch to make an LED flash at 1.0-second intervals.
* Select "File" → "Examples" → "01.Basics" → "Blink".  
<img width="369" alt="SelectBlinkSkech" src="https://github.com/renesas/Arduino/assets/99001808/e2cf5981-29ff-4d1c-85a8-6901ad75e06c">

# Hardware Setup
* Connect the PC to the RL78/F25 Fast Prototyping Board using a USB cable.

* Configure the port number setting in Arduino IDE.
  * Select "Tools"→"Port"→"/dev/ttyUSB0"
<img width="369" alt="SelectPortNumber" src="https://github.com/renesas/Arduino/assets/99001808/6ca65e75-36c2-4a07-9476-5adb4f13832a">

* Select the board in Arduino IDE.
  * Select "Tools" → "Board" → Select board to use.
![Linux_eng_2](data/q_012_Quick_start_guide_add_board_Linux_eng_2.png)

# Compiling, Uploading, and Running Sketch
* In Arduino IDE, select "Sketch" → "Upload" to compile and upload the sketch.
<img width="298" alt="CompileAndUpload" src="https://github.com/renesas/Arduino/assets/99001808/9ce1de60-3bdd-4d81-9301-6d1dcaed025d">

* When the upload completes, the sketch runs and the LED flashes at 1.0-second intervals.