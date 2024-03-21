# RL78/G23-64p Fast Prototyping Board
## Description
* RL78/G23-64p Fast Prototyping BoardはArduino-Uno互換のインターフェースピンを持つボードである。
   <a href="https://github.com/renesas/Arduino/wiki/data/e_008_arduino_pin assignments.png" target="_blank"><img src="https://github.com/renesas/Arduino/wiki/data/e_008_arduino_pin assignments.png" width="480px" target="_blank"></a>

## 1. pinlist
* RL78/G23-64p Fast Prototyping Boardのピンリストを以下に示す。

| RL78/G23  port Number |  Pin Name   | Arduino  Pin Number(Digital IO) | Arduino  Uno I/F | MCU  header | Grove  I/F | Analog  IO | PWM(※5)  | Serial(※4) |   Wire    | SPI(※4) | Interrupt | Tone(※5) | Pulse | ShiftIn/ShiftOut | Servo(※5) | Stepper | LED  | User  Switch |
| :-------------------: | :---------  | :-----------------------------: | :--------------: | :---------: | :--------: | :--------: | :-------: | :---------: | :-------: | :------: | :-------: | :-------: | :---: | :--------------: | :--------: | :-----: | :--: | :----------: |
|          P03          |     IO0     |                0                |        〇        |             |     -      |     -      |     -     |    RXD1     |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P02          |     IO1     |                1                |        〇        |             |     -      |     -      |     -     |    TXD1     |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P43          |     IO2     |                2                |        〇        |             |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P42          |     IO3     |                3                |        〇        |             |     -      |     -      |     〇    |     -       |     -     |    -     |     -     |     〇    |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P77          |     IO4     |                4                |        〇        |             |     -      |     -      |     -     |     -       |     -     |    -     |     0     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P41          |     IO5     |                5                |        〇        |             |     -      |     -      |     〇    |     -       |     -     |    -     |     -     |     〇    |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P31          |     IO6     |                6                |        〇        |             |     -      |     -      |     〇    |     -       |     -     |    -     |     1     |     〇    |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P76          |     IO7     |                7                |        〇        |             |     -      |     -      |     -     |     -       |     -     |    -     |     2     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P73          |     IO8     |                8                |        〇        |             |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P06          |     IO9     |                9                |        〇        |             |     -      |     -      |     〇    |     -       |     -     |    -     |     -     |     〇    |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P05          |    IO10     |               10                |        〇        |             |     -      |     -      |     〇    |     -       |     -     |   SS     |     -     |     〇    |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P51          |    IO11     |               11                |        〇        |             |     -      |     -      |     〇    |     -       |     -     |   MOSI   |     3     |     〇    |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P50          |    IO12     |               12                |        〇        |             |     -      |     -      |     -     |     -       |     -     |   MISO   |     4     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P30          |    IO13     |               13                |        〇        |             |     -      |     -      |     -     |     -       |     -     |   SCK    |     5     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P40          |      -      |               14                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|          P52          |      -      |               15                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   | LED2 |      -       |
|          P53          |      -      |               16                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   | LED1 |      -       |
|          P54          |      -      |               17                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P55          |      -      |               18                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P70          |      -      |               19                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P71          |      -      |               20                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P72          |      -      |               21                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P74          |      -      |               22                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P75          |      -      |               23                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|         P121          |      -      |               24                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|         P122          |      -      |               25                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|         P137          |      -      |               26                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     6     |     -     |  〇   |        〇        |     -      |    -    |  -   |     SW1      |
|         P123          |      -      |               27                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|         P124          |      -      |               28                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|         P120          |      -      |               29                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P04          |      -      |               30                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P17          |      -      |               31                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P16          |      -      |               32                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P15          |      -      |               33                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P14          |      -      |               34                |        -         |     〇      |     -      |     -      |     -     |    RXD2     |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P13          |      -      |               35                |        -         |     〇      |     -      |     -      |     -     |    TXD2     |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P12          |      -      |               36                |        -         |     〇      |     -      |     -      |     -     |  TXD0(※1)  |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P11          |      -      |               37                |        -         |     〇      |     -      |     -      |     -     |  RXD0(※1)  |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P10          |      -      |               38                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|         P146          |      -      |               39                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|         P147          |      -      |               40                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P21          |      -      |               41                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|         P130          |      -      |               42                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P01          |      -      |               43                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P00          |      -      |               44                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|         P141          |      -      |               45                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|         P140          |      -      |               46                |        -         |     〇      |     -      |     -      |     -     |     -       |     -     |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P60          |     SCL     |               47                |        〇        |             |     -      |     -      |     -     |     -       |   SCL0    |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|          P61          |     SDA     |               48                |        〇        |             |     -      |     -      |     -     |     -       |   SDA0    |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|          P62          |      -      |               49                |        -         |             |     〇     |     -      |     -     |     -       | SCL1(※2) |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|          P63          |      -      |               50                |        -         |             |     〇     |     -      |     -     |     -       | SDA1(※2) |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|          P22          |     A0      |               51                |        〇        |             |     -      |     A0     |     -     |     -       |    -      |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P23          |     A1      |               52                |        〇        |             |     -      |     A1     |     -     |     -       |    -      |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P24          |     A2      |               53                |        〇        |             |     -      |     A2     |     -     |     -       |    -      |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P25          |     A3      |               54                |        〇        |             |     -      |     A3     |     -     |     -       |    -      |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P26          |     A4      |               55                |        〇        |             |     -      |     A4     |     -     |     -       |    -      |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|          P27          |     A5      |               56                |        〇        |             |     -      |     A5     |     -     |     -       |    -      |    -     |     -     |     -     |  〇   |        〇        |     〇     |    〇   |  -   |      -       |
|           -           |      -      |              IOREF              |        〇        |             |     -      |     -      |     -     |     -       |    -      |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|         RESET         |      -      |              RESET              |        〇        |             |     -      |     -      |     -     |     -       |    -      |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|           -           |      -      |               3V3               |        〇        |             |     -      |     -      |     -     |     -       |    -      |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|           -           |      -      |               5V                |        〇        |             |     -      |     -      |     -     |     -       |    -      |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|          GND          |      -      |               GND               |        〇        |             |     -      |     -      |     -     |     -       |    -      |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|           -           |      -      |               VIN               |        〇        |             |     -      |     -      |     -     |     -       |    -      |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |
|          P20          |      -      |               REF               |        〇        |             |     -      |  〇(※3)   |     -     |     -       |    -      |    -     |     -     |     -     |  -    |        -         |     -      |    -    |  -   |      -       |

