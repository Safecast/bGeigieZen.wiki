# Essential Zen configuration files and setup<a id="essential-zen-configuration-files-and-setup"></a>

_(Issues here??)_
* _(Is there a difference between cold start and hot start, other than for GNSS time to first fix ??)_
* _(Can Fixed mode work if there is no SD card loaded?? If the NVRAM is good, is that enough information for Fixed mode??)_
* _(MAX SIZE OF uSD Card in FAT32 format??)_

Your Zen needs to know its ID number and some operating parameters, given in the file `SAFEZEN.TXT` from the SD card inserted in the card slot of the controller module. The essential configuration information is given below, in the contents of the SAFEZEN.TXT file.

## 2.1 Startup configuration

When the Zen starts up, it attempts to load its configuration information from the card. If there is no SD card in the slot, the Zen will show "SD card notification" on screen. You have the option to continue in minimal mode (top right menu button), or to load a card and restart (top left menu button). 

In minimal mode, your Zen will display a warning highlighted in red, "NO SD CARD INSERTED". It will still measure radiation, acquire time and position from the GPS module, but logging is not possible. _(Fixed mode possible??)_


## 2.2 Preparing the SD card 
The SD card must be formatted as a FAT32 file system. You can edit the `SAFEZEN.TXT` file with a text editor, or use the Zen's built-in configuration Web server to create a new file.

### SD card format
The SD card must be formatted as a FAT32 drive, the portable DOS format. New SD cards are already formatted but you may need to prepare yours with your operating system's disk formatting utility. Volumes larger than 2GB may give the controller trouble and you would need to partition the large SD card to restrict the size of the volume. _(CHECK THIS??)_

## 2.3 Create or modify `SAFEZEN.TXT`
You may create and edit the configuration file on a computer or with the built-in configuration web server.

