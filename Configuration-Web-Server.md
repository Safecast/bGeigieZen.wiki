# 4 - Zen Web configuration system

Your Zen has many operating modes and options configurable with the built-in Web server. From the Settings screen, you may launch the server on the local WiFi network or, if no network is available, on its own WiFi access point. Settings critical to measurements are saved in the `SAFEZEN.TXT` file, while non-critical usability settings are saved to the controller's memory (non-volatile RAM).

Note: the device ID may not be changed from the Web configuration server.

## 4.1 - WiFi networking
The Zen can join a local WiFi network or start its own access point.

### 4.1.1 - Set up the WiFi access point
* Press the Menu button
* Navigate to Settings and press Enter
* Press Options
* Navigate to Start Access Point

Your Zen's built-in configuration server will appear in a new WiFi network as shown on screen. Connect from your computer or smartphone. If your browser flags the pages are not secure, ignore the warning and connect anyway. This is a captive web server and there is no connection to the Internet.

### 4.1.2 - Join an existing WiFi network

## 4.2 - Device configuration

Click on the Device link for the device settings:



_(To Do CONFIGURATION IN WEB SERVER HERE ??)_
```
[bGeigieZen 5004](http://192.168.5.1/)

    [Device](http://192.168.5.1/device)
    [Connection](http://192.168.5.1/connection)
    [Location](http://192.168.5.1/location)
    [Update firmware](http://192.168.5.1/update)
    [Github](https://github.com/Safecast/bGeigieZen/)

[Home](http://192.168.5.1/) / Device settings
CPM Alert threshold
When in fixed mode and CPM is above configured value, it will upload data more frequently
Screen dims after... (in seconds)
Set to 0 to disable screen dimming
Screen turns off after... (in seconds)
Set to 0 to disable turning the screen turning off
Screen when off
Screen is completely off
Animated screensaver

Big radiation value on display
Value in uSv/h (micro Sievert per hour)
Value in CPM (Clicks Per Minute)

Logging options
Start logging when entering screen
Manually start logging (button)
This is for drive and survey mode
Create journal logs
Don't create journal logs
The journal log will contain all data lines regardless of which screen you're on
Don't add invalid lines to log files (no GPS or incomplete GM values)
Include invalid lines to log
```


### Writing the new configuration<a id="writing-the-new-configuration"></a>

In Settings > Options, navigate down to Save to SD and press Enter. The current configuration will be saved to the SD card, and you will see the confirmation message CONFIG SAVED, Settings have been saved to SD!

