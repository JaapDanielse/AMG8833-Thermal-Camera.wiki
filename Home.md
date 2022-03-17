# AMG8833 Thermal Camera
The AMG8833 Grid-EYE is a low cost infrared sensor array developed by Panasonic.
For use with microcontrollers it is integrated in a module with level shifters and voltage regulator allowing 3 - 5v power and data.
The sensor has only 64 (8x8) pixels, which is not much but enough for experiments and simple use ant it is cheap.
I bought my module from Aliexpress for around $25,- but there are similar modules from Sparkfun and Adafruit although a bit more expensive.

To keep things simple and cheap I started



Intrigued by thermal imaging I searched for something affordable and found the AMG8833 module on Aliexpress for about $25. It has a resolution of
only 8 x 8 pixels but with interpolation it is good enough for some experimenting. Camera modules with higher resolutions have much higher price tags 
and a bit out of my "I just want to play with this" budget. A similar module can be found on Sparkfun and Adafruit but with a higher price tag.

After receiving the module I hooked it up to a UNO (just 4 wires) loaded a AMG8833 library, started the main example and it worked!







## Schematics
### Uno
![AMG8833 UNO connections](https://user-images.githubusercontent.com/21175753/158210401-bb462af0-737f-468e-88f2-032caf45d90a.jpg)
### Nano
![AMG8833 NANO connections](https://user-images.githubusercontent.com/21175753/158210430-1b1146aa-1ac0-45db-93a9-dd597b240b15.jpg)



## Installing 

### Melopero_AMG8833 Library
This project uses the Melopero AMG8833 library: [https://github.com/melopero/Melopero_AMG8833](https://github.com/melopero/Melopero_AMG8833)<br>
Which handles the communication to and from the AMG8833 module.
You can load this in the arduino IDE via the menu: 
* **Sketch > Include Libray > Manage Libraries** 
* Then **search** for **"AMG8833"**.<br>
* **Select** the **Melopero AMG8833** entry.
* Press **"Install".**

![Melopero Install](https://user-images.githubusercontent.com/21175753/158177315-b2878026-fbd2-4457-8721-71bf2f360940.jpg)<br>


### VirtualPanel
The UI component used for this project is (my own) VirtualPanel.
It is intended as a generic UI for Arduino experiments and prototyping so it can be used for much more than just this project. 
See the VirtualPanel documentation: [https://github.com/JaapDanielse/VirtualPanel/wiki](https://github.com/JaapDanielse/VirtualPanel/wiki) <br>

Because VirtualPanel is not "just" a library but contains an executable too and therefore it cannot be installed via the ide but must be installed manually:
* **Download** the **VirtualPanel** release zip from [https://github.com/JaapDanielse/VirtualPanel/releases](https://github.com/JaapDanielse/VirtualPanel/releases) (V1.5.0 or later).
* Open the zip and **add** the **VirtualPanel and ArduinoPort** folders **to** the **Documents\Arduino\libraries** folder.
* Add the VirtualPanelExe folder to the **Documents\Arduino** folder.

You can add VirtualPanel to start by right clicking and selecting "Pin to Start" then start from Start.<br>
Or start by double clicking the the VirtualPanel.exe file directly.<br>


 