* (※1) USB-Serial 変換器に接続
* (※2) Grove コネクタに接続
* (※3) 外部リファレンス電圧供給端子
* (※4) Serial1(RXD1,TXD1) channelとSPI channelは同時に使用不可
* (※5) PWM、Tone、Servo のいずれか 1 つのみ使用可能

## 2. Functions
* RL78/G23-64p Fast Prototyping Boardの機能一覧を以下に示す。

| No.  |      Name       |              Function              |
| :--: | :-------------: | :--------------------------------: |
|  1   |   Digital IO    |    49 Digital Input/output pins    |
|  2   |    Analog IO    |        6 Analog Input pins         |
|  3   |       PWM       |         6 PWM Output pins(※4)     |
|  4   |  Serial(UART)   |  3 Serial(UART) channels(※1)(※3) |
|  5   |    Wire(I2C)    |      2 Wire(I2C) channels(※2)     |
|  6   |       SPI       |         1 SPI channels(※3)        |
|  7   |    Interrupt    |          7 Interrupt pins          |
|  8   |      Tone       |         6 Tone Output pins(※4)    |
|  9   |      Pulse      |     49 Pulse Input/Output pins     |
|  10  | ShiftIn/ShitOut |  49(24pair) shiftIn/ShiftOut pins  |
|  11  |      Servo      |       48 Servo Output pins(※4)    |
|  12  |      Stepper    |       48 Stepper Output pins       |
|  13  |       LED       | 2 on Board LED (pin 15 and pin 16) |
|  14  |   User Switch   |  1 on Board User Switch (pin 26)   |

