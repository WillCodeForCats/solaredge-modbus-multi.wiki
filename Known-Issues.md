### Battery Import/Export Energy

The kWh counters for battery energy import (charging) and export (discharging) are known to reset to zero randomly, which causes unreliable data collection or lost statistics. These data points are documented as "Lifetime Import/Export Energy Counter" which should mean they will never reset to zero, however this does not appear to be true.

There is no fix for this issue since it is most likely a hardware (battery controller or inverter firmware) problem. Battery users that experience this issue are encouraged to open a support request with SolarEdge or their installer.

Ref: [Issue #118](https://github.com/WillCodeForCats/solaredge-modbus-multi/issues/118) and [Pull Request #122](https://github.com/WillCodeForCats/solaredge-modbus-multi/pull/122)