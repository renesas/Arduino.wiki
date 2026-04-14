# Installing Arduino IDE
* https://www.arduino.cc/en/software
  * Download the version of Arduino IDE that matches the type of PC you are using.
    * The example below describes the procedure for “macOS Apple Silicon, 11: “Big Sur” or newer, 64 bits”
      * At the time this Quick Start Guide was created, operation had been confirmed with version “Arduino IDE 2.3.4”

# Launching Arduino IDE
* Unzip the ZIP file and double-click the icon to launch the Arduino IDE.

# Specifying the Board Manager File for the Fast Prototyping Board
* Select File → Preferences and specify the following for Additional Boards Manager URLs:
  * For RL78/F25 : https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_renesas_rl78f25_fpb_index.json
![Mac_eng_0](data/q_015_Quick_start_guide_add_board_Mac_eng_0.png)

# Using Boards Manager to Install Tools
* Select Board Manager Icon.  
<img width="369" alt="OpenBoardManeger" src="./data/q_001_Quick_start_guide.png">

* In the text entry box, enter "rl78" and perform a search, then click the Install button.
![Mac_eng_1](data/q_016_Quick_start_guide_add_board_Mac_eng_1.png)

* The compiler, Arduino library for Fast Prototyping Board, and board programming tool are downloaded and installed in Arduino IDE.

# Writing a sketch to make an LED flash at 1.0-second intervals.
* Select "File" → "Examples" → "01.Basics" → "Blink".  
<img width="369" alt="SelectBlinkSkech" src="./data/q_003_Quick_start_guide.png">

# Hardware Setup
* Connect the PC to the RL78/F25 Fast Prototyping Board using a USB cable.

* Configure the port number setting in Arduino IDE.
  * Select "Tools"→"Port"→"/dev/cu.usbserial-XXX"
<img width="369" alt="SelectPortNumber" src="./data/q_004_Quick_start_guide.png">

* Select the board in Arduino IDE.
  * Select "Tools" → "Board" → Select board to use.
![Mac_eng_2](data/q_017_Quick_start_guide_add_board_Mac_eng_2.png)

# Compiling, Uploading, and Running Sketch
* In Arduino IDE, select "Sketch" → "Upload" to compile and upload the sketch.
<img width="298" alt="CompileAndUpload" src="./data/q_006_Quick_start_guide.png">

* When the upload completes, the sketch runs and the LED flashes at 1.0-second intervals.

# If build errors occur
* If the error message is “bad CPU type in executable".
  * Execute the following commands in a terminal window.
  `softwareupdate --install-rosetta`  

* If the error message is “Library not loaded: /opt/homebrew/opt/zstd/lib/libzstd.1.dylib".
  * Execute the following commands in a terminal window.
  `brew install zstd`  
  * If you cannot use the brew command, install Homebrew from https://brew.sh/.