The basic FPT helps us test some of the components on the flight boards to check if they are working correctly. The flight board radio, SD card, IMU, watchdog, and battery readings (battery voltage, battery current, and charging current) are all checked with this sketch. 

**Handling the Flight Board**

Before power the flight boards for testing, make sure the radio and GPS antennas are connected. This will protect the components on the board and help them work properly. Since we are testing the radio, make sure to power the board with a battery or a power supply set to 8V. Once the battery or power supply is connected the board will be powered. Also make sure to insert a microSD Card to the board.

**Uploading the Code**

The Basic FPT code is in FlightSoftware/KickSat-2/FPT. Download this code along with the BattHandler, IMUHandler, RadioHead, and RTCCounter libraries in our library repo. Make sure you also have the SDFat library installed in your Arduino IDE. To properly interface with KMB, download the boards from Arduino IDE's board manager (refer to the "Setting up KickSat Arduino Boards" page in our wiki for more inofrmation). Once the libraries and boards are setup, select the board you want to upload to in Tools->Board,plug the flight board to your computer, select the port, and upload the code.
**Be careful:** This test is setup for the KMB-23 boards, which have the necessary hardware to prevent a power surge to your computer's USB ports. If you are not using another board, check whether a diode or a fuse is placed by the USB port on the board. If its a fuse, do not power the board externally while uploading code. Upload the code, unplug the board from your computer, and then power the board through a battery or power supply. 

**The Code Output**

Once the code is running, open up the serial monitor. The code runs a loop where it checks the battery, IMU, SD Card, and Radio one at a time. The watchdog is also toggled once a second while this loop runs. Each component will output different messages to the serial monitor, showing whether they are working or not.

_WDT_ :
The watchdog timer is toggled every second, preventing it from resetting the system. When the WDT is toggled, a message saying "Toggled WDT" will be printed to the serial monitor. If working properly, this message should appear every second.

_Battery_ :
The battery test checks the battery voltage, battery current, and the charging current for the battery. These readings are done by the BattHandler library. If working correctly, these 3 values will be printed through serial. Battery voltage readings are typically around 8V when using the battery to power the board. 

_IMU_ :
The IMU collects 9 values from its accelerometer, gyroscope, and magnetometer. If working properly, these 9 values will be printed through serial and will change depending on the board's orientation. If all 9 values are about 0, it usually indicates the IMU wasn't initialized properly. 

_SD Card_ :
The SD Card is written to once every loop, into a file called "TestSD.txt". All the contents in this file are then printed through Serial. You should see a "Writing to SD Card...done" message after successful writing, followed by the contents of the SD file after a successful read. If either read or write fails, a "Couldn't open TestSD.txt" message will appear. 

_Radio_ :
The Radio will chirp once every loop. The radio status byte will be printed, and is typically 0x20. A 0x00 or 0xFF status byte usually indicates the radio wasn't initialized. The amount of packets that have been sent is also being tracked, and the current packet number will also be printed if the radio is working properly. If using a battery to power the board, you can check whether packets are being sent by using a Software Defined Radio and observing the chirp at 437.5MHz, or by connecting an ammeter in series with the battery and observing the current draw, which should be a few hundred mA. Power supplies also display the current draw, so that value can also be used to check the functionality of the radio.
