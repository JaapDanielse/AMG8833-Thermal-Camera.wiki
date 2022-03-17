# AMG8833 Thermal Camera



### AMG8833 Module
The AMG8833 Grid-EYE is a low cost infrared sensor array developed by Panasonic.
For use with microcontrollers it is integrated in a module with level shifters and voltage regulator allowing 3 - 5v power and data.

The sensor has only 64 (8x8) pixels, which is not much but enough for experiments and simple use ant it is cheap.
I bought my module from Aliexpress for around $25,- similar modules are available from Sparkfun and Adafruit although a bit more expensive.

 ![AMG8833 Module](https://user-images.githubusercontent.com/21175753/158844442-bd256e38-717b-4955-880f-cdb984d5dce2.jpg)

The module can be hooked up to an UNO (just 4 wires) to retrieve the temperature data. 

### Melopero AMG8833 library
Searching in the Arduino IDE library manager I found 3 AMG8833 libraries and chose randomly the Melopero.
It has a few quirks but works fine for this project. 

### VirtualPanel
Part of my intend with this project was to demonstrate the use of VirtualPanel (also built by me) as control and display functionality.
VirtualPanel is designed as a generic UI for for microcontrollers / Arduino's to support experimenting and prototyping.
There is no need to program anything on the Windows side. Writing only Arduino code it is easy to setup control over experiments.
With the Melopero temperatureMatrix example as a starting point I was able to create a basic working camera in less than an hour.
However after this flying start I spent quite some time in improving things.

### Interpolation
One of the biggest improvements was improving the image output by interpolating between the measured points.
This unfortunately shows a current weakness of 









