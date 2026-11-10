# SolarEdge Modbus Multi Integration

This integration provides Modbus/TCP local polling to one or more SolarEdge inverters for Home Assistant. Each inverter can support three meters and three batteries over Modbus/TCP. It works with single inverters, multiple inverters, meters, and batteries. It has significant improvements over similar integrations, and `solaredge_modbus_multi` is actively maintained.

By default, only features which are officially documented on the SolarEdge website are enabled: inverters, synergy inverters, and meters. All of the battery (read only) and control features (read/write battery and limit controls) can be enabled by configuring the hub after you add it to your Home Assistant. Support for batteries and controls is from documentation not publicly available on the SolarEdge website or through user discovery and may not be supported by SolarEdge.

## Installation
Install with Marketplace (Home Assistant 2026.11 and later): Go to **Settings** → **Marketplace** and search for "SolarEdge Modbus Multi".

Install with [HACS](https://hacs.xyz) (before Home Assistant 2026.11): Search for "SolarEdge Modbus Multi" in the default repository.

Either way, you can also use this link to open the integration's page directly:

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=WillCodeForCats&repository=solaredge-modbus-multi&category=integration)

OR

Download the [latest release](https://github.com/WillCodeForCats/solaredge-modbus-multi/releases) and copy the `solaredge_modbus_multi` folder into to your Home Assistant `config/custom_components` folder.

After rebooting Home Assistant, this integration can be configured through the integration setup UI. It also supports options, repair issues, and reconfiguration through the user interface.

## Major Features
* Inverter support for 1 to 32 SolarEdge inverters.
* Meter support for 1 to 3 meters per inverter.
* Battery support for 1 to 3 batteries per inverter (SolarEdge proprietary).
* SunSpec DER Battery reporting (SunSpec model 713).
* Automatically detects meters and batteries.
* Supports site limit and storage controls.
* Supports Three Phase Inverters with Synergy Technology.
* Polling frequency configuration option (1 to 86400 seconds).
* Auto-discovers inverters via Fast Scan (IDs 1–32), Complete Scan (IDs 1–247), or manual device ID list.
* Connects locally using Modbus/TCP - no cloud dependencies.
* Informational sensor for device and its attributes
* Supports status and error reporting sensors.
* User friendly: Config Flow, Options, Repair Issues, and Reconfiguration.

### More Features
* Complete device and entity category support in Home Assistant.
* Supports the Energy Dashboard and Long Term Statistics.
* Robust error handling and polling cycle handling.
* Dynamic loading/reloading and configurable options through Home Assistant UI.
* Opens a connection every poll cycle instead of holding it open (with option to hold open).
* Meter events: shows one or more active meter events as an attribute, or an empty list if no events.
* Sensors that are unsupported or invalid are treated as "unavailable".
* Avoids stale sensor data by changing state to "unavailable" if an update fails.
* Sensors with units VA, var, VAh, and varh are considered advanced types, disabled by default to avoid sensor clutter.
* Validates sensors based on SunSpec model.
* Uses a current version of pymodbus.

## Removal
  This integration follows standard integration removal. No extra steps are required.

### Remove the integration entries
  1. In Home Assistant, go to **Settings** → **Devices & services** and select **SolarEdge Modbus Multi**.
  2. Next to the entry, select the three-dot menu and then **Delete**.
  3. Repeat for each entry if you have more than one.

### Remove the integration files
Delete all integration entries first. Marketplace will not uninstall an integration that still has entries, including ignored ones.
  
If you installed with Marketplace (Home Assistant 2026.11 and later), go to **Settings** → **Marketplace**, open **SolarEdge Modbus Multi**, and uninstall it. Home Assistant shows a repair asking you to restart; the integration is not fully removed until you do.

If you installed with HACS (before Home Assistant 2026.11), open **HACS**, find **SolarEdge Modbus Multi**, select the three-dot menu, and then **Remove**.

If you installed manually, delete the `solaredge_modbus_multi` folder from your `config/custom_components` folder.

Restart Home Assistant after removing the files.

### Things removal does not change
  * Settings written to the inverter using power control or storage control options stay on the inverter. If you changed them, set them back to the
  values you want before removing the integration.
  * Long term statistics stay in the recorder database. You can remove them in **Developer tools** → **Statistics**.
  * Automations, scripts, template sensors, and dashboards that use this integration's entities are not changed. Update or remove them yourself.
