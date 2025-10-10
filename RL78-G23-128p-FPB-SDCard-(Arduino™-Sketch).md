# Introduction
* This page describes how to run a sample sketch that writes to and reads from an SD card
* For basic information such as how to install the Arduino IDE and Arduino libraries, and how to write sketches to the board, please refer to the [Quick Start Guide](https://github.com/renesas/Arduino/wiki/Quick-Start-Guide)

# Operating Environment and Products Used
This page uses the following environment and products
### Hardware
* [RL78/G23-128p Fast Prototyping Board](https://www.renesas.com/en/design-resources/boards-kits/rtk7rlg230csn000bj))
* [Digilent Pmod SD](https://digilent.com/reference/pmod/pmodsd/reference-manual?srsltid=AfmBOookKYBcWyxoUaW8FSmhBGHbueAPiZwi8ycY1z0vrsvYplcf3Yam)
* [SanDisk ultra 32GB](https://shop.sandisk.com/en-ie/products/memory-cards/microsd-cards/sandisk-ultra-uhs-i-microsd?sku=SDSQUA4-032G-GN6MA)
### SoftWare
* Arduino IDE 2.3.6
* Arduino Library v1.2.0
* SdFat by Bill Greiman 2.3.0

# Installing the SdFat Library
* Open the Library Manager
* Enter "sdfat" in the Library Manager search form and press the "Install" button
<img width="960" height="512" alt="sdtfatインストール_edit" src="https://github.com/user-attachments/assets/605a5e26-390f-48bf-b58c-c3115249a564" />

# Hardware Setup
* Insert the SD card into the Digilent Pmod SD card slot and connect it to PMOD1
* Connect the PC and RL78/G23-128p Fast Prototyping Board via USB
<img width="575" height="139" alt="pmod_connection" src="https://github.com/user-attachments/assets/214eef60-6297-4aca-89b8-184051f5085c" />

# Selecting the Sample Sketch
* Select in order: “File” → “Examples” → “SdFat” → “exampleV1” → “ReadWrite”
<img width="960" height="511" alt="サンプルスケッチ選択_edit" src="https://github.com/user-attachments/assets/48e51462-c3b1-4288-a0bf-75676ab8919e" />

# Confirming SD Card Write Operation
* Open the Serial Monitor from “Tools” or by pressing ctrl+shift+M
<img width="960" height="510" alt="シリアルモニタ_edit" src="https://github.com/user-attachments/assets/97f7dd83-1ec2-4c9c-8d2e-50d78cfe52bc" />

* After writing to the board, the following output will appear in the Serial Monitor:
~~~
Initializing SD card...initialization done.
Writing to test.txt...done.
test.txt:
testing 1, 2, 3.
~~~
* Connect the SD card to the PC
* Confirm that test.txt has been created and written correctly
<img width="589" height="446" alt="test-1" src="https://github.com/user-attachments/assets/ebcc7dbe-dfb3-439b-a56e-36eae040c76b" />

# Changing the Filename and Write Content on the SD Card
You can freely change the filename and write content by modifying as shown below:
## Changes
* Change the filename from "test.txt" to "mytest.txt"
* Change the write content from "testing 1, 2, 3" to "mytest changed"
## Modification Points
```diff
Line 46
-myFile = SD.open("test.txt", FILE_WRITE);
+myFile = SD.open("mytest.txt", FILE_WRITE);
```
```diff
Line 50
-Serial.print("Writing to test.txt...");
+Serial.print("Writing to mytest.txt...");
```
```diff
Line 51
-myFile.println("testing 1, 2, 3.");
+myFile.println("mytest changed");
```
```diff
Line 61
-myFile=SD.open("test.txt);
+myFile=SD.open("mytest.txt");
```
```diff
Line 63
-Serial.println("test.txt:");
+Serial.println("mytest.txt:");
```
## Confirming SD Card Write Operation
* After writing to the board, the following output will appear in the Serial Monitor:
~~~
Initializing SD card...initialization done.
Writing to mytest.txt...done.
mytest.txt:
mytest changed
~~~
* Connect the SD card to the PC
* Confirm that mytest.txt has been created and written correctly
<img width="591" height="445" alt="mytest-1" src="https://github.com/user-attachments/assets/7bbab232-3ba5-4c42-b97c-5db7327fe4c6" />