### Edit `SAFEZEN.TXT` on a computer
The file `SAFEZEN.TXT` is a plain text file and must be edited with a text editor. On Windows, try the free [Notepad++](https://notepad-plus-plus.org/) or use the standard Notepad application. On MacOS, use Textedit but make sure that you keep the file as a "plain text" document (see the top level menu Format > Make plain text). Do not use a document editor such as MS Word or Google Docs.

### Write `SAFEZEN.TXT` from the Zen configuration system
You can create a new SAFEZEN.TXT file on the SD card by first configuring the Zen through the access point then writing the configuration to the SD card. 

### Set up the WiFi access point
* Press the Menu button
* Navigate to Settings and press Enter
* Press Options
* Navigate to Start Access Point

Your Zen's built-in configuration server will appear in a new WiFi network as shown on screen. Connect from your computer or smartphone. If your browser flags the pages are not secure, ignore the warning and connect anyway. This is a captive web server and there is no connection to the Internet.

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


## SAFEZEN.TXT file<a id="safezentxt-file"></a>

The SAFEZEN.TXT file provides your Zen with its basic configuration. It can be edited on a desktop or laptop computer to provide the initial configuration, or it can be written from the Zen after configuring through the access point. Follow the procedure above that fits your situation.

- **version**=3.1.1 The version follows the "Major”, “Minor”, “Patch” convention. In a Major revision, the device operation changes significantly over the previous major version. In a minor revision, there are minor changes to the way the device operates. In a patch, there are no visible changes, but some software defects have been corrected.

- **device\_id**=5nnn The device identification number. Safecast bGeigieZens are numbered 5001 to 5999.

- **api\_key**=20\_CHARACTER\_API\_KEY Safecast API key to submit measurements directly over the network. Obtain yours from the [Safecast API web pages](https://api.safecast.org/).

- **access\_point\_password**=safecast The password to log into the Zen configuration access point (leave as default).

- **wifi\_ssid**=MY\_WIFI\_NETWORK The Wi-Fi wireless network to connect to the Internet. This is the same network name that your laptop or phone would use. Note: for mobile use, make this network the "hot spot" from your mobile phone.

- **wifi\_password**=MY\_SECRET The password the Zen requires to connect to the Internet through WiFi. This is the same password that your laptop or phone would use on this network.

- **alarm\_threshold**=0 The threshold of counts per minute (CPM) averaged over ?? Seconds at which an alarm would sound. See the [Radiation Measurements](https://github.com/Safecast/bGeigieZen/wiki/2%E2%80%90-Initial-Configuration/Radiation-Measurements) page for details.

- **fixed\_latitude**=+-DD.dddddd Latitude of location for Fixed mode operation, as degrees and up to 6 decimals, in the range +- 90 degrees. In the access point configuration menu, you have the option of using the last known location.

- **fixed\_longitude**=+-DDD.dddddd Longitude of location for Fixed mode operation, as degrees and up to 6 decimals, in the range +- 180 degrees. In the access point configuration menu, you have the option of using the last known location.

- **fixed\_range**=0.500000 In Fixed mode operation, (WHAT DOES THIS MEAN IN OPERATION??)


* Check for uSD card
A valid uSD card must be inserted in the card slot on the controller module. The card must be formatted in FAT32 format (typical DOS format) and have the SAFEZEN.TXT configuration file.

If there is no uSD card in the slot, the Zen will show "SD card notification". Now, you have the option to continue in  minimal mode, or to load a card and restart.

In minimal mode, your Zen will display a warning highlighted in red "NO SD CARD INSERTED". It will still  measure radiation, acquire time and position from the GPS module but logging is not possible. 

You can create a new SAFEZEN.TXT file on the SD card by first configuring the Zen through the access point (see _AP set up_), then writing the configuration to the SD card (see _Writing the new configuration_)

### Writing the new configuration
In Settings > Options, navigate down to **Save to SD** and press Enter. The current configuration will be saved to the uSD card and you will see the confirmation message **CONFIG SAVED, Settings have been saved to SD!**

## SAFEZEN.TXT file

The SAFEZEN.TXT file provides your Zen with its basic configuration. It can be edited on a desktop or laptop computer to provide the initial configuration, or it can be written from the Zen after configuring through the access point. Follow the procedure above that fits your situation.

`version=3.1.1` The version follows the "Major", "Minor", "Patch" convention. In a Major revision, the device operation changes significantly over the previous major version. In a minor revision, there are minor changes to the way the device operates. In a patch, there are no visible changes but some software defects have been corrected.

`device_id=5nnn` The device identification number. Safecast bGeigie Zens are numbered 5001 to 5999.

`api_key=20_CHARACTER_API_KEY` Safecast API key to submit measurements directly over the network. Obtain yours from the [Safecast API web pages](https://api.safecast.org/).

`access_point_password=safecast` The password to log into the Zen configuration access point (leave as default).

`wifi_ssid=MY_WIFI_NETWORK` The WiFi wireless network to connect to the Internet. This is the same network name that your laptop or phone would use. Note: for mobile use, make this network the "hot spot" from your mobile phone.

`wifi_password=MY_SECRET` The password the Zen requires to connect to the Internet through WiFi. This is the same password that your laptop or phone would use on this network.

`alarm_threshold=0` The threshold of counts per minute (CPM) averaged over ?? seconds at which an alarm would sound. See the [Radiation Measurements](./Radiation-Measurements) page for details.

`fixed_latitude=+-DD.dddddd` Latitude of location for Fixed mode operation, as degrees and up to 6 decimals, in the range +- 90 degrees. In the access point configuration menu, you have the option of using the last known location.

`fixed_longitude=+-DDD.dddddd` Longitude of location for Fixed mode operation, as degrees and up to 6 decimals, in the range +- 180 degrees.  In the access point configuration menu, you have the option of using the last known location.

`fixed_range=0.500000` In Fixed mode operation, _(WHAT DOES THIS MEAN IN OPERATION??)_
