# Power Control Options

Warning: These options can violate utility agreements, alter your utility billing, may require special equipment, and overwrite provisioning by SolarEdge or your installer. Use at your own risk!

## StorEdge Control
_Available in Pre-Release Only_

### Charge/Discharge Modes
**Off:** Turn off.

**Charge from Excess PV Power Only:** Only PV excess power not going to AC is used for charging the battery. Inverter Active Power Limit (or the inverter rated power whichever is lower) sets how much power the inverter is producing to the AC. In this mode, the battery cannot be discharged. If the PV power is lower than Active Power Limit the AC production will be equal to the PV power.

**Charge from PV First:** The Battery charge has higher priority than AC production. First charge the battery then produce AC. If Remote Charge Limit is lower than PV excess power goes to AC according to Active Power Limit. If Active Power Limit is reached and battery Remote Charge Limit is reached, PV power is curtailed.

**Charge from PV and AC:** Charge from both PV and AC with priority on PV power. If PV production is lower than Remote Charge Limit, the battery will be charged from AC up to Active Power Limit. If PV power is larger than Remote Charge Limit the excess PV power will be directed to the AC up to the Active Power Limit beyond which the PV is curtailed.

**Maximize Export:** Discharge battery to meet max inverter AC limit. AC power is maintained to Active Power Limit, using PV power and/or battery power. If the PV power is not sufficient, battery power is used to complement AC power up to Remote Discharge Limit. In this mode, charging excess power will occur if there is more PV than the AC limit.

**Discharge to Match Load:** Discharging to the grid is not allowed. _Requires an external consumption/export meter._

**Maximize self consumption**: _Requires an external consumption/export meter._

## Export Limit Control
_Coming Soon_