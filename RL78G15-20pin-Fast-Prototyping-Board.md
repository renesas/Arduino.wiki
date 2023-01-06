# RL78/G15-20p Fast Prototyping Board
## Description
* The RL78/G15-20p Fast Prototyping Board is provided with interface pins for Arduino Uno conversion.
   <a href="https://user-images.githubusercontent.com/62982027/210945096-b8840c75-ac13-42c1-a1c4-e02648db45c8.png" target="_blank"><img src="https://user-images.githubusercontent.com/62982027/210945096-b8840c75-ac13-42c1-a1c4-e02648db45c8.png" width="480px" target="_blank"></a>

## 1. pinlist
* A pin list of the RL78/G15-20p Fast Prototyping Board is shown below.

| RL78/G15  port Number |  Pin Name   | Arduino  Pin Number(Digital IO) | Arduino  Uno I/F | MCU  header | Grove  I/F | Analog  IO | PWM  | Serial      |   Wire   | SPI      | Interrupt | Tone | Pulse | ShiftIn/ShiftOut | LED  | User  Switch |
| :-------------------: | :---------  | :-----------------------------: | :--------------: | :---------: | :--------: | :--------: | :--: | :--------:  | :------: | :-----:  | :-------: | :--: | :---: | :--------------: | :--: | :----------: |
|          P04          |     IO0     |                0                |        〇        |     〇      |     -      |     -      |  -   |    RXD1     |    -     |    -     |     0     |  〇  |  〇   |        〇        | LED2 |      -       |
|          P03          |     IO1     |                1                |        〇        |     〇      |     -      |     -      |  -   |    TXD1     |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P137         |     IO2     |                2                |        〇        |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     1     |  -   |   -   |        〇        |  -   |      〇      |
|          P41          |     IO3     |                3                |        〇        |     〇      |     -      |     -      |  〇  |     -       |    -     |    -     |     2     |  〇  |  〇   |        〇        |  -   |      -       |
|          P21          |     IO4     |                4                |        〇        |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P23          |     IO5     |                5                |        〇        |     〇      |     -      |     -      |  〇  |     -       |    -     |    -     |     -     |  〇  |  〇   |        〇        |  -   |      -       |
|          P22          |     IO6     |                6                |        〇        |     〇      |     -      |     -      |  〇  |     -       |    -     |    -     |     -     |  〇  |  〇   |        〇        |  -   |      -       |
|          P20          |     IO7     |                7                |        〇        |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P40          |     IO8     |                8                |        〇        |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P122         |     IO9     |                9                |        〇        |     〇      |     -      |     -      |  〇  |     -       |    -     |    -     |     -     |  〇  |  〇   |        〇        |  -   |      -       |
|          P121         |    IO10     |               10                |        〇        |     〇      |     -      |     -      |  -   |     -       |    -     |   SS     |     -     |  〇  |  〇   |        〇        |  -   |      -       |
|          P03          |    IO11     |               11                |        〇        |     〇      |     -      |     -      |  〇  |     -       |    -     |   MOSI   |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P04          |    IO12     |               12                |        〇        |     〇      |     -      |     -      |  -   |     -       |    -     |   MISO   |     -     |  -   |   -   |        〇        | LED2 |      -       |
|          P05          |    IO13     |               13                |        〇        |     〇      |     -      |     -      |  -   |     -       |    -     |   SCK    |     -     |  〇  |  〇   |        〇        |  -   |      -       |
|          P23          |     A0      |               14                |        〇        |     〇      |     -      |     A0     |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P22          |     A1      |               15                |        〇        |     〇      |     -      |     A1     |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P02          |     A2      |               16                |        〇        |     〇      |     -      |     A2     |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P05          |     -       |               17                |        〇        |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P06          |     SCL     |               18                |        〇        |     〇      |     -      |     -      |  -   |     -       |   SCL0   |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P07          |     SDA     |               19                |        〇        |     〇      |     -      |     -      |  -   |     -       |   SDA0   |    -     |     -     |  -   |   -   |        〇        | LED1 |      -       |
|           -           |      -      |              IOREF              |        〇        |             |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |
|         RESET         |      -      |              RESET              |        〇        |             |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |
|           -           |      -      |               3V3               |        〇        |             |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |
|           -           |      -      |               5V                |        〇        |             |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |
|          GND          |      -      |               GND               |        〇        |             |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |
|           -           |      -      |               VIN               |        〇        |             |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |

## 2. Functions
* The functions of the RL78/G15-20p Fast Prototyping Board are listed below.

| No.  |      Name       |              Function              |
| :--: | :-------------: | :--------------------------------: |
|  1   |   Digital IO    |    14 Digital Input/output pins    |
|  2   |    Analog IO    |        3 Analog Input pins         |
|  3   |       PWM       |         5 PWM Output pins          |
|  4   |  Serial(UART)   |  1 Serial(UART) channels(※1)(※2) |
|  5   |    Wire(I2C)    |      1 Wire(I2C) channels          |
|  6   |       SPI       |         1 SPI channels(※2)        |
|  7   |    Interrupt    |          3 Interrupt pins          |
|  8   |      Tone       |         7 Tone Output pins         |
|  9   |      Pulse      |     7 Pulse Input/Output pins      |
|  10  | ShiftIn/ShitOut |  14(7pair) shiftIn/ShiftOut pins  |
|  11  |       LED       | 2 on Board LED (pin 7 and pin 4) |
|  12  |   User Switch   |  1 on Board User Switch (pin 2)   |

