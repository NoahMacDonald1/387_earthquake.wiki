Welcome to the 387_earthquake wiki/report!

# What is This Project?
In this project, I use an Arduino Uno R3 and some analog vibration sensors to detect some vibrations on my desk. I think it's fun to call them earthquakes. The detected vibrations are then passed into an ADC and output onto an LCD screen.
### Demonstration
[https://youtu.be/SI1GdktkDMc](https://youtu.be/SI1GdktkDMc)

# The Arduino
![An Elegoo clone of an Arduino R3](https://m.media-amazon.com/images/S/aplus-seller-content-images-us-east-1/ATVPDKIKX0DER/A2WWHQ25ENKVJ1/869c9f69-930f-4356-ab11-b4248f2062da._CR0,0,970,600_PT0_SX970__.jpg)

I used a clone of an Arduino Uno R3, made by [Elegoo](https://www.amazon.com/ELEGOO-Board-ATmega328P-ATMEGA16U2-Compliant/dp/B01EWOE0UU/ref=sr_1_4?dchild=1&keywords=elegoo+uno&qid=1618193304&sr=8-4). It uses the exact same components as a genuine Uno R3 so I had no compatibility issues. I cannot say the same about other copy boards, so tread carefully if you don't plan on using a genuine Arduino.
### Pins Used
The LCD screen used digital pins 13-7, the LEDs used digital pins 4 and 2, and the vibration sensors used analog pins A4 & A5.
All items except the LEDs were  also connected to the 5V Vcc pin.

### What's an ADC?
ADC is short for Analog to Digital Converter. It maps an input analog voltage to a 10 bit integer, meaning it outputs a number in the range of 0 to 1023. The Atmega 328p (the microprocessor controlling every Uno) has an ADC built in, and it's fairly easy to utilize if you're using the Arduino IDE. Unfortunately, this project uses an AVR toolchain, so we don't get such luxury.

# What's an AVR Toolchain?
An AVR Toolchain is a method for us to "speak" directly with a microprocessor. In the case of the Arduino Uno, we bypass the Arduino IDE and directly flash the memory of the Atmega 328p with our code. This gives us much greater control over the chip, allowing us to do things the IDE won't. I used WinAVR for this project.

# How to Use this Project
In these instructions, I make the following assumptions: WinAVR installed, can launch Python from within the shell. I also assume you can change some python script, if necessary. Arduino IDE is installed.
1. Download all the included files. Place them in their own folder somewhere in your computer.
2. Move HD44780.c, HD44780.h, HD44780_Settings.h, and a copy of IO_Macros.h into another folder within the original one. Name this folder libLCD.
3. Build your circuit, following the guide below.
4. Plug your Arduino in, and use the Arduino IDE to find which COM port it's on.
5. Edit the python script to match your COM port, if necessary. 
6. In sh.exe, navigate to where you placed your project folder.
7. Use the following command: py compile_script.py 4
8. If the sensors give some noisy readings, press firmly until the screen shows a reading of 0.

# How to build this project
My demonstration video doesn't do a good job of showing how this project is built. These instructions should clarify.
## The LCD
![An LCD screen](https://www.makerguides.com/wp-content/uploads/2019/07/16x2-character-lcd-arduino-tutorial.jpg)
1. Connect the 5V pin and a GND pin from your Arduino to your breadboard.
2. Connect a 220 Ohm resistor to the 5V and pin 15 of the LCD, a +5V to pin 2 of the LCD, and a +5V to the potentiometer.
3. Connect GND to pins 1 and 16 of the LCD, and to the potentiometer.
4. Connect: LCD pin D7 to Arduino pin 13, LCD D6 to Arduino 12, LCD D5 to Arduino 11, LCD D4 to Arduino 10. LCD E to Arduino 9, LCD RW to Arduino 8, LCD RS to Arduino 7.
5. Connect the potentiometer output to LCD pin V0. 
## The LEDs
1. Connect a 220 Ohm resistor to Arduino digital pin 4.
2. Place the longer pin of the LED in series with the resistor.
3. Connect the shorter pin of the LED to GND.
4. Repeat these steps for the second, except connect it to digital pin 2.
## The Vibration Sensors
![A piezoelectric vibration sensor](https://www.phippselectronics.com/wp-content/uploads/2020/06/PHI1072022-Ceramic-Analog-Piezo-Vibration-Sensor-Module-01.jpg)
1. Connect the head of the sensor to the PCB, using the screw-in connectors.
1. Connect the S pin to Arduino analog pin A4 (or A5 for the second)
2. Connect the + pins to 5V, and the - pins to GND.
3. I found it helpful to tape the heads of the vibration sensors to the table.

# Configuring the Code
I made the code easy to read, so it's easy if you want to make some light changes. For example, you can easily change the thresholds to toggle the LEDs. You can also easily change the pins the vibration sensors are connected to, provided the pin is still analog. All you do is update what pins they use in the declarations at the top, and the calls of the read_adc function to match. 

# Additional Readings
I used the following links for help in understanding and configuring the Atmega 328p's ADC.

[https://hekilledmywire.wordpress.com/2011/03/16/using-the-adc-tutorial-part-5/](https://hekilledmywire.wordpress.com/2011/03/16/using-the-adc-tutorial-part-5/)

[http://reefwingrobotics.blogspot.com/2019/09/programming-atmega328p-adc-registers.html](http://reefwingrobotics.blogspot.com/2019/09/programming-atmega328p-adc-registers.html)