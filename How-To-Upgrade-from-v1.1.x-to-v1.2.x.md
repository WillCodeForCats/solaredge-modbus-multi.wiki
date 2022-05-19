Due to a beginner's mistake by not renaming this integration from the one it was based on, starting with release version 1.2.0 the directory name and domain are changing to `solaredge_modbus_multi`. This will require some manual steps to upgrade from any 1.1.x version.

**Although we did not see any lost entity history when following these instructions, be aware that loss of entity history is possible.**

Depending on how you installed the integration do one of the following:

**If you installed through HACS:**

1. Manually delete the `solaredge_modbus` folder from `config/custom_components`

    _HACS may not be able to update, re-download, or remove due the name changes._

2. Restart Home Assistant

3. Install "SolarEdge Modbus Multi-Inverter" through HACS.

4. Restart Home Assistant

5. Delete the old configuration - it will show as "Not loaded" in your integrations.

    _If you don't delete the old configuration first, entity names that already exist will get a suffix like `_2`._

6. Add the integration in Home Assistant (Configuration -> Devices & Services) and configure it.

**If you installed manually:**

1. Delete the `solaredge_modbus` folder from `config/custom_components`

2. Copy the `solaredge_modbus_multi` folder into `config/custom_components`

3. Restart Home Assistant

4. Delete the old configuration - it will show as "Not loaded" in your integrations.

    _If you don't delete the old configuration first, entity names that already exist will get a suffix like `_2`._

5. Add the integration in Home Assistant (Configuration -> Devices & Services) and configure it.