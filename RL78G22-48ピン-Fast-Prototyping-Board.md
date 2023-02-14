# RL78/G22-48p Fast Prototyping Board
## Description
* * RL78/G22-48p Fast Prototyping BoardはArduino-Uno互換のインターフェースピンを持つボードである。
   <a href="https://user-images.githubusercontent.com/62982027/218657680-8f3009aa-5575-4cf2-a2fa-cdde8da767a7.png" target="_blank"><img src="https://user-images.githubusercontent.com/62982027/218657680-8f3009aa-5575-4cf2-a2fa-cdde8da767a7.png" width="480px" target="_blank"></a>

## 1. pinlist
* RL78/G22-48p Fast Prototyping Boardのピンリストを以下に示す。

| RL78/G22  port Number |  Pin Name   | Arduino  Pin Number(Digital IO) | Arduino  Uno I/F | MCU  header | Grove  I/F | Analog  IO | PWM  | Serial      |   Wire   | SPI      | Interrupt | Tone | Pulse | ShiftIn/ShiftOut | LED  | User  Switch |
| :-------------------: | :---------  | :-----------------------------: | :--------------: | :---------: | :--------: | :--------: | :--: | :--------:  | :------: | :-----:  | :-------: | :--: | :---: | :--------------: | :--: | :----------: |
|          P01          |     IO0     |                0                |        〇        |     -       |     -      |     -      |  -   |    RXD1     |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P00          |     IO1     |                1                |        〇        |     -       |     -      |     -      |  -   |    TXD1     |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P140         |     IO2     |                2                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     6     |  -   |   -   |        〇        |  -   |      -       |
|          P31          |     IO3     |                3                |        〇        |     -       |     -      |     -      |  〇  |     -       |    -     |    -     |     4     |  〇  |  〇   |        〇        |  -   |      -       |
|          P120         |     IO4     |                4                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P41          |     IO5     |                5                |        〇        |     -       |     -      |     -      |  〇  |     -       |    -     |    -     |     -     |  〇  |  〇   |        〇        |  -   |      -       |
|          P10          |     IO6     |                6                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P146         |     IO7     |                7                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P30          |     IO8     |                8                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P17          |     IO9     |                9                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  〇  |  〇   |        〇        |  -   |      -       |
|          P16          |     IO10    |               10                |        〇        |     -       |     -      |     -      |  〇  |     -       |    -     |    -     |     5     |  〇  |  〇   |        〇        |  -   |      -       |
|          P13          |     IO11    |               11                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    MOSI  |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P14          |     IO12    |               12                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    MISO  |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P15          |     IO13    |               13                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    SCK   |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P62          |      -      |               14                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        | LED1 |      -       |
|          P63          |      -      |               15                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        | LED2 |      -       |
|          P75          |      -      |               16                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P74          |      -      |               17                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P73          |      -      |               18                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P72          |      -      |               19                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P71          |      -      |               20                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P70          |      -      |               21                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P50          |      -      |               22                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P51          |      -      |               23                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P12          |      -      |               24                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P11          |      -      |               25                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P22          |      -      |               26                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P21          |      -      |               27                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P130         |      -      |               28                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P40          |      -      |               29                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P124         |      -      |               30                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P123         |      -      |               31                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P137         |      -      |               32                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     0     |  -   |   -   |        〇        |  -   |      〇      |
|          P122         |      -      |               33                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P121         |      -      |               34                |        -         |     〇      |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P60          |      SCL    |               35                |        〇        |     -       |     〇     |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |
|          P61          |      SDA    |               36                |        〇        |     -       |     〇     |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |
|          P147         |      A0     |               37                |        〇        |     -       |     -      |     A0     |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P27          |      A1     |               38                |        〇        |     -       |     -      |     A1     |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P26          |      A2     |               39                |        〇        |     -       |     -      |     A2     |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P25          |      A3     |               40                |        〇        |     -       |     -      |     A3     |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P24          |      A4     |               41                |        〇        |     -       |     -      |     A4     |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P23          |      A5     |               42                |        〇        |     -       |     -      |     A5     |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        〇        |  -   |      -       |
|          P20          |      -      |              AREF               |        〇(※1)   |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |
|          VDD          |      -      |              IOREF              |        〇        |     -       |     〇     |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |
|         RESET         |      -      |              RESET              |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |
|           -           |      -      |               3V3               |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |
|           -           |      -      |               5V                |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |
|          GND          |      -      |               GND               |        〇        |     -       |     〇     |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |
|           -           |      -      |               VIN               |        〇        |     -       |     -      |     -      |  -   |     -       |    -     |    -     |     -     |  -   |   -   |        -         |  -   |      -       |

(※1) 外部リファレンス電圧供給端子

## 2. Functions
* RL78/G22-48p Fast Prototyping Boardの機能一覧を以下に示す。

