Due to a beginner's mistake by not renaming this integration from the one it was based on, starting with release version 1.2.0 the directory name and domain are changing to `solaredge_modbus_multi`. This will require some manual steps to upgrade.

If you are installing v1.2.0 for the first time you do not need to do anything.

**If you installed through HACS:**

1. Manually delete the `solaredge_modbus` folder from `config/custom_components`

    _HACS will not be able to update, redownload, or remove due the name changes._

2. Restart Home Assistant

3. Install "SolarEdge Modbus Multi-Inverter" through HACS.

4. Delete the old configuration - it will show as "Not loaded" in your integrations.

5. Add the integration in Home Assistant (Configuration -> Devices & Services) and configure it.


**If you installed manually:**

1. Delete the `solaredge_modbus` folder from `config/custom_components`

2. Copy the `solaredge_modbus_multi` folder into `config/custom_components`

3. Restart Home Assistant

4. Delete the old configuration - it will show as "Not loaded" in your integrations.

5. Add the integration in Home Assistant (Configuration -> Devices & Services) and configure it.