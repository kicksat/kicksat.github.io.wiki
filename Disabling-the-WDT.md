# How to disable the external watchdog timer (WDT) on KMB-22+

You may find disabling the WDT helpful during software development/troubleshooting. Located on the backside of the mainboard, the WDT (ref designator U1) can be enabled/disabled with an easy hardware modification.

<p align="middle">
<img src="<img width="700" src="https://github.com/kicksat/FlightBoards/blob/master/past%20revisions/KMB-22/WDT_Disable.PNG"></br>"></br>
</p>

The WDT is enabled by default. 
1. To disable, use a razer blade to carefully cut the trace between "3.3V" and "WDT," as illustrated above. 
2. After cutting the trace, make a solder bridge between "WDT" and "GND" to prevent the WDT from turning on.

The WDT can also be re-enabled by removing the solder bridge to "GND" and making a solder bridge to "3.3V"

The schematical representation of this circuit is shown below.

<p align="middle">
<img src="<img width="700" src="https://github.com/kicksat/FlightBoards/blob/master/past%20revisions/KMB-22/WDT_Sch.PNG">
</p>