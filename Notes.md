# Precautions when using the RL78 Arduino Library
* Below are notes when using the RL78 Arduino Library.
* For details, please check the link of each applicable product.

## Unable to upload during serial communication on Linux
* Applicable product
  * RL78/G23-64p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/issues/6) (Fixed in v.2.3.1)
  * RL78/G22 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g22_fpb/issues/6) (Fixed in v.2.2.1)

## Print.h cannot be included
* Applicable product
  * RL78/G24 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g24_fpb/issues/2) (Fixed in v.1.1.0)
  * RL78/G23-64p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/issues/4) (Fixed in v.2.3.0)
  * RL78/G22 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g22_fpb/issues/4) (Fixed in v.2.2.0)
  * RL78/G16 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g16_fpb/issues/2) (Fixed in v.1.1.0)

## All interrupt pins become input ports when attachInterrupt() is executed
* Applicable product
  * RL78/G23-64p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/issues/1) (Fixed in v.2.1.0)
  * RL78/G22 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g22_fpb/issues/1) (Fixed in v.2.1.0)
  * RL78/G15 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g15_fpb_20p/issues/1) (Fixed in v.1.2.0)

## Executing analogReference() sets a specific port to analog settings
* Applicable product
  * RL78/G24 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g24_fpb/issues/1) (Fixed in v.1.1.0)
  * RL78/G23-64p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/issues/2) (Fixed in v.2.3.0)
  * RL78/G22 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g22_fpb/issues/2) (Fixed in v.2.2.0)
  * RL78/G16 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g16_fpb/issues/1) (Fixed in v.1.1.0)

## The return value of the Random() is only 15 bits
* Applicable product
  * RL78/G15 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g15_fpb_20p/issues/2) (Fixed in v.1.2.0)

## LED doesn't blink when using the sample sketch "blink"
* Applicable product
  * RL78/G15 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g15_fpb_20p/issues/4) (Fixed in v1.2.1)

## Not change the input settings when analogRead() is called
* Applicable product
  * RL78/G24 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g24_fpb/issues/3) (Fixed in v.1.1.0)
  * RL78/G23-64p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/issues/7) (Fixed in v.2.3.2)
  * RL78/G22 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g22_fpb/issues/7) (Fixed in v.2.4.0)
  * RL78/G16 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g16_fpb/issues/4)   (Fixed in v.1.1.0)
  * RL78/G15 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g15_fpb_20p/issues/3) (Fixed in v.1.2.1)

## PWM waveform is not output when analogWrite() is called
* Applicable product
  * RL78/G23-64p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/issues/8) (Fixed in v.2.3.2)

## Some pins cannot be used as transmit pins in SoftwareSerial
* Applicable product
  * RL78/G23-128p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_128p/issues/1) (Fixed in v.1.1.0)
  * RL78/G23-64p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/issues/9) (Fixed in v.2.4.0)
  * RL78/G22 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g22_fpb/issues/8) (Fixed in v.2.4.0)

## Calling pinMode() does not allow for the digital output setting
* Applicable product
  * RL78/G24 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g24_fpb/issues/4) (Fixed in v.1.1.0)
  * RL78/G22 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g22_fpb/issues/9) (Fixed in v.2.4.0)

## Calling digitalRead() does not read the input value
* Applicable product
  * RL78/G24 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g24_fpb/issues/5) (Fixed in v.1.1.0)
  * RL78/G22 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g22_fpb/issues/10) (Fixed in v.2.4.0)

## SCL and SDA cannot be used in pinMode() and digitalRead()
* Applicable product
  * RL78/G24 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g24_fpb/issues/6) (Fixed in v.1.1.0)
  * RL78/G16 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g16_fpb/issues/5) (Fixed in v.1.1.0)

## Verify/Compile with Trigonometric functions  library will result in an error
* Applicable product
  * RL78/G15 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g15_fpb_20p/issues)

## Including certain header files causes build errors due to duplicate functions
* Applicable product
  * RL78/G24 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g24_fpb/issues/7) (Fixed in v.1.2.0)
  * RL78/G23-128p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_128p/issues/2) (Fixed in v.1.2.0)
  * RL78/G23-64p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/issues/10) (Fixed in v.2.4.1)
  * RL78/G22 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g22_fpb/issues/11) (Fixed in v.2.4.1)
  * RL78/G16 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g16_fpb/issues/6) (Fixed in v.1.2.0)
  * RL78/G15 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g15_fpb_20p/issues/6) (Fixed in v.1.2.2)

## After calling tone() and noTone(), the digital output by digitalWrite() may not be controlled properly for the pins specified by these functions
* Applicable product
  * RL78/G23-128p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_128p/issues/3) (Fixed in v.1.2.1)
  * RL78/G23-64p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/issues/11) (Fixed in v.2.6.0)
  * RL78/G22 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g22_fpb/issues/12) (Fixed in v.2.6.0)
  * RL78/G16 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g16_fpb/issues/7)
  * RL78/G15 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g15_fpb_20p/issues/7)

## When tone() is called with a specific pin, the frequency of the square wave that was previously output by tone() from another pin is not correctly maintained
* Applicable product
  * RL78/G24 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g24_fpb/issues/8)

## Overflow occurs when converting numbers with decimal points to strings of 20+ characters using the dtostrf function or the String member functions
* Applicable product
  * RL78/G24 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g24_fpb/issues/9)
  * RL78/G23-128p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_128p/issues/4)
  * RL78/G23-64p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/issues/12)
  * RL78/G22 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g22_fpb/issues/13)
  * RL78/G16 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g16_fpb/issues/8)
  * RL78/L23 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78l23_fpb/issues/1)

## Upload may fail when Arduino IDE Serial Monitor is open
* Applicable product
  * RL78/G24 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g24_fpb/issues/10)
  * RL78/G23-128p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_128p/issues/5)
  * RL78/G23-64p Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/issues/13)
  * RL78/G22 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g22_fpb/issues/14)
  * RL78/G16 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78g16_fpb/issues/9)
  * RL78/L23 Fast Prototyping Board Arduino Library
[Click here for details](https://github.com/renesas/ArduinoCore-rl78l23_fpb/issues/2)