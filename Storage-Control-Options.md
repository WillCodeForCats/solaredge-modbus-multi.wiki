The caveates listed for [Power control options](https://github.com/WillCodeForCats/solaredge-modbus-multi/wiki/Power-Control-Options-%E2%80%90-Configuration) also apply here.

# Options available

## Storage Control Mode

* **Disabled**
* **[Maximise Self Consumption](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/3d64aa59-a49c-4356-86ef-41105721a7ad)**
* **[Time of Use](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/b0163912-07ed-4a61-93ed-ef3851463b74)**
* **[Backup Only](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/27f8e911-46cb-4fb4-9245-e4f3c1b3db08)**
* **[Remote Control](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/942e3925-5dca-4ec1-849c-2b85bb8e34da)** Allows setting the modes and charge/discharge limits below.

## Control Modes

When `Remote Control` is chosen above, you can set both the `Storage Default Mode` and `Storage Command Mode`. 

`Storage Command Mode` allows overriding the default mode for the duration set by `Storage Command Timeout`.

* **[Solar Power Only (Off)](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/0844c344-98dc-4413-a1a8-fbb06cc7f57f):** No battery charging/discharging; for using the system without storage capabilities.
* **[Charge from Clipped Solar Power](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/7437f0ce-3ab5-45a1-b997-02cdd93580a9):** If PV production > inverter maximum production for self-consumption and grid export (up to the grid export limit and never more than inverter nameplate power), charge the battery.
* **[Charge from Solar Power](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/61309d2b-5688-4449-8c87-4a357f44a1ce):** Charge battery from PV production until it is full, and only then use PV production for self-consumption and grid export.
* **[Charge from Solar Power and Grid](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/848cabc0-3881-43f5-91ec-2c46f1b6ac29):** Charge battery from PV production and grid power (if needed) until it is full. Only then use PV production for self-consumption and grid export.
* **[Discharge to Maximize Export](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/0fbf7a55-4e21-45c9-a79a-af7ef1fa40cc):** If PV production < inverter maximum production (nameplate or limited power), discharge battery for self-consumption and grid export until the inverter reaches its power limit.
* **[Discharge to Minimize Import](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/2bd8961b-b98b-45e5-99d9-07098b1050ee):** If PV production < consumption, discharge battery only for self-consumption, not for grid export. _Requires an external consumption/export meter._
* **[Maximize self consumption](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/0408dfb3-74da-42c3-a2f1-e09442728547):** Use PV production for self-consumption, then charge/discharge battery as needed to maximize self-consumption. _Requires an external consumption/export meter._

## Storage Discharge Limit

Maximum discharge rate for battery. E.g. set to 0 to stop discharging.

## Storage Charging Limit

Maximum charge rate for battery. E.g. set to 0 to stop charging.

## [Backup Reserve](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/b41c83e3-a33e-47b7-b38e-7df59ca3773d)

TODO: Document in detail

# Example configuration

[This issue](https://github.com/WillCodeForCats/solaredge-modbus-multi/issues/912) lists some example configurations.  