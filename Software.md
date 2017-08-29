## Software

### Explaining GUI
![](http://i.imgur.com/L2fjbJu.png)  
**Movement**

* Up - Moves the platform up for 1 minute.
* Down - Moves the platform down for 1 minute.
* Left - Moves the platform left for 1 minute.
* Right - Moves the platform right for 1 minute.

**Special Features**

* Asterisk - Moves in the shape of an asterisk.
* Circle - Moves in a circle.
* Rectangle - Moves in a rectangular shape.
* 360 spin - Spins 360 degrees.

**Commands**  
* Commandline for manual control  
* Script file for more advanced control  

**Script File requires the path of the file as an input**

### Setting the devices

![](http://i.imgur.com/RkHeV0F.png)
***Find the IP of the Raspberry Pi.***  
*If you don't know the IP of your Raspberry Pi.*  
*Use network scanner to determine the IP or refer to the other*
[Guide](https://github.com/CDPTechnologies/WeatherStation/wiki/Raspberry-PI-setup#network-configuration)  
![](http://i.imgur.com/RIi1xJ7.png)
*Find the RPI and enter the default passwords.*  
`user:pi
password:raspberry`  
![](http://i.imgur.com/kjUPfJO.png)  
Select the device for Robot which is the RPI that controls the platform.  
Make sure to select toolkit as raspbian Jessie.  
If you don't have the kit refer [here](https://github.com/CDPTechnologies/WeatherStation/wiki/WeatherStation-setup#kit)  
![](http://i.imgur.com/e8r5ou8.png)

# Running
To initiate the software. Right click PlatformRobot and run.
If everything is correctly done. Should start building and deploying the software to the Raspberry Pi.

## Additional Notes
You can make the GUI run on an additional Raspberry PI with a screen. Using the same steps as seen above e.g finding the ip and setting the application to an RPI with a toolkit.