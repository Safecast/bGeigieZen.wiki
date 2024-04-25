# Quick Start: Drive Mode Logging

Your bGeigie Zen will default to Drive mode initially, or to the last operating mode before shutdown.

The Drive mode display shows radiation measurements, location, date and time, and device status. 

To prevent TFT screen burn-in, the display dims after 60 seconds and blanks after NN?? minutes, showing a screen saver message. To restore the display, touch anywhere on the screen. The exact times and screen saver options are configurable. 

In the main display
* Current dose rate in microsieverts per hour (uSv/h).
* Counts per minute averaged over 5 seconds.
* Navigation 
** Distance travelled (meters) and approximate current heading as 8 points of the compass, for example "Northwest".
** Latitude and longitude in degrees and decimals to 6 digits, as DD.dddddd. Positive numbers are east of the Prime Meridian, negative are west.
** Altitude, meters above sea level.
** Dilution of precision (DOP) is a figure of merit related to the uncertainty of the position fix. Lower numbers are better. _NEED BETTER WORDING??_

The bottom status bar shows:
* "Drive"
* Battery percentage remaining (NN%)
* "GM" for Geiger-Muller detector status (white means that it is currently working)
* "GPS" followed by a number giving the number of navigation satellites used to for a navigation fix. The colour indicates the age of the latest positioin fix: green, the fix was updated every second, orange, the fix is stale.

The display is updated every 1 second. (configurable??)


In Drive mode, the Zen logs to a file named according to the starting date and UTC time (24-hour) as "YYYY-MM-DD_HHMM.log". For example,  "2024-02-18_0845.log" is a file started February 18, 2024 at 6:45 PM (UTC). 