* (※1) 1 Serial channel(Serial)はUSBーシリアル変換器を介してMicro-USBコネクタに接続  
* (※2) 1 Wire channel(Wire1) は Grove コネクタに接続
* (※3) Serial1(RXD1,TXD1) channelとSPI channelは同時に使用不可
* (※4) PWMとToneとServoは同時に使用不可
* 各機能のリファレンスは以下を参照のこと。
* [Arduino Reference - Arduino Reference](https://www.arduino.cc/reference/en/)
* [Arduino 日本語リファレンス (musashinodenpa.com)](http://www.musashinodenpa.com/arduino/ref/)

### 2-1. Digital IO
* RL78/G23-64p Fast Prototyping Boardは49本のデジタル入出力を持つ。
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
   | 0-13, 15-26, 29-40, 42-46, 51-56 |      |

### 2-2. Analog IO(Analog Input)
* RL78/G23-64p Fast Prototyping Boardは6本のアナログ入力ピンを持つ。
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
| A2               | -    |
| A3               | -    |
| A4               | -    |
| A5               | -    |

### 2-3. PWM
* RL78/G23-64p Fast Prototyping Boardは6本のPWM出力ピンを持つ。
* PWM出力を使用する場合analogWrite()でピン名、デューティを指定しPWM出力を行う。
* PWM出力パルスの周波数を変更する場合はanaglogWriteFrequency()で周波数を設定した後、analogWrite()でPWM出力を行う。
* PWM出力に対応するピンを以下に示す。

| PWM output pin | memo |
| -------------- | ---- |
| 3              | -    |
| 5              | -    |
| 6              | -    |
| 9              | -    |
| 10             | -    |
| 11             | -    |

### 2-4. Serial(UART)
* RL78/G23-64p Fast Prototyping BoardはSerial（UART）を３チャネル持つ。
* SerialチャネルはUSB-シリアル変換器を介してMicro-USBコネクタと接続されている。
* Serial1チャネルとSPIは同時には使用できない。
* 各チャネルのピン割り当てを以下に示す。

| Channel | Transmit pin | Receive pin | memo                                                                        |
| ------- | ------------ | ----------- | --------------------------------------------------------------------------- |
| Serial  | 36           | 37          | Connect to Micro USB port via USB-Serial Converter when J13 is open-circuit |
| Serial1 | 1            | 0           | Serial1 cannot be used simultaneously with the SPI channel.                 |
| Serial2 | 35           | 34          | -                                                                           |

### 2-5. Wire(I2C)
* RL78/G23-64p Fast Prototyping BoardはWire（I2C)を2チャネル持つ。
* Wire1チャネルはGrove I/F端子に接続されている。
* 各チャネルのピン割り当てを以下に示す。

| Channel | Data pin | Clock pin | memo                          |
| ------- | -------- | --------- | ----------------------------- |
| Wire    | 48       | 47        | -                             |
| Wire1   | 50       | 49        | Connected to Grove interface. |

### 2-6. SPI
* RL78/G23-64p Fast Prototyping BoardはSPIを1チャネル持つ。
* SPIチャネルはSerial1チャネルと同時には使用できない。
* 各チャネルのピン割り当てを以下に示す。

| Channel | Chip Select pin | Data out pin | Data in pin | Clock pin | memo                                                        |
| ------- | --------------- | ------------ | ----------- | --------- | ----------------------------------------------------------- |
| SPI     | 10              | 11           | 12          | 13        | Serial1 cannot be used simultaneously with the SPI channel. |

### 2-7. Interrupt
* ３チャネルは外部割込みピンを7本持つ。
* 外部割込み番号とピンの対応を以下に示す。

| Interrupt No. | Interrupt pin | memo |
| ------------- | ------------- | ---- |
| 0             | 4             | -    |
| 1             | 6             | -    |
| 2             | 7             | -    |
| 3             | 11            | -    |
| 4             | 12            | -    |
| 5             | 13            | -    |
| 6             | 26            | -    |

### 2-8. Tone
* RL78/G23-64p Fast Prototyping Boardはtone出力ピンを6本持つ。
* Tone出力に対応するピンを以下に示す。

| Tone output pin | memo |
| --------------- | ---- |
| 3               | -    |
| 5               | -    |
| 6               | -    |
| 9               | -    |
| 10              | -    |
| 11              | -    |

### 2-9. Pulse
* RL78/G23-64p Fast Prototyping BoardはPulse入出力ピンを52本持つ。
* Pulse入出力に対応するピンを以下に示す。

| Pulse input/output pin            | memo |
| --------------------------------- | ---- |
|  0-13, 15-26, 29-40, 42-46, A0-A5 |      |

### 2-10. ShiftIn/ShiftOut
* RL78/G23-64p Fast Prototyping BoardはShift入出力ピンを49本(24ペア）持つ。
* Shift入出力に対応するピンを以下に示す。

| Clock pin                        | Data pin                         | memo |
| -------------------------------- | -------------------------------- | ---- |
| 0-13, 15-26, 29-40, 42-46, A0-A5 | 0-13, 15-26, 29-40, 42-46, A0-A5 |      |

### 2-11. Servo
* RL78/G23-64p Fast Prototyping BoardはServo出力ピンを48本持つ。
* Servo出力に対応するピンを以下に示す。

| Servo output pin                  | memo |
| --------------------------------- | ---- |
|  0-13, 15-25, 29-40, 42-46, A0-A5 |      |

### 2-12. Stepper
* RL78/G23-64p Fast Prototyping BoardはStepper出力ピンを48本持つ。
* Stepper出力に対応するピンを以下に示す。

| Stepper output pin                | memo |
| --------------------------------- | ---- |
|  0-13, 15-25, 29-40, 42-46, A0-A5 |      |

### 2-13. LED
* RL78/G23-64p Fast Prototyping Boardは2つのLEDが実装されている。
* LEDに接続するピンを以下に示す。

| Name | pin  | memo |
| ---- | ---- | ---- |
| LED1 | 16   | -    |
| LED2 | 15   | -    |

### 2-14. User Switch
* RL78/G23-64p Fast Prototyping Boardは１つのユーザスイッチが実装されている。
* ユーザスイッチに接続するピンを以下に示す。

| Name | pin  | memo |
| ---- | ---- | ---- |
| SW1  | 26   | -    |
