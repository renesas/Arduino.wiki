# Introduction
* The Arduino APIs corresponding to each platform are listed below.
* A reference for Arduino APIs can be found at the link below.
  * https://www.arduino.cc/reference/en/

# API List
## 1. Basic Library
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
### 1-03. Advanced IO
* Advanced IO
  * tone()
  * noTone()
  * shiftOut()
  * shiftIn()
  * shiftOutEx()
  * pulseIn()
  * pulseInLong()
### 1-04. Time
* Time
  * millis()
  * micros()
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
  * sq()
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

## 2. Standard Library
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

**Note:** The Wire library implementation uses a 32 byte buffer, therefore any communication should be within this limit.   
Å@Å@Å@Exceeding bytes in a single transmission will just be dropped.

### 2-2. Ethernet Library
* Ethernet Library
  * EthernetClient()
  * if (client)
  * EthernetServer()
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
  * peek()
  * getSocketNumber()
  * getSocketMode()
  * setNoDelayedACK()
  * getNoDelayedACK()
* Server Library
  * begin()
  * available()
  * write()
  * print()
  * println()

### 2-3. LiquidCrystal Library
* LiquidCrystal Library
  * LiquidCrystal()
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

### 2-4. Firmata Library
* Firmata Library
  * begin()
  * printVersion()
  * blinkVersion()
  * printFirmwareVersion()
  * setFirmwareVersion()
  * setFirmwareNameAndVersion()
  * sendAnalog()
  * sendDigitalPort()
  * sendString()
  * sendString()
  * sendSysex()
  * write()
  * available()
  * processInput()
  * attach()
  * detach()
  * sendValueAsTwo7bitBytes()
  * startSysex()
  * endSysex()
  * getPinMode()
  * setPinMode()
  * getPinState()
  * setPinState()
  * disableBlinkVersion()
  * parse()
  * isPasingMessage()

### 2-5. SoftwareSerial Library
* SoftwareSerial Library
  * SoftwareSerial()
  * begin()
  * end()
  * available()
  * read()
  * peek()
  * flush()
  * write()
  * print()
  * println()
  * listen()
  * isListening()
  * overflow()

### 2-6. Periodic Operation Library
* Periodic Operation Library
  * attachIntervalTimerHandler()
  * detachIntervalTimerHandler()
  * set()
  * start()
  * stop()
  * attachCyclicHandler()
  * detachCyclicHandler()
  
### 2-7. SPI Library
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

### 2-8. Power Save Library
* Power Save Library
  * setPowerManagementMode()
  * getPowerManagementMode()

### 2-9. RTC Library
* RTC Library
  * begin()
  * end()
  * setDateTime()
  * getDateTime()
  * attachAlarmHandler()
  * setAlarmTime()
  * alarmOn()
  * alarmOff()
  * attachConstantPeriodHandler ()
  * constantPeriodOn()
  * constantPeriodOff()

### 2-10. Servo Library
* Servo Library
  * attach()
  * write()
  * writeMicroseconds()
  * read()
  * attached()
  * detach()

### 2-11. Stepper Library
* Stepper Library
  * Stepper()
  * setSpeed()
  * step()

### 2-12. Utility Library
* Utility Library
  * softwareReset()
  * getResetFlag()
  * getTemperature()

### 2-13. SdFat Library
* SdFat Library
  * Please refer to the following steps
    1. Download https://github.com/greiman/SdFat/archive/refs/tags/2.2.2.zip
    2. After unzip the downloaded file, unzip doc/html.zip
    3. Open doc/SdFat.html

### 2-14. EEPROM Library
* EEPROM Library
  * read()
  * write()
  * update()
  * get()
  * put()
  * EEPROM[]
  * length()

## 3. Macro definitions for Digital Port
* See [Macro definitions for Digital Port - Reference](Macro_definitions_for_Digital_Port)  for references to each macro.
  * digitalPinToPort()
  * digitalPinToBitMask()
  * portOutputRegister()
  * portInputRegister()
  * portModeRegister()
