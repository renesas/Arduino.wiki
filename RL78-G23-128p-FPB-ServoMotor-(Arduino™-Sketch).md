# Introduction
* This page describes how to make a servo motor perform reciprocating motion from 0 to 180 degrees
* For basic information such as how to install the Arduino IDE, Arduino libraries, and how to write sketches to the board, please refer to the [Quick Start Guide](https://github.com/renesas/Arduino/wiki/Quick-Start-Guide)

# Operating Environment and Products Used
This page uses the following environment and products

### Hardware

* [RL78/G23-128p Fast Prototyping Board](https://www.renesas.com/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus/rtk7rlg230csn000bj-rl78g23-128p-fast-prototyping-board-rl78g23-128p-fpb)
* [Micro Servo SG-90](https://towerpro.com.tw/product/sg90-7/)

### Software
* Arduino IDE 2.3.6
* RL78/G23-128p FPB Arduino Library v1.2.0

## Pin Connections
* Connect the SG-90 and RL78/G23-128p FPB as shown below

|  SG-90 Pin   | RL78/G23-128p FPB Pin |
| :----------: | :-------------------: |
| SIG (Orange) |           9           |
|   +V (Red)   |          5V           |
| GND (Brown)  |          GND          |

![connection](https://github.com/user-attachments/assets/4af33bb2-a074-43da-98c0-326c655f3a38)

## Selecting the Sample Sketch
* Open the Arduino IDE and select “File” → “Examples” → “Servo” → “Sweep”
  <img width="960" height="420" alt="sketch_select_edit" src="https://github.com/user-attachments/assets/f1c6cb16-3495-4d58-8721-b6b8062794bf" />

## Compile, Upload, and Operation Check
* Compile and Upload the sketch
  * Select “Upload” in the Arduino IDE to start compiling and writing
    <img width="518" height="377" alt="board_write_edit" src="https://github.com/user-attachments/assets/d6aaf827-6be2-4d75-9303-276ea9810cd1" />

* If the servo motor moves back and forth from 0 to 180 degrees as shown below, it is working correctly  
  ![default_servo_c](https://github.com/user-attachments/assets/ef6f0fb0-5ae5-446e-a2fb-84361a1fcc25)

## Example Modifications to the Sample Sketch
#### Change the Servo Motor Target Angle
* You can set the angle using `myservo.write(angle_in_degrees);`
* Modify the sketch as shown below to set the target angle to 20 degrees
  ```diff
  Lines 24–33
  -  for(pos = 0; pos &lt;= 180; pos += 1) // goes from 0 degrees to 180 degrees 
  -    {                                  // in steps of 1 degree 
  -      myservo.write(pos);              // tell servo to go to position in variable 'pos' 
  -      delay(15);                       // waits 15ms for the servo to reach the position 
  -    } 
  -    for(pos = 180; pos&gt;=0; pos-=1)     // goes from 180 degrees to 0 degrees 
  -    {                                 
  -      myservo.write(pos);              // tell servo to go to position in variable 'pos' 
  -      delay(15);                       // waits 15ms for the servo to reach the position 
  -    } 
  +  myservo.write(20);
  ```

  * Actual operation  
    <img width="518" height="377" alt="20deg" src="https://github.com/user-attachments/assets/c224e6b6-d9d1-4a84-bc5a-48724b5fa86c" />

#### Change SG-90 SIG Pin to Pin 2
* To change the pin number, modify the number in `myservo.attach(9);` on line 19 to the desired pin number
* The following pins can be used for connecting the SIG pin [Pin list here](https://github.com/renesas/Arduino/wiki/RL78G23-128pin-Fast-Prototyping-Board#2-14-servo):

  |           Pins Compatible with Servo Motor           |
  | :--------------------------------------------------: |
  | 0–19, 23, 25–29, 31–56, 58, 59, 62–71, 74–89, 92–118 |

* Example: Change SIG pin from pin 9 to pin 2
  * Change the pin connections as follows

    |  SG-90 Pin   | RL78/G23-128p FPB Pin |
    | :----------: | :-------------------: |
    | SIG (Orange) |           2           |
    |   +V (Red)   |          5V           |
    | GND (Brown)  |          GND          |

* Modify the sketch as shown below to set the SIG pin to pin 2
  ```diff
  Line 19
  -  myservo.attach(9);
  +  myservo.attach(2);
  ```