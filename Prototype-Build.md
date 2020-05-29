* https://learn.adafruit.com/neopixels-on-raspberry-pi/overview
* https://pinout.xyz/pinout/pin12_gpio18
* https://www.jaycar.com.au/raspberry-pi-gpio-breakout-lead-and-header-for-breadboard/p/XC9042
* https://www.jaycar.com.au/clear-acrylic-enclosure-for-raspberry-pi-with-gpio-access/p/XC9004
* https://www.jaycar.com.au/digital-temperature-sensor-module/p/XC3700
* https://www.circuitbasics.com/raspberry-pi-ds18b20-temperature-sensor-tutorial/

# Hardware List
* Controller:
  * Raspberry Pi (3 Model B+)
    * NOOBs v3.3
      * [[Jaycar CAT.NO: XC9030 $24.95|https://www.jaycar.com.au/16gb-noobs-sd-card-for-raspberry-pi/p/XC9030]]
    * For Initial Setup (once configured, this is optional):
      * HDMI Cable
      * Monitor (with HDMI Port)
      * Keyboard & Mouse (any will do, but I used a cheap Logitech Wireless Combo):
        * [[Logitech MK220|https://www.logitech.com/en-au/product/wireless-combo-mk220?crid=1759]]
* Electronics:
  * Duinotech RGB LED Circular Board (WS2812)
    * [[Jaycar CAT.NO: XC4385 $17.95|https://www.jaycar.com.au/duinotech-rgb-led-circular-board/p/XC4385]]
  * Solderless Breadboard with Power and I/O Breakout Board
    * [[Jaycar CAT.NO: PB8819 $19.95|https://www.jaycar.com.au/solderless-breadboard-with-power-and-i-o-breakout-board/p/PB8819]]
    * Power Supply via External Power Source (via Xmm Socket)
  * Arduino Compatible Logic Level Converter Module (3.3V to 5V)
    * [[Jaycar CAT.NO: XC4486 $4.95|https://www.jaycar.com.au/arduino-compatible-logic-level-converter-module/p/XC4486]]
  * Under Consideration:
    * Arduino Compatible Photosensitive LDR Sensor Module
      * [[Jaycar CAT.NO: XC4446 $5.95|https://www.jaycar.com.au/arduino-compatible-photosensitive-ldr-sensor-module/p/XC4446]]
      * 3V Power, Analog Voltage OUT?
      * [[Hookup Guide?|http://www.uugear.com/portfolio/using-light-sensor-module-with-raspberry-pi/]]
    * Hand Gesture Sensor Module for Arduino
      * [[Jaycar CAT.NO: XC3742 $19.95|https://www.jaycar.com.au/hand-gesture-sensor-module-for-arduino/p/XC3742]]
      * [[Manual|https://www.jaycar.com.au/medias/sys_master/images/images/9405004152862/XC3742-manualMain.pdf]]
      * [[DataSheet|https://www.jaycar.com.au/medias/sys_master/images/images/9405004185630/XC3742-dataSheetMain.pdf]]
    * Duinotech Tri-Axis Digital Tilt Sensor
      * [[Jaycar CAT.NO: XC3732 $9.95|https://www.jaycar.com.au/duinotech-tri-axis-digital-tilt-sensor/p/XC3732]]
      * [[Hookup Guide|https://learn.sparkfun.com/tutorials/mma8452q-accelerometer-breakout-hookup-guide/all]]
* External Power Supply:
  * Powertech Plus Model MP-3842 0-36VDC 0-5A Slimline 80W Lab Power Supply
    * [[Jaycar CAT.NO: MP3842 $159.00|https://www.jaycar.com.au/0-36vdc-0-5a-slimline-80w-lab-power-supply/p/MP3842]]
    * Banana Plugs with Alligator Clips Supplied
# Raspberry Pi Setup
* Base Install using NOOBs v3.3
  * Add WiFi Access
  * Add SSH Access
* Update Run
```
sudo apt update
```
* Install Software
  * GIT
```
sudo apt install git
```
   * Python 3
```
sudo apt-get install python3-pip
sudo apt-get install python3
```
 * Install Python Modules
```
sudo pip3 install board python-dotenv pyyaml rpi_ws281x adafruit-circuitpython-neopixel
```
# Configure PI
```
sudo raspi-config
```
* 5 Interfacing Options
  * P2 SSH
  * P3 VNC
  * P4 SPI
  * P5 I2C
# Breadboard Schematics

