### Battery Energy

The energy counters for battery energy import (charging) and export (discharging) are known to reset to zero randomly, which can cause unreliable data collection or lost statistics. These data points are documented as "Lifetime Import/Export Energy Counter" which should mean they should never reset to zero, however this does not appear to be true.

There is no fix for this issue since it is most likely a hardware (battery controller or inverter firmware) problem. Battery users that experience this issue are encouraged to open a support request with SolarEdge or their installer.

Starting with [Release v2.2.7-pre.5](https://github.com/WillCodeForCats/solaredge-modbus-multi/releases/tag/v2.2.7-pre.5) (PR [#177](https://github.com/WillCodeForCats/solaredge-modbus-multi/pull/177)) an option was added to allow battery energy counters to reset to zero. It was reported in discussion [#175](https://github.com/WillCodeForCats/solaredge-modbus-multi/discussions/175) that not all inverter/battery combinations are affected. This option allows battery energy to reset to zero when enabled. The default is disabled which assumes the proper behavior for a lifetime energy counter. Enabling this option is not recommended since lifetime counters should not go backwards, but is included for the user to decide.

References:
* [Issue #118](https://github.com/WillCodeForCats/solaredge-modbus-multi/issues/118) and [Pull Request #122](https://github.com/WillCodeForCats/solaredge-modbus-multi/pull/122)
* [Discussion #175](https://github.com/WillCodeForCats/solaredge-modbus-multi/discussions/175) and [Pull Request #177](https://github.com/WillCodeForCats/solaredge-modbus-multi/pull/177)