This page is to record design decisions and objectives. Just a start for now...


# UX Design

## Button placement
The buttons are along the top edge of the screen. This requires a rotation of the TFT screen.
* Right: Main action on the right side.
* Centre: 
* Left: Menu

## Button behaviour
The button behaviour

## Colour scheme
The colour scheme remains consistent throughout the design.
* Gray_80% = Normal graphics, boxes and Text like menus, also if stale data (CPM etc.), status line
* Yellow  = Active or fresh data
* Grayed out = inactive, not present
* Red = Error, including text on status line


# Errors 

Specific conditions:
* Invalid GPS data: the module is communicating, but the data received is unreadable, unusable. This may be due to a misconfiguration of the GNSS module.
* Others?

## Error log file

A separate error file logs error reports to study later. The user could send this for tech support.

Format?
