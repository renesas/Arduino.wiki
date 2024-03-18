# RL78/G22 Fast Prototyping Board
## Description
* * RL78/G22 Fast Prototyping BoardはArduino-Uno互換のインターフェースピンを持つボードである。
   <a href="https://user-images.githubusercontent.com/62982027/218657680-8f3009aa-5575-4cf2-a2fa-cdde8da767a7.png" target="_blank"><img src="https://user-images.githubusercontent.com/62982027/218657680-8f3009aa-5575-4cf2-a2fa-cdde8da767a7.png" width="480px" target="_blank"></a>

## 1. pinlist
* RL78/G22 Fast Prototyping Boardのピンリストを以下に示す。

| RL78/G22  port Number |  Pin Name   | Arduino  Pin Number(Digital IO) | Arduino  Uno I/F | MCU  header | Grove  I/F | Analog  IO | PWM  | Serial      |   Wire   | SPI(※2) | Interrupt | Tone | Pulse | ShiftIn/ShiftOut | Servo  | Stepper | LED  | User  Switch |
| :-------------------: | :---------  | :-----------------------------: | :--------------: | :---------: | :--------: | :--------: | :--: | :--------:  | :------: | :-----:  | :-------: | :--: | :---: | :--------------: | :----: | :-----: | :--: | :----------: |
|          P01          |     IO0     |                0                |        〇        |     -       |     -      |     -      |  -   |    RXD1     |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P00          |     IO1     |                1                |        〇        |     -       |     -      |     -      |  -   |    TXD1     |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P140         |     IO2     |                2                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     0     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P31          |     IO3     |                3                |        〇        |     -       |     -      |     -      |  〇  |     -       |    -     |    -     |     1     |  〇  |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P120         |     IO4     |                4                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P41          |     IO5     |                5                |        〇        |     -       |     -      |     -      |  〇  |     -       |    -     |    -     |     -     |  〇  |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P10          |     IO6     |                6                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P146         |     IO7     |                7                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P30          |     IO8     |                8                |        -         |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|          P17          |     IO9     |                9                |        〇        |     -       |     -      |     -      |  〇  |     -       |    -     |    -     |     -     |  〇  |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P16          |     IO10    |               10                |        〇        |     -       |     -      |     -      |  〇  |     -       |    -     |    SS    |     2     |  〇  |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P13          |     IO11    |               11                |        〇        |     -       |     -      |     -      |  -   |  TXD2(※2)  |    -     |   MOSI   |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P14          |     IO12    |               12                |        〇        |     -       |     -      |     -      |  -   |  RXD2(※2)  |    -     |   MISO   |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P15          |     IO13    |               13                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    SCK   |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P62          |      -      |               14                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    | LED1 |      -       |
|          P63          |      -      |               15                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    | LED2 |      -       |
|          P75          |      -      |               16                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P74          |      -      |               17                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P73          |      -      |               18                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P72          |      -      |               19                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P71          |      -      |               20                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P70          |      -      |               21                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P50          |      -      |               22                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P51          |      -      |               23                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P12          |      -      |               24                |        -         |     〇      |     -      |     -      |  -   |    TXD0     |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P11          |      -      |               25                |        -         |     〇      |     -      |     -      |  -   |    RXD0     |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P22          |      -      |               26                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|          P21          |      -      |               27                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|          P130         |      -      |               28                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P40          |      -      |               29                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P124         |      -      |               30                |        -         |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|          P123         |      -      |               31                |        -         |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|          P137         |      -      |               32                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     3     |  -   |  〇   |        〇        |   -    |   -     |  -   |      〇      |
|          P122         |      -      |               33                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P121         |      -      |               34                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P20          |      -      |             35(REF)             |        〇(※1)   |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|          P60          |      SCL    |               36                |        〇        |     -       |     〇     |     -      |  -   |     -       |   SCL0   |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|          P61          |      SDA    |               37                |        〇        |     -       |     〇     |     -      |  -   |     -       |   SDA0   |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|          P147         |      A0     |               38                |        〇        |     -       |     -      |     A0     |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P27          |      A1     |               39                |        〇        |     -       |     -      |     A1     |  -   |     -       |    -     |    -     |     -     |  -   |  〇   |        〇        |   〇   |   〇    |  -   |      -       |
|          P26          |      A2     |               40                |        -         |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|          P25          |      A3     |               41                |        -         |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|          P24          |      A4     |               42                |        -         |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|          P23          |      A5     |               43                |        -         |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|          VDD          |      -      |              IOREF              |        〇        |     -       |     〇     |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|         RESET         |      -      |              RESET              |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|           -           |      -      |               3V3               |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|           -           |      -      |               5V                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|          GND          |      -      |               GND               |        〇        |     -       |     〇     |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |
|           -           |      -      |               VIN               |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |  -    |        -         |   -    |   -     |  -   |      -       |

