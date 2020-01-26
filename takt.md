https://llllllll.co/t/takt/21032
Version 2.0

## implementation
the lib needs to be invoked at
+ line 23 of takt.lua

## notes and issues
+ the sequencing and sampling views work correctly but entering the pattern view, alt view and shift view casuses the script to crash. freezing norns and greatly slowing the refresh and brightness of the launchpad
+ could be an issue with how many led's are lit at once but other scripts seem to have no issue with so is most likely an issue with refresh rate and use of the blink command
+ launch pad devices have a built in pulse command could we replace the usage of blink with that pulse command to reduce the strain on resources??