| No.  |      Name       |              Function              |
| :--: | :-------------: | :--------------------------------: |
|  1   |   Digital IO    |    14 Digital Input/output pins    |
|  2   |    Analog IO    |        6 Analog Input pins         |
|  3   |       PWM       |         3 PWM Output pins          |
|  4   |  Serial(UART)   |  1 Serial(UART) channels(※1)      |
|  5   |    Wire(I2C)    |      0 Wire(I2C) channels          |
|  6   |       SPI       |         1 SPI channels             |
|  7   |    Interrupt    |          4 Interrupt pins          |
|  8   |      Tone       |         4 Tone Output pins         |
|  9   |      Pulse      |     4 Pulse Input/Output pins      |
|  10  | ShiftIn/ShitOut |  40(20pair) shiftIn/ShiftOut pins  |
|  11  |       LED       | 2 on Board LED (pin 14 and pin 15) |
|  12  |   User Switch   |  1 on Board User Switch (pin 2)    |

* (※1) 1 Serial channel(Serial)はUSBーシリアル変換器を介してMicro-USBコネクタに接続  
* (※2) Serial1(RXD1,TXD1) channelとSPI channelは同時に使用不可
* 各機能のリファレンスは以下を参照のこと。
* [Arduino Reference - Arduino Reference](https://www.arduino.cc/reference/en/)
* [Arduino 日本語リファレンス (musashinodenpa.com)](http://www.musashinodenpa.com/arduino/ref/)

### 2-1. Digital IO
* RL78/G22-48p Fast Prototyping Boardは14本のデジタル入出力を持つ。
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

   |  Digital pin  | memo |
   | ------------- | ---- |
   | 0-13          |      |

### 2-2. Analog IO(Analog Input)
* RL78/G22-48p Fast Prototyping Boardは6本のアナログ入力ピンを持つ。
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
* RL78/G22-48p Fast Prototyping Boardは3本のPWM出力ピンを持つ。
* PWM出力を使用する場合analogWrite()でピン名、デューティを指定しPWM出力を行う。
* PWM出力パルスの周波数を変更する場合はanaglogPinFrequency()で周波数を設定した後、analogWrite()でPWM出力を行う。
* PWM出力に対応するピンを以下に示す。

| PWM output pin | memo |
| -------------- | ---- |
| 3, 5, 10       | -    |

### 2-4. Serial(UART)
* RL78/G22-48p Fast Prototyping BoardはSerial（UART）を1チャネル持つ。
* 各チャネルのピン割り当てを以下に示す。

| Channel | Transmit pin | Receive pin | memo                                                                        |
| ------- | ------------ | ----------- | --------------------------------------------------------------------------- |
| Serial1 | 1            | 0           | Serial1 cannot be used simultaneously with the SPI channel.                 |


### 2-5. Wire(I2C)
* The RL78/G22-48p Fast Prototyping BoardはWire（I2C)を0チャネル持つ。
* 各チャネルのピン割り当てを以下に示す。

| Channel | Data pin | Clock pin | memo                          |
| ------- | -------- | --------- | ----------------------------- |
| Wire    | -        | -         | -                             |

### 2-6. Interrupt
* 4チャネルは外部割込みピンを4本持つ。
* 外部割込み番号とピンの対応を以下に示す。

| Interrupt No. | Interrupt pin  | memo |
| ------------- | -------------- | ---- |
| 0             | 32             | -    |
| 4             | 3              | -    |
| 5             | 5              | -    |
| 6             | 1              | -    |

### 2-7. Tone
* RL78/G22-48p Fast Prototyping Boardはtone出力ピンを3本持つ。
* Tone出力に対応するピンを以下に示す。

| Tone output pin | memo |
| --------------- | ---- |
| 3               | -    |
| 5               | -    |
| 9               | -    |
| 10              | -    |


### 2-8. Pulse
* RL78/G22-48p Fast Prototyping BoardはPulse入出力ピンを3本持つ。
* Pulse入出力に対応するピンを以下に示す。

| Pulse input/output pin | memo |
| ---------------------- | ---- |
| 3                      | -    |
| 5                      | -    |
| 9                      | -    |
| 10                     | -    |


### 2-9. ShiftIn/ShiftOut
* RL78/G22-48p Fast Prototyping BoardはShift入出力ピンを40本(20ペア）持つ。
* Shift入出力に対応するピンを以下に示す。

| Clock pin        | Data pin         | memo |
| ---------------- | ---------------- | ---- |
| 0-34, 37-42      | 0-34, 37-42      |      |

### 2-10. LED
* RL78/G22-48p Fast Prototyping Boardは2つのLEDが実装されている。
* LEDに接続するピンを以下に示す。

| Name | pin  | memo |
| ---- | ---- | ---- |
| LED1 | 14   | -    |
| LED2 | 15   | -    |

### 2-11. User Switch
* RL78/G22-48p Fast Prototyping Boardは１つのユーザスイッチが実装されている。
* ユーザスイッチに接続するピンを以下に示す。

| Name | pin  | memo |
| ---- | ---- | ---- |
| SW1  | 32   | -    |