(※1) 外部リファレンス電圧供給端子
(※2) Serial2(RXD2,TXD2) channelとSPI channelは同時に使用不可

## 2. Functions
* RL78/G22 Fast Prototyping Boardの機能一覧を以下に示す。

| No.  |      Name       |              Function              |
| :--: | :-------------: | :--------------------------------: |
|  1   |   Digital IO    |    32 Digital Input/output pins    |
|  2   |    Analog IO    |        2 Analog Input pins         |
|  3   |       PWM       |         4 PWM Output pins          |
|  4   |  Serial(UART)   |  1 Serial(UART) channels(※1)      |
|  5   |    Wire(I2C)    |      1 Wire(I2C) channels          |
|  6   |       SPI       |         1 SPI channels             |
|  7   |    Interrupt    |          4 Interrupt pins          |
|  8   |      Tone       |         4 Tone Output pins         |
|  9   |      Pulse      |     32 Pulse Input/Output pins     |
|  10  | ShiftIn/ShitOut |  32(16pair) shiftIn/ShiftOut pins  |
|  11  |      Servo      |       31 Servo Output pins         |
|  12  |      Stepper    |       31 Stepper Output pins       |
|  13  |       LED       | 2 on Board LED (pin 14 and pin 15) |
|  14  |   User Switch   |  1 on Board User Switch (pin 32)   |

* (※1) 1 Serial channel(Serial)はUSBーシリアル変換器を介してMicro-USBコネクタに接続  
* (※2) Serial2(RXD2,TXD2) channelとSPI channelは同時に使用不可
* 各機能のリファレンスは以下を参照のこと。
* [Arduino Reference - Arduino Reference](https://www.arduino.cc/reference/en/)
* [Arduino 日本語リファレンス (musashinodenpa.com)](http://www.musashinodenpa.com/arduino/ref/)

### 2-1. Digital IO
* RL78/G22 Fast Prototyping Boardは32本のデジタル入出力を持つ。
* デジタルIOを使用する場合、初めにpinMode()でピンディレクションの設定を行う必要がある。

#### <Example>
* 1) pin3を入力として使用する

```*.c
   pinMode(3,INPUT);
   val = digitalRead(3);
```

* 2) pin4を出力として使用する

```*.c
   pinMode(4,OUTPUT);
   digitailWrite(4,HIGH);
```

* デジタル入出力に対応するピンを以下に示す。

   | Digital pin                      | memo |
   | -------------------------------- | ---- |
   | 0-7, 9-25, 28, 29, 32-34, 38, 39 |      |

### 2-2. Analog IO(Analog Input)
* RL78/G22 Fast Prototyping Boardは2本のアナログ入力ピンを持つ。
* 入力されたアナログ信号をAD変換し結果としてデジタル値を返す。
* アナログ入力を使用する場合analogRead()でアナログピン名を指定しデータを読み取る。

#### <Example>
* Use A0 pin 

```*.c
val =analogRead(A0);
```

* アナログ入力に対応するピンを以下に示す。

| analog input pin | memo |
| ---------------- | ---- |
| A0               | -    |
| A1               | -    |

### 2-3. PWM
* RL78/G22 Fast Prototyping Boardは4本のPWM出力ピンを持つ。
* PWM出力を使用する場合analogWrite()でピン名、デューティを指定しPWM出力を行う。
* PWM出力パルスの周波数を変更する場合はanaglogPinFrequency()で周波数を設定した後、analogWrite()でPWM出力を行う。
* PWM出力に対応するピンを以下に示す。

| PWM output pin | memo |
| -------------- | ---- |
| 3, 5, 9, 10    | -    |

