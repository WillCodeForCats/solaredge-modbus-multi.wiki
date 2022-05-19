Due to a beginner's mistake by not renaming this integration from the one it was based on, starting with release version 1.2.0 the directory name and domain are changing to `solaredge_modbus_multi`. This will require some manual steps to upgrade from any 1.1.x version.

* This is a one way update: you will not be able to downgrade to any v1.1.x version
* Make sure you have a full backup before making changes - backups are always best practice.

**We did not see any lost entity history when following these instructions, however, be aware that loss of entity history is possible.** 

Depending on how you installed the integration do one of the following:

**If you installed through HACS:**

1. Manually rename the `solaredge_modbus` folder in `config/custom_components` to `solaredge_modbus_multi`

2. Restart Home Assistant

3. Update through HACS to v1.2.0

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