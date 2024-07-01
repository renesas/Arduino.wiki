# Introduction
* This page describes how to operate a sample that displays strings on OLED using [SSD1309](https://www.hpinfotech.ro/SSD1309.pdf) as an example.
* For basic information such as how to install the Arduino IDE and Arduino libraries, and how to write sketches to the board, see [Quick Start Guide](http://global-infra-jp-main.dgn.renesas.com/products/common/opensource/arduino/Arduino/-/wikis/Quick%20Start%20Guide).

# Environments and products
* This page uses the following environments and products for explanations.
  * Arduino IDE 2.3.2
  * Arduino Library v2.3.1
  * U8g2 2.34.22 
  * [RL78/G23-64p Fast Prototyping Board](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus/rtk7rlg230clg000bj-rl78g23-64p-fast-prototyping-board-rl78g23-64p-fpb)
  * [SSD1309](https://www.hpinfotech.ro/SSD1309.pdf) (Operating voltage: 5V)
    * If you use SSD1309 with an operating voltage of 3.3V, you need to change the drive voltage.
    * Please see below for instructions on how to change the drive voltage.  
[[How to drive the board's port output to 3.3V]].

# Install U8g2
* Start Arduino IDE and select the library icon
<img width="960" alt="Select_Library" src="https://github.com/renesas/Arduino/assets/99001808/5b13f9a1-0d75-417b-9da5-8b1e2fbd0880">

* Enter "U8g2" in the library manager form, search for it, and press the "Install" button
<img width="960" alt="Install" src="https://github.com/renesas/Arduino/assets/99001808/e8f5023b-d672-45b2-862b-763ec01add18">

* The "U8g2" library will be downloaded and installed in the Arduino IDE

# Write a sketch
* Select「File」→「Examples」→「U8g2」→「full_buffer」→「HelloWorld」
<img width="960" alt="Select_Sketch" src="https://github.com/renesas/Arduino/assets/99001808/ee6876fd-402d-4836-9304-7d0772afaac7">

* Change the sketch below
  * Line 159 "//U8G2_SSD1309_128X64_NONAME0_F_4W_SW_SPI u8g2(U8G2_R0, /* clock=*/ 13, /* data=*/ 11, /* cs=*/ 10, /* dc=*/ 9, /* reset=*/ 8 );” delete the "//" part at the beginning to remove the comment

<img width="960" alt="Delete_Comment" src="https://github.com/renesas/Arduino/assets/99001808/a66027a3-b4b6-42b9-9778-53acef20728a">

  * Line 371 change "Hello World!" in "u8g2.drawStr(0,10,"Hello World!");" to "RL78/G23 and SSD1309"
  * Write "u8g2.drawStr(0,20,"RENESAS!");" next line

<img width="960" alt="Write_Code" src="https://github.com/renesas/Arduino/assets/99001808/824e27ba-1b81-447a-9590-9e871a6e0399">

# Pin connection
* Connect the pins of RL78/G23-64p FPB and SSD1309 as shown below
  * If you are using an SSD1309 with an operating voltage of 3.3V, connect VCC to the 3V3 pin of the FPB.  

■SSD1309 and RL78/G23-64p FPB pin correspondence table

| SSD1309 pin | RL78/G23-64p FPB pin |
| ----------- | ---------------------------- |
| CS          | 10                           |
| DC          | 9                            |
| RES         | 8                            |
| SDA         | 11                           |
| SCL         | 13                           |
| VCC         | 5V                           |
| GND         | GND                          |
  
■Connection diagram of SSD1309 and RL78/G23-64p FPB 
![image](https://github.com/renesas/Arduino/assets/99001808/08959940-e7ac-4872-b051-4fc4a9e65fb6)

# Compile, upload and string display
* Compile and upload
  * Select "Upload" in the Arduino IDE will start compile and upload
<img width="960" alt="Upload" src="https://github.com/renesas/Arduino/assets/99001808/4c49f5bf-8de3-41a3-b9cf-45145495e838">

* An OLED string will be displayed as shown below
![image](https://github.com/renesas/Arduino/assets/99001808/8f55445d-5135-4844-9c60-48634039447e)