* (※1) One serial channel (Serial) connects to a Micro-USB connector via a USB-serial converter.    
* (※2) The Serial1 (RXD1 or TXD1) channel and SPI channel cannot be used simultaneously.
* Refer to the following link for reference on the various functions.
* [Arduino Reference - Arduino Reference](https://www.arduino.cc/reference/en/)

### 2-1. Digital IO
* The RL78/G15-20p Fast Prototyping Board has 14 digital inputs and outputs.
* In order to use digital I/O, it is necessary to first configure pin direction settings using 

#### <Example>
* 1) Using pin3 as an input.

```*.c
   pinMode(3,INPUT);
   val = digitalRead(3);
```

* 2)  Using pin4 as an output.

```*.c
   pinMode(4,OUTPUT);
   digitailWrite(4,HIGH);
```

* The pins corresponding to digital I/O are as follows.

   | Digital pin | memo |
   | ----------- | ---- |
   | 0-19        |      |

### 2-2. Analog IO(Analog Input)
* The RL78/G15-20p Fast Prototyping Board has three analog inputs and outputs.
* Analog input signals are A/D converted and the resulting digital values are returned.
* To use analog input, use analogRead() to specify the analog pin name and read the data.

#### <Example>
* Use A0 pin 

```*.c
val =analogRead(A0);
```

* The pins corresponding to analog input are as follows.

| analog input pin | memo |
| ---------------- | ---- |
| A0               | -    |
| A1               | -    |
| A2               | -    |

### 2-3. PWM
* The RL78/G15-20p Fast Prototyping Board has five PWM output pins.
* To use PWM output, use analogWrite() to specify the pin name and duty, and generate PWM output.
* To change the PWM output pulse frequency, use analogWritePinFrequency() to set the frequency, then use analogWrite() to generate PWM output.
* The pins corresponding to PWM output are as follows.

| PWM output pin | memo |
| -------------- | ---- |
| 3              | -    |
| 5              | -    |
| 6              | -    |
| 9              | -    |
| 11             | -    |

### 2-4. Serial(UART)
* The RL78/G15-20p Fast Prototyping Board has one serial (UART) channel.
* A serial channel (Serial) is connected to a Micro-USB connector via a USB-serial converter.
* The Serial1 channel and SPI channel cannot be used simultaneously.
* The pin assignments of the channels are as follows.

| Channel | Transmit pin | Receive pin | memo                                                                        |
| ------- | ------------ | ----------- | --------------------------------------------------------------------------- |
| Serial1 | 1            | 0           | Serial1 cannot be used simultaneously with the SPI channel.                 |


### 2-5. Wire(I2C)
* The RL78/G15-20p Fast Prototyping Board has one wire (I2C) channel.
* The Wire1 channel is connected to the Grove interface pin.
* The pin assignments of the channels are as follows.

| Channel | Data pin | Clock pin | memo                          |
| ------- | -------- | --------- | ----------------------------- |
| Wire    | 18       | 19        | -                             |


### 2-6. SPI
* The RL78/G15-20p Fast Prototyping Board has one SPI channel.
* The SPI channel cannot be used simultaneously with the Serial1 channel.
* The pin assignment of the channel is as follows.

| annel | Chip Select pin | Data out pin | Data in pin | Clock pin | memo                                                        |
| ----- | --------------- | ------------ | ----------- | --------- | ----------------------------------------------------------- |
| SPI   | 10              | 11           | 12          | 13        | Serial1 cannot be used simultaneously with the SPI channel. |

### 2-7. Interrupt
* Three channels have three external interrupt pins.
* The correspondences between external interrupt numbers and pins are as follows.

| Interrupt No. | Interrupt pin | memo |
| ------------- | ------------- | ---- |
| 0             | 0             | -    |
| 1             | 2             | -    |
| 2             | 3             | -    |

### 2-8. Tone
* The RL78/G15-20p Fast Prototyping Board has five tone output pins.
* The correspondences between tone outputs and pins are as follows.

| Tone output pin | memo |
| --------------- | ---- |
| 3               | -    |
| 5               | -    |
| 6               | -    |
| 9               | -    |
| 10              | -    |


### 2-9. Pulse
* The RL78/G15-20p Fast Prototyping Board has five pulse input/output pins.
* The correspondences between pulse inputs/outputs and pins are as follows.

| Pulse input/output pin | memo |
| ---------------- | ---- |
| 3                | -    |
| 5                | -    |
| 6                | -    |
| 9                | -    |
| 10               | -    |


### 2-10. ShiftIn/ShiftOut
* The RL78/G15-20p Fast Prototyping Board has 20 shift input/output pins (10 pairs).
* The correspondences between shift inputs/outputs and pins are as follows.

| Clock pin        | Data pin         | memo |
| ---------------- | ---------------- | ---- |
| 0-19             | 0-19             |      |

### 2-11. LED
* The RL78/G15-20p Fast Prototyping Board has two LEDs mounted on it.
* The pins connected to the LEDs are as follows.

| Name | pin  | memo |
| ---- | ---- | ---- |
| LED1 | 7    | -    |
| LED2 | 4    | -    |

### 2-12. User Switch
* The RL78/G15-20p Fast Prototyping Board has one user switch.
* The pin connected to the user switch is as follows.

| Name | pin  | memo |
| ---- | ---- | ---- |
| SW1  | 2    | -    |