https://llllllll.co/t/takt/21032

Version 2.0 Tested 27/01/2020

## implementation
the lib needs to be invoked at
+ line 23 of takt.lua

## notes and issues
Tested on Luanchpad mk2
+ the sequencing and sampling views work correctly but entering the pattern view, alt view and shift view casuses the script to crash. freezing norns and greatly slowing the refresh and brightness of the launchpad
+ the freezing behaviour can be corrected by lowing the rate of the blicking at line 476, changing the fraction at the end of the line. However this reduces the refeshrate of any timing linked display functions like the sequence progress bar.
```     
476   redraw_metro = metro.init(function(stage) redraw() g:redraw() blink = (blink + 1) % 17 end, 1/30)
```
+ launchpads have a pulse and flash sys ex commands with speed controled by a midi clock is there anyway we could take advatage of this in scripts that use large numbers of flashing elements?