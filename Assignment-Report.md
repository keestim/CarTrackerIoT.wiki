# Introduction
The IoT System that I developed is a Car Tracking System, which records geographical
journey data and information from the car itself. The system’s processed data can be
reviewed from a web app.

The system centers around the use of a Vehicle’s Onboard Vehicle Diagnostics (OBD)
port, specifically OBD II. This is a standardized connection, which has been required on
all vehicles manufactured in Australia and New Zealand after the 1st of January 2006
(OBDII Compatibility, 2015), and significantly earlier in other regions such as in the US,
which required OBD ports to be present on vehicles manufactured since the 1st of
January 1996. (OBDII - On-Board Diagnostic's System - Does My Car Have OBD-II?
The Connector and Communications., 2011)

Using a universal port for my system, it can work on a multitude of cars, from a
multitude of manufacturers, without needing any modifications.

The OBD port provides a wealth of information about a vehicle, from it’s ECU (engine
control unit). The ECU manages the engine, and reads all of a vehicle's sensors, which
are the source of this data.

To distinguish between and request various data from the ECU, unique PIDs are used,
with each correlating to a specific piece of data. (Electronics, n.d.)

For example engine RPM/speed has a PID of 0C and Vehicle Speed has a PID of 0D.
The output from these PIDs isn’t always the desired value.

When a PID is requested, multiple bytes of data may be sent. For RPM, 2 bytes of data
are sent, and the following formula is used to calculate the RPM:

RPM = (256 * A + B)/100 (OBD-II PIDs - Wikipedia, 2021)

Example:

Byte A: 0x09 = 9

Byte B: 0x92 = 146

(256 * 9 + 146) / 4 = 612.5

My proposed system is a Car Tracking Device, that can track vehicle data, through the
OBD port via a connected OBD reader. The reader will gather information such as
Speed and RPM.

The system will also track the location of the vehicle, via a GPS module.

The system will inform the owner of the vehicle to see where the car has been and
evaluate how the car has been driven, by reviewing the data through the web app. This
is a helpful feature in case the vehicle’s owner lent the car to someone else.

The system has access to an external API, which will return the speed limit of the
current location, which is provided by the GPS. This allows the system to keep track of if
the vehicle’s speed exceeds the speed limit, recording this information.

Lastly, the proposed system will have a set of 3 LEDs that will provide visual feedback
to the driver, regarding how “aggressive” their driving is, which is measured by the
average RPM of the car for the journey. A high average RPM correlates to “aggressive”
driving.

