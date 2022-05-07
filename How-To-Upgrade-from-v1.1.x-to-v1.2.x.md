**_WORK IN PROGRESS - STEPS HAVE NOT BEEN FULLY TESTED_**

Due to a beginner's mistake by not renaming this integration from the one it was based on, starting with release version 1.2.0 the directory name and domain are changing to `solaredge_modbus_multi`. This will require some manual steps to complete the change.

Before upgrading to v1.2.0 follow these steps:
1) Remove the integration through HACS.

2) Restart Home Assistant

3) Add the integration through HACS.

4) Add the integration in Home Assistant (Configuration -> Devices & Services) and configure it.


If you already upgraded to v1.2.0 through HACS, follow these steps:
1) Delete the integration in Home Assistant (Configuration -> Devices & Services)

2) Delete the `solaredge_modbus` directory in `config/custom_components`

3) Restart Home Assistant

4) Add the integration in Home Assistant (Configuration -> Devices & Services) and configure it.

