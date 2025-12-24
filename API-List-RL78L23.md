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

## 3. Macro definitions for Digital Port
* See [Macro definitions for Digital Port - Reference](Macro_definitions_for_Digital_Port)  for references to each macro.
  * digitalPinToPort()
  * digitalPinToBitMask()
  * portOutputRegister()
  * portInputRegister()
  * portModeRegister()
