### Incorrect or Missing Battery Values

If you are seeing incorrect values for battery data or sensors that were previously working started to show as unavailable, you may need to power cycle your battery and inverter to re-sync or reestablish communications with the battery.

### Battery Energy

The energy counters for battery energy import (charging) and export (discharging) will reset to zero when used with LG batteries, which can cause unreliable data collection or lost statistics. These data points are documented as "Lifetime Import/Export Energy Counter" which means they should never reset to zero, however LG batteries do not provide lifetime charge/discharge data.

There is no fix for this issue since it is a hardware (battery controller) issue. SolarEdge Energy Bank batteries have been reported to use lifetime counters correctly.

Starting with [Release v2.2.7-pre.5](https://github.com/WillCodeForCats/solaredge-modbus-multi/releases/tag/v2.2.7-pre.5) (PR [#177](https://github.com/WillCodeForCats/solaredge-modbus-multi/pull/177)) an option was added to allow battery energy counters to reset to zero. The default is disabled which assumes the proper behavior for a lifetime energy counter. Enabling this option may be required if you are using an LG battery.

References:
* [Issue #118](https://github.com/WillCodeForCats/solaredge-modbus-multi/issues/118) and [Pull Request #122](https://github.com/WillCodeForCats/solaredge-modbus-multi/pull/122)
* [Discussion #175](https://github.com/WillCodeForCats/solaredge-modbus-multi/discussions/175) and [Pull Request #177](https://github.com/WillCodeForCats/solaredge-modbus-multi/pull/177)
* SolarEdge Monitoring Server API, Page 30: https://www.solaredge.com/sites/default/files/se_monitoring_api.pdf