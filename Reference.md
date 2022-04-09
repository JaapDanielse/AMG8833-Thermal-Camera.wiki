# AMG8833 Thermal Camera reference
_AMG8833_ThermalCamera.ino_
<br>
![AMG8833 panel reference](https://user-images.githubusercontent.com/21175753/162569682-d8890ae6-3342-40f4-8488-7501d7b9c16e.png)<br>
<br>
## Reference
### thermistor ref.
The sensor has a thermistor that measures the sensor (abmbient) temperature. This value is displayed on the main screen. The thermistor temperature is used in the sensor to determine the values measured. The accuracy of measurements is dependent on this temperature. See: the Panasonic documentation.

### scale △▽
Set the _bottom_ temperature of the temperature / color scale.
Together with the top temperature of the scale defines the temperature to color mapping.
The scale △ and scale ▽ buttons set the temperature for the bottom of the scale. This is shown in display as "scale▽ ..°C"<br>

### scale ▲▼
Set the _top_ temperature of the temperature / color scale.
Together with the bottom temperature of the scale defines the temperature to color mapping.
The scale ▲ and scale ▼ buttons set the temperature for the top of the scale. This is shown in display as "scale▲ ..°C"

### info
The Info button controls the view of the VirtualPanel Info panel. The content of this is written from the camera application it contains basic control info and a link to this wiki page.

### mirror
Controls the horizontal display direction. Applies to all image modes and also works in still mode.<br>
![PanelOneGraphImage-still normal](https://user-images.githubusercontent.com/21175753/162573600-03d3c458-fe7b-40ce-82bc-b0f7fc09c0f1.png)
![PanelOneGraphImage-still mirror](https://user-images.githubusercontent.com/21175753/162573601-b149ade4-55fe-4023-9b91-ad43a05044b9.png)
_left normal - right mirror_<br>

A green led indicates mirror is on.<br>


### raw 8x8
Raw 8x8 pixel image mode. In raw mode only the temperatures measured directly by the sensor are displayed in a 8x8 pixel format.
In this mode about 10 frames per second can be shown. The values read from the sensor are unfiltered and can show noise.<br>
![PanelOneGraphImage raw 8x8](https://user-images.githubusercontent.com/21175753/162573722-f24fd829-68a3-454d-8bab-477945bbbb37.png)<br>

### interp 29x29
Interpolated 29x29 pixel mode. In this interpolated mode the temperatures measured by the sensor are interpolated by the microcontroller to scale up to 29x29 pixels.
As a result more calculations are needed and more pixels need to be written to the panel. This results in a slower framerate of about 1fps.
At the same time this allows to use the sensors average functionality creating a rolling average over 10 measurements (for each pixel).<br>
![PanelOneGraphImage-still normal](https://user-images.githubusercontent.com/21175753/162573600-03d3c458-fe7b-40ce-82bc-b0f7fc09c0f1.png)<br>

### Interpolated 64x64 image mode
Interpolated 64x64 image mode. In this interpolated mode the temperatures measured by the sensor are interpolated by the microcontroller to scale up to 64x64 pixels. The result is of course a more fine grained picture but also a slower rendering which drops to about 0.25 fps (1 frame per 4 seconds)<br>
![PanelOneGraphImage  inerp 64x64](https://user-images.githubusercontent.com/21175753/162573785-dd8cd162-5b99-4487-a42c-21b420159d9a.png)<br>

### Still
Still mode retrieves one image and freezes image retrieval. This image can be rendered in all image modes and in mirror mode. Since rendering may take some time this is indicated by a orange led. When rendering is complete the led becomes green.<br>

**Point-click**
During still the image can be clicked to show the temperature on the clicked position. In interpolation modes the nearest measured point is selected and displayed. The measured temperature is displayed below the scale in yellow preceded by a circle. 

### power on/off







A key item in the camera function is the mapping of temperature to color.
A series of colors have been selected to represent a set of temperatures from low to high.
The temperatures related to the colors can be chosen depending on the temperature range being measured.
The color scale has 8 colors. The lowest color (deep blue) represents al temperatures lower than the set bottom of the scale.
The highest color (red) represents all temperatures higher than the set top of the scale. 

### scale ▲▼


**Setting the scale<br>**
The scale △ and scale ▽ buttons set the temperature for the bottom of the scale. This is shown in display as "scale▽ ..°C"<br>
The scale ▲ and scale ▼ buttons set the temperature for the top of the scale. This is shown in display as "scale▲ ..°C"

### On /Off
In off position the sensor is put in sleep mode. In this mode no images are retrieved.
In on position the sensor measures a temperature matrix every 100 ms or every 1000 ms depending on the image mode.

### Raw image mode
In raw mode only the temperatures measured directly by the sensor are displayed in a 8x8 pixel format.
In this mode about 10 frames per second can be shown. The values read from the sensor are unfiltered and can show noise.

### Interpolated 29x29 image mode
In this interpolated mode the temperatures measured by the sensor are interpolated by the microcontroller to scale up to 29x29 pixels.
As a result more calculations are needed and more pixels need to be written to the panel. This results in a slower framerate of about 1fps.
At the same time this allows to use the sensors average functionality creating a rolling average over 10 measurements (for each pixel).

### Interpolated 64x64 image mode
In this interpolated mode the temperatures measured by the sensor are interpolated by the microcontroller to scale up to 64x64 pixels.
The result is of course a more fine grained picture but also a slower rendering which drops to about 0.25 fps (1 frame per 4 seconds)<br>

### High ▲ and Low ▽ temperature
In the Graph panel the highest and lowest values measured in each frame are displayed on the top respectively the bottom of the graph pane.





### Hold image
The hold button is a VirtualPanel native button. It prevents graph data being rendered on the graph pane. It does not stop the data being sent.

### Save image
The save button is a VirtualPanel native button. It saves whatever is displayed in the graph pane to a png image.
The png file is created via a dialog. If no (new) name is entered if existent the previous file is overwritten.



_For additional information see:_ [Panasonic AMG8833 Grid EYE documentation](https://industry.panasonic.eu/nl/components/sensors/industrial-sensors/grid-eye/amg88xx-high-performance-type/amg8833-amg8833)


