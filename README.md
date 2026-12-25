# solartracker
Dual-axis solar tracker that uses light sensors and a servo motor to keep a solar panel facing the sun for more energy output.
Solar Tracker

An electrical final-year project that automatically turns a solar panel to follow the sun, so it collects more energy than a fixed panel.

Overview

A fixed solar panel only captures sunlight efficiently for part of the day. This project uses light-dependent resistors (LDRs) to detect where the sun is brightest and drives servo motors to point the panel toward it.

Components
[Microcontroller, e.g. Arduino Uno]
[Number] LDR sensors
[Number] servo motors
[Solar panel rating]
[Any other parts, such as a voltage sensor or relay]
How it works
The LDRs measure light intensity from different directions.
The microcontroller compares the readings.
It adjusts the servos until the panel faces the brightest point.
Setup
Connect the sensors and servos to the microcontroller as shown in [circuit diagram file].
Upload the code in [code folder or file].
Power the system and check that the panel tracks the sun.
