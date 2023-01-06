# RL78/G15-20p Fast Prototyping Board
## Description
* * RL78/G15-20p Fast Prototyping BoardはArduino-Uno互換のインターフェースピンを持つボードである。
   <a href="https://user-images.githubusercontent.com/62982027/210945039-e605f1c4-275a-45bc-9d16-1e19a69e7d31.png" target="_blank"><img src="https://user-images.githubusercontent.com/62982027/210945039-e605f1c4-275a-45bc-9d16-1e19a69e7d31.png" width="480px" target="_blank"></a>

## 1. pinlist
* RL78/G15-20p Fast Prototyping Boardのピンリストを以下に示す。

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
* RL78/G15-20p Fast Prototyping Boardの機能一覧を以下に示す。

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

* (※1) 1 Serial channel(Serial)はUSBーシリアル変換器を介してMicro-USBコネクタに接続  
* (※2) Serial1(RXD1,TXD1) channelとSPI channelは同時に使用不可
* 各機能のリファレンスは以下を参照のこと。
* [Arduino Reference - Arduino Reference](https://www.arduino.cc/reference/en/)
* [Arduino 日本語リファレンス (musashinodenpa.com)](http://www.musashinodenpa.com/arduino/ref/)

### 2-1. Digital IO
* RL78/G15-20p Fast Prototyping Boardは14本のデジタル入出力を持つ。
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

   | Digital pin | memo |
   | ----------- | ---- |
   | 0-19        |      |

### 2-2. Analog IO(Analog Input)
* RL78/G15-20p Fast Prototyping Boardは3本のアナログ入力ピンを持つ。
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

### 2-3. PWM
* RL78/G15-20p Fast Prototyping Boardは5本のPWM出力ピンを持つ。
* PWM出力を使用する場合analogWrite()でピン名、デューティを指定しPWM出力を行う。
* PWM出力パルスの周波数を変更する場合はanaglogPinFrequency()で周波数を設定した後、analogWrite()でPWM出力を行う。
* PWM出力に対応するピンを以下に示す。

| PWM output pin | memo |
| -------------- | ---- |
| 3              | -    |
| 5              | -    |
| 6              | -    |
| 9              | -    |
| 11             | -    |

### 2-4. Serial(UART)
* RL78/G15-20p Fast Prototyping BoardはSerial（UART）を1チャネル持つ。
* SerialチャネルはUSB-シリアル変換器を介してMicro-USBコネクタと接続されている。
* Serial1チャネルとSPIは同時には使用できない。
* 各チャネルのピン割り当てを以下に示す。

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
* RL78/G15-20p Fast Prototyping BoardはWire（I2C)を1チャネル持つ。
* Wire1チャネルはGrove I/F端子に接続されている。
* 各チャネルのピン割り当てを以下に示す。

| annel | Chip Select pin | Data out pin | Data in pin | Clock pin | memo                                                        |
| ----- | --------------- | ------------ | ----------- | --------- | ----------------------------------------------------------- |
| SPI   | 10              | 11           | 12          | 13        | Serial1 cannot be used simultaneously with the SPI channel. |

### 2-7. Interrupt
* 3チャネルは外部割込みピンを3本持つ。
* 外部割込み番号とピンの対応を以下に示す。

| Interrupt No. | Interrupt pin | memo |
| ------------- | ------------- | ---- |
| 0             | 0             | -    |
| 1             | 2             | -    |
| 2             | 3             | -    |

### 2-8. Tone
* RL78/G15-20p Fast Prototyping Boardはtone出力ピンを5本持つ。
* Tone出力に対応するピンを以下に示す。

| Tone output pin | memo |
| --------------- | ---- |
| 3               | -    |
| 5               | -    |
| 6               | -    |
| 9               | -    |
| 10              | -    |


### 2-9. Pulse
* RL78/G15-20p Fast Prototyping BoardはPulse入出力ピンを5本持つ。
* Pulse入出力に対応するピンを以下に示す。

| Pulse input/output pin | memo |
| ---------------- | ---- |
| 3                | -    |
| 5                | -    |
| 6                | -    |
| 9                | -    |
| 10               | -    |


### 2-10. ShiftIn/ShiftOut
* RL78/G15-20p Fast Prototyping BoardはShift入出力ピンを20本(10ペア）持つ。
* Shift入出力に対応するピンを以下に示す。

| Clock pin        | Data pin         | memo |
| ---------------- | ---------------- | ---- |
| 0-19             | 0-19             |      |

### 2-11. LED
* RL78/G15-20p Fast Prototyping Boardは2つのLEDが実装されている。
* LEDに接続するピンを以下に示す。

| Name | pin  | memo |
| ---- | ---- | ---- |
| LED1 | 7    | -    |
| LED2 | 4    | -    |

### 2-12. User Switch
* RL78/G15-20p Fast Prototyping Boardは１つのユーザスイッチが実装されている。
* ユーザスイッチに接続するピンを以下に示す。

| Name | pin  | memo |
| ---- | ---- | ---- |
| SW1  | 2    | -    |