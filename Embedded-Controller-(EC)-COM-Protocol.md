The Embedded Controller (EC) is responsible for the following roles:

* Standby power management
* Firewalling the WF200 wifi chip
* Charger IC management
* Gasgauge IC management
* USB power negotiation (e.g. DRP role setting)
* Gyro readings
* Backlight control

Its primary goals are a low power footprint, simplicity, and reliability.

The SoC talks to the EC using the COM bus. The COM bus is documented here https://ci.betrusted.io/betrusted-ec/doc/com.html. The main highlights are:

[left off here]
