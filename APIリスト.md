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
### 1-02. Analog IO
* Analog IO
  * analogReference()
  * analogRead()
  * analogWrite()
  * analogWriteFrequency()
  * analogWritePinFrequency()
### 1-03. Advanced IO
* Advanced IO
  * tone()
  * noTone()
  * shiftOut()
  * shiftIn()
  * shitOutEx()
  * pulseIn()
### 1-04. Time
* Time
  * millis()
  * delay()
  * delayMicroseconds()
### 1-05. Math
* Math
  * min()
  * max()
  * abs()
  * constrain()
  * map()
  * pow()
  * sqrt()
### 1-06. Trigonometry
* Trigonometry
  * sin()
  * cos()
  * tan()
### 1-07. Random Numbers
* Random Numbers
  * randomSeed()
  * random()
### 1-08. Bits and Bytes Operation
* Bits and Bytes Operation
  * lowByte()
  * highByte()
  * bitRead()
  * bitWrite()
  * bitSet()
  * bitClear()
  * bit()
### 1-09. Interrupt
* Interrupt
  * attachInterrupt()
  * detachInterrupt()
  * inturrupts()
  * noInterrupts()
### 1-10. Hardware serial
* Hardware serial
  * begin()
  * end()
  * available()
  * read()
  * peek()
  * flush()
  * write()
  * print()
  * println()
  * availableForWrite()
  * availableForRead()

### 1-11. SD Library File class
* SD Library File class
  * close()
  * available()
  * read()
  * write()
  * flush()
  * position()
  * seek()
  * print()
  * println()
  * size()
  * name()
  * isDirectory()
  * openNextFile()
  * rewindDirectory()

### 1-12. SD Library SD class
* SD Library SD class
  * begin()
  * exists()
  * mkdir()
  * open()
  * remove()
  * rmdir()

### 1-13. RTC Library
* RTC Library
  * begin()
  * end()
  * setDateTime()
  * getDateTime()
  * attachAlarmHandler()
  * setAlarmTime()
  * alarmOn()
  * alarmOff()
  * attachConstantPeriodHandler()
  * constantPeriodOn()
  * constantPeriodOff()

### 1-14. Stepper Library

* Stepper Library
  * Stepper()
  * setSpeed()
  * step()

### 1-15. Servo Library

* Servo Library
  * attach()
  * write()
  * writeMicoroseconds()
  * read()
  * attached()
  * detach()

### 1-16. Power Management Library
* Power Management Library
  * setPowerManagementMode()
  * getPowerManagementMode()

### 1-17. Utility library
* PowerManagement Library
  * softwareReset()
  * getResetFlag()
  * getTemperature()

### 1-18. Ethernet Library
* Ethernet Library
  * begin()
  * setRstPin()
  * setCsPin()
  * init()
  * softreset()
  * hardreset()
  * maintain()
  * WoL()
  * phyMode()
  * phyState()
  * link()
  * linkReport()
  * speed()
  * speedReport()
  * duplex()
  * duplexReport()
  * setRtTimeOut()
  * getRtTimeOut()
  * setRtCount()
  * getRtCount()
  * macAddress()
  * macAddressReport()
  * setHostname()
  * localIP()
  * subnetMask()
  * gatewayIP()
  * dnsServerIP()
  * IPAddress()
* Client Library
  * connected()
  * connect()
  * remoteIP()
  * remoteMAC()
  * write()
  * print()
  * println()
  * available()
  * read()
  * flush()
  * stop()
* Server Library
  * begin()
  * available()
  * write()
  * print()
  * println()

### 1-19. LiquidCrystal Library
* LiquidCrystal Library
  * begin()
  * clear()
  * home()
  * setCursor()
  * write()
  * print()
  * cursor()
  * noCursor()
  * blink()
  * noBlink()
  * display()
  * noDisplay()
  * scrollDisplayLeft()
  * scrollDisplayRight()
  * autoscroll()
  * noAutoscroll()
  * leftToRight()
  * rightToLeft()
  * createChar()