# Essential Zen configuration files and setup<a id="essential-zen-configuration-files-and-setup"></a>

Your Zen needs to know its ID number and some operating parameters, given in the file \<SAFEZEN.TXT> in the top level of the SD card. The file is a plain text file and must be edited with a text editor such as Notepad (Windows) or ?? (MacOS). Do not use a document editor such as MS Word or WordPad.

\*\* MERGED FROM OLD INITIAL CONFIGURATION PAGE, LET'S JUST HAVE ONE \*\*

(Items here??) (Is there a difference between cold start and hot start, other than for GNSS time to first fix ??)

Your Zen needs a valid SD card for configuration and log files.

When the Zen starts up, it attempts to load its configuration information (see the complete list below, in the contents of the SAFEZEN.TXT file).

Check for SD card A valid SD card must be inserted in the card slot on the controller module. The card must be formatted in FAT32 format (typical DOS format) and have the SAFEZEN.TXT configuration file.

If there is no SD card in the slot, the Zen will show "SD card notification". Now, you have the option to continue in minimal mode, or to load a card and restart.

In minimal mode, your Zen will display a warning highlighted in red, "NO SD CARD INSERTED". It will still measure radiation, acquire time and position from the GPS module, but logging is not possible.

You can create a new SAFEZEN.TXT file on the SD card by first configuring the Zen through the access point (see AP set up), then writing the configuration to the SD card (see Writing the new configuration)


## Writing the new configuration<a id="writing-the-new-configuration"></a>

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
