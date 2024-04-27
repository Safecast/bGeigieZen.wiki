Your Zen has many operating modes and options configurable with the built-in Web server. From the Settings screen, you may launch the server on the local WiFi network or, if no network is available, on its own WiFi access point. Settings critical to measurements are saved in the `SAFEZEN.TXT` file, while non-critical usability settings are saved to the controller's memory (non-volatile RAM).

Note: the device ID may not be changed from the Web configuration server.

## 4.1 - WiFi networking
The Zen can join a local WiFi network or start its own access point.

### 4.1.1 - Set up the WiFi access point
This option is available at all times, even before setting the Internet access WiFi parameters.
* Press the Menu button
* Navigate to Settings and press Enter
* Press Options
* Navigate to Start Access Point and press Enter

Your Zen's built-in configuration server will appear in a new WiFi network. The parameters as shown on the controller screen. Connect from your computer or smartphone. If your browser flags the pages are not secure, ignore the warning and connect anyway. This is a captive web server and there is no connection to the Internet.

### 4.1.2 - Join an existing WiFi network
To use this method, you must first configure the parameters to join an existing WiFi network by editing the `SAFEZEN.TXT` file or through the access point (see above).
* Press the Menu button
* Navigate to Settings and press Enter
* Press Options
* Navigate to Start on local and press Enter

Your Zen's built-in configuration server will appear on the WiFi network. The parameters as shown on the controller screen. Connect from your computer or smartphone. If your browser flags the pages are not secure, ignore the warning and connect anyway. This is a captive web server that will not forward anything to the Internet.

## 4.2 - Device configuration

### 4.2.1 - Device

* CPM Alert threshold: In fixed mode, upload data more frequently when the counts per minute (CPM) value is above this value.

* Screen saver timing: the TFT display in the controller can suffer from image persistence (burn-in) when the same image is displayed for long periods. The screen saver dims the display, then blanks it. While blanked, you have the option of showing an animated screensaver message.
  * Screen dims after... (in seconds). Set to 0 to disable screen dimming.
  * Screen turns off after... (in seconds). Set to 0 to disable turning the screen turning off.
  * Screen when off is completely off, or shows an animated screensaver.

* Big radiation value on display: In Drive and Survey modes, the screen shows the radiation dose in microsieverts per hour (uSv/h) and the counts per unit time (minute for Drive, 5 seconds for Survey). This option determines which of the two is displayed in large characters.

* Logging options: When entering the Drive or Survey modes, this setting determines if the logging starts automatically, or if it must be started manually with the Start Logging button. Safecast recommends the automatic setting to avoid inadvertently missing measurements. _(?? HOW TO DESCRIBE THAT IT'S ALRIGHT TO MAKE MEASUREMENTS BEFORE GPS FIRST FIX BECAUSE THE DATABASE WON'T RECORD MEASUREMENTS WITHOUT A POSITION ??)_

* Create journal logs: Optionally create and add to a journal log file. The journal is a separate file that will contain all measurement lines regardless of the current operating mode. The journal is meant for verifying correct device operation or troubleshooting measurement errors.

* Don't add invalid lines to log files: Optionally log all measurements even without time or position information, or no radiation counts. The default for the gGeigie Nano is to wait until the GPS receiver provides time and location.  _(?? HOW TO DESCRIBE THAT IT'S ALRIGHT TO MAKE MEASUREMENTS BEFORE GPS FIRST FIX BECAUSE THE DATABASE WON'T RECORD MEASUREMENTS WITHOUT A POSITION ??)_

### 4.2.1 - Connection
Update the network connection parameters to use the built-in access point or to log measurements directly over the Internet.
* bGeigieZen password: The password for the WiFi access point when starting the bGeigieZen configuration server. Keep the default "safecast". The network name of your bGeigieZen is based on its ID number: bgeigiezen-_5nnn_ .
 WiFi network name
Your local WiFi network name
WiFi password
Your local WiFi network password
API key
Get your API key from [api.safecast.org](https://api.safecast.org/), Login -> Dashboard -> Retrieve your API key.

### 4.2.3 - Location
Enter the latitude and longitude that will be reported for measurements made in Fixed mode. The numbers are in decimal degrees with up to 6 decimals. 
* Fixed mode latitude, as +-DD.dddddd in the range +-90. Positive numbers are north of the equator.
* Fixed mode longitude, as +-DDD.dddddd in the range +-180. Positive numbers are east of the prime meridian.
* Last known location shows the current or last known location from the GPS module. Click the Apply link to transfer this location to the Fixed mode position.

### 4.2.1 - Update firmware
Update the firmware in the controller. This option is not yet available.

### 4.2.1 - Github
This link will redirect your browser to the bGeigie Zen project on the GitHub source code repository.

    [Connection](http://192.168.5.1/connection)
    [Location](http://192.168.5.1/location)
    [Update firmware](http://192.168.5.1/update)
    [Github](https://github.com/Safecast/bGeigieZen/)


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

