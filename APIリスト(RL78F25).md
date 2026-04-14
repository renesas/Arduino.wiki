# はじめに
* ここでは、プラットフォーム毎に対応しているArduino APIのリストを示す
* Arduino APIのリファレンスについては以下参照
  * https://www.arduino.cc/reference/en/
* 有志が日本語訳したAPIのリファレンスについては以下参照
  * http://www.musashinodenpa.com/arduino/ref/

# APIリスト
## 1. 基本ライブラリ
### 1-01. Digital IO
* Digital-IO
  * pinMode()
  * digitalWrite()
  * digitalRead()

### 1-02. Time
* Time
  * millis()
  * delay()

### 1-03. Hardware serial
* Hardware serial
  * begin()
  * end()
  * available()
  * read()
  * write()
  * print()
  * println()

## 2. 標準ライブラリ
### 2-1. Wire
* Wire
  * begin()
  * requestFrom()
  * beginTransmission()
  * endTransmission()
  * write()
  * availableForWrite()
  * available()
  * read()
  * peek()
  * setClock()
  * flush()  

**Note:** Wireライブラリの実装では32バイトのバッファを使用しています。  
　　　そのため、通信はこの制限内で行ってください。  
　　　1回の送信で制限を超えたバイトは破棄されます。

 
### 2-2. SPI Library
* SPI Library
  * SPISettings()
  * begin()
  * beginTransaction()
  * transfer()
  * transfer16()
  * endTransaction()
  * end()
  * setBitOrder()
  * setDataMode()
  * setClockDivider()

### 2-3. CAN FD Library
* CAN FD Library
  * begin()
  * end()
  * setMode()
  * setRcvFilter()
  * write()
  * read()
  * available()
