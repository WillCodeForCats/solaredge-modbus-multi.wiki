### Inverter stops responding after firmware update
SolarEdge inverters may stop responding to connections after the inverter firmware is updated. Updates can be pushed automatically by SolarEdge, making it appear there is no reason for the connection error that was working normally before.

To fix this turn modbus off, save the setting, then turn it back on in the inverter. To disable it follow the steps for enabling Modbus/TCP:

https://github.com/WillCodeForCats/solaredge-modbus-multi/wiki/Configuration#enabling-modbustcp

And change the setting to "Disabled".

Or an alternative method without accessing setapp:

1. Disable the hub in HA
2. Put the invertor P-I-O switch to the Off state 
3. Disconnected power by switching the circuit breaker off
4. Wait 20 sec
5. Put circuit breaker back on
6. Put the invertor P-I-O switch back to on 
7. Activate the hub in HA again

### Timeouts with Keep Modbus Connection Open Option
Using the "Keep Modbus Connection Open" option may cause timeout errors with the inverter over time.

The default for this option is disabled.

### Inverter Stops Responding During Startup or Setup
Disable the option "Auto-Detect Additional Entities".

SolarEdge has changed something in recent firmware that causes the inverter to hang with no response when requesting registers that it doesn't support. The old behavior would return an modbus error that we could detect.

### SolarEdge Inverters Only Support One Connection
SolarEdge inverters only support one Modbus/TCP connection at a time. Additional attempts to connect to the inverter will fail until the last connection is closed.

Other users have reported using proxies as a workaround, but this integration is not tested with proxies.

### Strings Only Support 32 Characters
Most string values only support up to a maximum of 32 characters (modbus limitation). This can sometimes cause the full string to be shortened, which is commonly seen on battery firmware versions.

### Incorrect or Missing Battery Values

If you are seeing incorrect values for battery data or sensors that were previously working started to show as unavailable, you may need to power cycle your battery and inverter to re-sync or reestablish communications with the battery.

### Meters connected with EnergyNet

Meters connected wireless with "SolarEdge Energy Net" or "SolarEdge Home Network" may not appear with modbus. Wired connection is always the most reliable, but wireless EnergyNet or Home Network meter connections may be supported on newer firmware versions.

For more information see [Discussion #686](https://github.com/WillCodeForCats/solaredge-modbus-multi/discussions/686) and [Issue #252](https://github.com/WillCodeForCats/solaredge-modbus-multi/issues/252).

### Missing data on Meters with EnergyNet or Home Network

Meters may be detected with zero or unavailable sensor data. In your diagnostic file or debug logs this will appear as meter data with values of `0x0` or `-0x8000` returned from the inverter.

Try restarting the inverter(s):

1. Turn P/1/0 switch to 0 and wait until green LED starts blinking
1. AC off
1. Check that LEDs are off
1. AC on
1. P/1/0 switch back to 1

See [Discussion #686](https://github.com/WillCodeForCats/solaredge-modbus-multi/discussions/686) for more information.

### Not All Inverters Support Battery Data or Controls over Modbus

Note: as of Release v4.0.0 solaredge-modbus-multi supports DER Battery (SunSpec Model 713) in addition to the SolarEdge proprietary battery described here. However, DER Battery only reports a single SOC value.

Not all inverters support battery data over modbus even if you have batteries attached and recognized in SetApp. Battery data over modbus is a function that can be enabled or disabled by SolarEdge support. Some inverters have it enabled, some have it disabled. There is no known pattern which will be which. **This also includes all site limit and storage control options, which are part of the same data set as batteries.**

If you turn on battery auto-detection and the integration doesn't show any batteries, then unfortunately you are one of the unlucky ones with an inverter that does not support battery data over modbus. When you turn on debug logging you will see `IllegalAddress` responses to `Inverter X battery Y` probes. Anytime you see an IllegalAddress response this means the inverter is saying it doesn't support the request. This is not a bug: it is a valid response from an inverter.

Some people have been successful in convincing SolarEdge to enable this functionality for them: [Discussion #63 (comment)](https://github.com/WillCodeForCats/solaredge-modbus-multi/discussions/63#discussioncomment-4510743)

Others have not had success with SolarEdge: [Discussion #63 (comment)](https://github.com/WillCodeForCats/solaredge-modbus-multi/discussions/63#discussioncomment-4500443)

For more information see [Discussion #63: Battery integration](https://github.com/WillCodeForCats/solaredge-modbus-multi/discussions/63)

### Dual Function Meters

Meters configured for dual function in SetApp (such as Production + E/I) will only report one of the meter functions over modbus. The meter function will be shown in the integration Device Info under "Hardware". Only values for the that function will be reported by the inverter over modbus. This is not a bug: this is how SolarEdge has chosen to implement dual function meters at this time.

Reference: [Discussion #298](https://github.com/WillCodeForCats/solaredge-modbus-multi/discussions/298)

### Battery Energy

The energy counters for battery energy import (charging) and export (discharging) will reset to zero when used with LG or BYD batteries, which can cause unreliable data collection or lost statistics. These data points are documented as "Lifetime Import/Export Energy Counter" which means they should never reset to zero, however LG and BYD batteries do not provide lifetime charge/discharge data. SolarEdge Energy Bank batteries have been reported to use lifetime counters correctly.

Batteries may also return unreliable energy data that is not a constantly increasing energy value. SolarEdge Home Battery 48V are known to have this problem (at least until firmware version DCDC 3.3.9). However, this can happen with any inverter and any battery, and is not limited to the batteries named here.

There is no fix for this issue since it is a hardware (battery controller) issue or inverter firmware issue that SolarEdge needs to fix.

Starting with [Release v2.2.7](https://github.com/WillCodeForCats/solaredge-modbus-multi/releases/tag/v2.2.7) (PR [#177](https://github.com/WillCodeForCats/solaredge-modbus-multi/pull/177)) an option was added to allow battery energy counters to reset to zero. The default is disabled which assumes the proper behavior for a lifetime energy counter. Enabling this option may be required if you are using a battery system or inverter firmware version with unreliable energy values. [Release v2.3.4](https://github.com/WillCodeForCats/solaredge-modbus-multi/releases/tag/v2.3.4) added a new option to only allow energy to reset (or go backwards) after N number of polling cycles.

Users have reported using an Integration helper (Riemann sum integral sensor) to approximate battery energy from unreliable data.

References:
* [Issue #118](https://github.com/WillCodeForCats/solaredge-modbus-multi/issues/118) and [Pull Request #122](https://github.com/WillCodeForCats/solaredge-modbus-multi/pull/122)
* [Discussion #175](https://github.com/WillCodeForCats/solaredge-modbus-multi/discussions/175) and [Pull Request #177](https://github.com/WillCodeForCats/solaredge-modbus-multi/pull/177)
* SolarEdge Monitoring Server API, Page 31 Disclaimer 1: https://github.com/WillCodeForCats/solaredge-modbus-multi/blob/main/doc/se_monitoring_api.pdf

If battery energy values go backwards (current poll value is less than previous polled value), the warning messages `Battery Import Energy went backwards` or `Battery Export Energy went backwards` will be logged.

### Service Calls with pyscript Custom Integration

Add the optional parameter `blocking=True` to service calls for proper function.

See: https://hacs-pyscript.readthedocs.io/en/latest/reference.html#calling-services