### 2-4. Serial(UART)
* RL78/G22 Fast Prototyping BoardはSerial（UART）を3チャネル持つ。
* 各チャネルのピン割り当てを以下に示す。

| Channel | Transmit pin | Receive pin | memo                                                                        |
| ------- | ------------ | ----------- | --------------------------------------------------------------------------- |
| Serial  | 24           | 25          |                                                                             |
| Serial1 | 1            | 0           |                                                                             |
| Serial2 | 11           | 12          | Serial2 cannot be used simultaneously with the SPI channel.                 |

### 2-5. Wire(I2C)
* The RL78/G22 Fast Prototyping BoardはWire（I2C)を1チャネル持つ。
* 各チャネルのピン割り当てを以下に示す。

| Channel | Data pin | Clock pin | memo                          |
| ------- | -------- | --------- | ----------------------------- |
| Wire    | 37       | 36        | -                             |

### 2-6. SPI
* RL78/G22 Fast Prototyping BoardはSPIを1チャネル持つ。
* SPIチャネルはSerial2チャネルと同時には使用できない。
* 各チャネルのピン割り当てを以下に示す。

| Channel | Chip Select pin | Data out pin | Data in pin | Clock pin | memo                                                        |
| ----- | --------------- | ------------ | ----------- | --------- | ----------------------------------------------------------- |
| SPI   | 10              | 11           | 12          | 13        | Serial2 cannot be used simultaneously with the SPI channel. |

### 2-7. Interrupt
* RL78/G22 Fast Prototyping Boardは外部割込みピンを4本持つ。
* 外部割込み番号とピンの対応を以下に示す。

| Interrupt No. | Interrupt pin  | memo |
| ------------- | -------------- | ---- |
| 0             | 2              | -    |
| 1             | 3              | -    |
| 2             | 10             | -    |
| 3             | 32             | -    |

### 2-8. Tone
* RL78/G22 Fast Prototyping Boardはtone出力ピンを4本持つ。
* Tone出力に対応するピンを以下に示す。

| Tone output pin | memo |
| --------------- | ---- |
| 3               | -    |
| 5               | -    |
| 9               | -    |
| 10              | -    |

### 2-9. Pulse
* RL78/G22 Fast Prototyping BoardはPulse入出力ピンを32本持つ。
* Pulse入出力に対応するピンを以下に示す。

| Pulse input pin                        | memo |
| -------------------------------------- | ---- |
| 0-7, 9-25, 28, 29, 32-34, 38, 39       |      |

### 2-10. ShiftIn/ShiftOut
* RL78/G22 Fast Prototyping BoardはShift入出力ピンを32本(16ペア）持つ。
* Shift入出力に対応するピンを以下に示す。

| Clock pin                          | Data pin                         | memo |
| ---------------------------------- | -------------------------------- | ---- |
| 0-7, 9-25, 28, 29, 32-34, 38, 39   | 0-7, 9-25, 28, 29, 32-34, 38, 39 |      |

### 2-11. Servo
* RL78/G22 Fast Prototyping BoardはServo出力ピンを31本持つ。
* Servo出力に対応するピンを以下に示す。

| Servo output pin                   | memo |
| ---------------------------------- | ---- |
|  0-7, 9-25, 28, 29, 33, 34, 38, 39 |      |

### 2-12. Stepper
* RL78/G22 Fast Prototyping BoardはStepper出力ピンを31本持つ。
* Stepper出力に対応するピンを以下に示す。

| Stepper output pin                 | memo |
| ---------------------------------- | ---- |
|  0-7, 9-25, 28, 29, 33, 34, 38, 39 |      |

### 2-13. LED
* RL78/G22 Fast Prototyping Boardは2つのLEDが実装されている。
* LEDに接続するピンを以下に示す。

| Name | pin  | memo |
| ---- | ---- | ---- |
| LED1 | 14   | -    |
| LED2 | 15   | -    |

### 2-14. User Switch
* RL78/G22 Fast Prototyping Boardは１つのユーザスイッチが実装されている。
* ユーザスイッチに接続するピンを以下に示す。

| Name | pin  | memo |
| ---- | ---- | ---- |
| SW1  | 32   | -    |