# Conceptual design
## Hardware Diagram:
![Hardware Diagram](https://i.imgur.com/zGa8ehh.png)

The project consists of 4 main components, these being:
### Raspberry Pi 4:
The microcomputer that runs the web server, database and python script

### GPS Module:
This gathers the longitude and latitude from GPS satellites

### LEDs:
LEDs are used to display what the current driving style is
Red = Aggressive, Yellow = Economical, Blue = Idle

### OBD Adapter:
This connects to the car’s OBD II port, and sends and received serial messages
My selected OBD interface device was a bluetooth device, which utilises a bluetooth
serial port for communication. The Raspberry PI binds the MAC address of the adapter
to /dev/rfcomm0, to interface with the device

## Software Diagram:
![Software Diagram](https://i.imgur.com/Gh8PdQ8.png)

### MariaDB:
Stores and return system data to Python and PHP code running on the web server

### Python:
Runs script that records, processes and saves connected sensor’s data

### Apache:
Runs a PHP Web App, that users access to view system data
PHP connects to Maria DB database

# Implementation:
Vehicle when connected to Car:
● USB C Cable provides Raspberry PI device with Power
● 3.5mm audio jack connects to Car’s Audio System, allowing Text to Voice messages to be heard

![Hardware Img 1](https://i.imgur.com/8beJ6d2.png)

| Description | Picture | 
| --------------- | --------------- | 
| “Idle” state LED turned on, whilst system is in action. This occurs when the recorded average engine RPM for the last 30 seconds is less than 1000 RPM | ![](https://i.imgur.com/7WsCrLp.png) | 
| “Economical” state LED turned on, whilst system is in action. This occurs when the average recorded engine RPM for the last 30 seconds is less than or equal to 2200 RPM. | ![](https://i.imgur.com/GRWCkkU.png) | 
| “Aggressive” state LED turned on, whilst system is in action. This occurs when the average recorded engine RPM for the last 30 seconds is greater than 2200 RPM. | ![](https://i.imgur.com/4ZiwEBf.png) | 

# Web App
## Home Page:
Shows the last known position of the vehicle and the start position associated with this journey.
![](https://i.imgur.com/O4uhb25.png)

## Previous Journeys:
Shows information for all journeys recorded in the system, including links to view speeding incidents (when relevant) and more detailed journey information
![](https://i.imgur.com/UFpz5Tr.png)

## Speeding Incidents:
Shows all of the speeding incidents that occur for a given journey
This page provides information such as Speed Limit for the location and the vehicle’s speed
![](https://i.imgur.com/hfJIfGy.png)

## Detailed Journey View:
Shows all of the recorded locations for the journey, a speed vs time graph and a RPM vs time graph
![](https://i.imgur.com/gYSFTLU.png)

# Resources

Information regarding reading from Raspberry Pi serial port:
* https://raspberrypi.stackexchange.com/questions/15600/reading-from-serial-port-loop
* https://gist.github.com/dpslwk/51080db152042dcbfee6
* https://stackoverflow.com/questions/17553543/pyserial-non-blocking-read-loop
Reading Bytes:
* https://stackoverflow.com/questions/31529421/weird-output-value-bvalue-r-n-python-serial-readConnecting to bluetooth OBD Adapter and Commands:
* https://github.com/huirad/rpi_obd2
OBD PIDs and Formulas:
* https://www.tutorialspoint.com/python/python_multithreading.htm
Reading Serial GPS:
* https://www.engineersgarage.com/microcontroller-projects/articles-raspberry-pi-neo-6m-gps-module-interfacing/

Python Threads:
* https://www.tutorialspoint.com/python/python_multithreading.htm

Python Locks:
* https://www.bogotobogo.com/python/Multithread/python_multithreading_Synchronization_Lock_Objects_Acquire_Release.php
Using Pins for input and output on Raspberry PI:
* https://learn.sparkfun.com/tutorials/python-programming-tutorial-getting-started-with-the-raspberry-pi/experiment-1-digital-input-and-output

Speed Limit:
* https://stackoverflow.com/questions/59185937/azure-maps-can-i-get-the-speed-limit-of-the-roads
* https://docs.microsoft.com/en-us/rest/api/maps/search/getsearchaddressreverse

PHP SQL:
* https://www.w3schools.com/php/php_mysql_connect.asp
* https://www.w3schools.com/php/php_mysql_insert.asp

Google Maps API:
* https://stackoverflow.com/questions/59338101/using-react-state-how-can-i-remove-markers-from-a-google-map-before-adding-new
* https://stackoverflow.com/questions/55351697/how-to-remove-old-map-markers-and-update-new-in-google-maps
* https://developers.google.com/maps/documentation/javascript/overview

Report References:
* Obdii.com. 2011. OBDII - On-Board Diagnostic's System - Does My Car Have OBD-II? The Connector andCommunications.. [online] Available at: <http://www.obdii.com/connector.html> [Accessed 23 April 2021].
* Plxdevices.com. 2015. OBDII Compatibility. [online] Available at: <https://www.plxdevices.com/obdii-compliant-vehicles-s/153.htm> [Accessed 23 April 2021].
* Electronics, C., n.d. OBD2 Explained - A Simple Intro (2021). [online] CSS Electronics. Available at: <https://www.csselectronics.com/screen/page/simple-intro-obd2-explained/language/en> [Accessed 23 April 2021].
* En.wikipedia.org. 2021. OBD-II PIDs - Wikipedia. [online] Available at: <https://en.wikipedia.org/wiki/OBD-II_PIDs> [Accessed 23 April 2021].