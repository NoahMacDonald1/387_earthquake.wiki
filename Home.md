Welcome to the 387_earthquake wiki/report!

# What is This Project?
In this project, I use an Arduino Uno R3 and some analog vibration sensors to detect some vibrations on my desk. I think it's fun to call them earthquakes. The detected vibrations are then passed into an ADC and output onto an LCD screen.
### Demonstration
[https://youtu.be/SI1GdktkDMc](https://youtu.be/SI1GdktkDMc)

# The Arduino
I used a clone of an Arduino Uno R3, made by Elegoo. It uses the exact same components as a genuine Uno R3 so I had no compatibility issues. I cannot say the same about other copy boards, so tread carefully if you don't plan on using a genuine Arduino.
### Pins Used
The LCD screen used digital pins 13-7, the LEDs used digital pins 4 and 2, and the vibrations sensors used analog pins A4 & A5.
### What's an ADC?
ADC is short for Analog to Digital Converter. It maps an input analog voltage to a 10 bit integer, meaning it outputs a number in the range of 0 to 1023. The Atmega 328p (the microprocessor controlling every Uno) has an ADC built in, and it's fairly easy to utilize if you're using the Arduino IDE. Unfortunately, this project uses an AVR toolchain, so we don't get such luxury.

# What's an AVR Toolchain?
An AVR Toolchain is a method for us to "speak" directly with a microprocessor. In the case of the Arduino Uno, we bypass the Arduino IDE and directly flash the memory of the Atmega 328p with our code. This gives us much greater control over the chip, allowing us to do things the IDE won't. I used WinAVR for this project.
