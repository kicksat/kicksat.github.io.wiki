***Power the Board***

Board can be powered from the USB ***UNLESS*** you want to run the radio or GPS modules which require more power

Power the board from a power supply at 5v

![](https://github.com/kicksat/kicksat.github.io/blob/master/powerSupply.jpg)

or plug in a charged battery to the battery jack

![](https://github.com/kicksat/kicksat.github.io/blob/master/batteryHookup1.png)

***Install Antennas***

Before trying to talk to the radio or GPS make sure you have an antenna installed! 

The GPS needs two patch antennas

The radio needs an antenna with an SMA jack
![](https://github.com/kicksat/kicksat.github.io/blob/master/kmb%20with%20antenna.JPG)

***Flash the Bootloader***

If the bootloader is not already flashed, follow the tutorial below to flash the bootloader

[Flashing The Bootloader Tutorial](https://github.com/kicksat/kicksat.github.io/wiki/Flashing-the-Bootloader)

***Upload Code!***

Set up your Arduino to recognize KickSat boards with the tutorial below

[Setting up KickSat Arduino Boards](https://github.com/kicksat/kicksat.github.io/wiki/Setting-up-KickSat-Arduino-Boards)

Select the appropriate KickSat mainboard version

![](https://github.com/kicksat/kicksat.github.io/blob/master/arduino%20board%20selection.PNG)

Make sure your USB is plugged in and select the correct serial port

![](https://github.com/kicksat/kicksat.github.io/blob/master/port%20selection.PNG)

Then click upload! 

![](https://github.com/kicksat/kicksat.github.io/blob/master/upload!.PNG)

Your code should be ready to go!

Note: although not recommended, you can flash arduino code directly from the JTag. Simply compile your arduino file with verbose output and follow the instructions for flashing the bootloader. Paste the filepath for the .hex file instead of the bootloader.hex and uncheck erase flash before programming. 