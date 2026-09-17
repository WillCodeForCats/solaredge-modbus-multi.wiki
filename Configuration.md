**Important: If you have more than one inverter chained as Leader/Followers, each one must have a different device IDs.** The Device IDs will be configured in the Inverter Device ID List in Home Assistant. The RS485 bus can be used for your inverter chain is on as long as it's configured as SolarEdge Leader with one or more Followers. The default Device ID is `1`. Each inverter must have a unique Device ID for Modbus/TCP. The SolarEdge monitoring platform still works if there are duplicate Device IDs, but modbus will not.

SolarEdge inverters only allows one Modbus/TCP connection at a time. Additional TCP connection attempts will result in a "connection refused" error. This integration polls by default and is compatible with other polling-type connections. Other integrations that open an exclusive connection must be disabled or removed. 

## Enabling Modbus/TCP
### For SetApp inverters without LCD
1. Enable WiFi Direct on the inverter by switching the red toggle switch on the inverter to "P" position for less than 5 seconds.
2. Connect to the inverter access point like you would for a normal network. The WiFi password is published at the right side of the inverter, OR scan the QR code on the side of your inverter.
3. Open up a browser and go to http://172.16.0.1 then click on Site Communication. From this page you can enable Modbus/TCP.

Note: If 172.16.0.1 doesn't load look in your network details to see what the DHCP router address is. Use the "router" address to access the inverter through a web browser.

![Screenshot_20220702-171625_Chrome](https://user-images.githubusercontent.com/48533968/177019957-f6056ffc-62f5-4227-bc8e-a50981fe3a39.png) ![Screenshot_20220702-171650_Chrome](https://user-images.githubusercontent.com/48533968/177019959-1d527eca-9c8d-457d-b878-4863445a592d.png) ![Screenshot_20220702-171713_Chrome](https://user-images.githubusercontent.com/48533968/177019960-7e1b5555-37c1-46c3-8a22-638081f104d4.png)

This only needs to be done on the Leader (or single) inverter with the IP network connection.

**IMPORTANT: The integration must connect to the inverter within 2 minutes the first time you enable Modbus/TCP.** After this the port will remain open. If you wait longer than two minutes turn Modbus/TCP off and then on again.

## Network Security

Modbus/TCP has no built-in authentication or encryption. **All communication with the inverter is plaintext and unauthenticated.** Anyone with TCP access to the inverter's Modbus port can read register data or send control commands — including power limits, storage modes, and site limits.

**Required:** The inverter's Modbus port should be firewalled so only the Home Assistant host can reach it. Do not expose the Modbus port to an untrusted network segment.

Enabling Power Control Options (storage control, site limit control) on an inverter reachable by untrusted hosts is a safety risk.


## Inverter Configuration
**Important: If you have more than one inverter chained as Leader/Followers, each one must have a different device IDs.** The Device IDs will be configured in the Inverter Device ID List in Home Assistant. The RS485 bus can be used for your inverter chain is on as long as it's configured as SolarEdge Leader with one or more Followers. The default Device ID is `1`. Each inverter must have a unique Device ID for Modbus/TCP. The SolarEdge monitoring platform still works if there are duplicate Device IDs, but modbus will not.

If you only have one inverter: the default Device ID is 1 and no other changes are required beyond enabling Modbus/TCP.

### On the Leader (or single) inverter

![Screenshot_20220702-171625_Chrome](https://user-images.githubusercontent.com/48533968/177020018-dd283bb7-5073-4c89-931d-a10d3f11b5a1.png) ![Screenshot_20220702-171650_Chrome](https://user-images.githubusercontent.com/48533968/177020022-c64cc8c5-992b-402d-b9cf-494263a4af0a.png) ![Screenshot_20220702-171947_Chrome](https://user-images.githubusercontent.com/48533968/177020027-b158b0c2-5ee6-4ceb-98f4-5c79e9c9ce75.png)

### On a Follower inverter

![Screenshot_20220702-171625_Chrome](https://user-images.githubusercontent.com/48533968/177020082-27b3ca14-b5d7-4fe0-bb92-a747328e22cf.png) ![Screenshot_20220702-172028_Chrome](https://user-images.githubusercontent.com/48533968/177020100-2def999f-782f-401b-8814-7fb8a143e629.png) ![Screenshot_20220702-172041_Chrome](https://user-images.githubusercontent.com/48533968/177020101-1fac1c64-278c-474f-851a-f6966ee62646.png)

Each inverter on the bus must have a unique Device ID. If the Device ID is not set correctly the inverters can still report data to SolarEdge, but will not work with Modbus/TCP.

Depending on the firmware version of your inverter it may read Master or Leader for the first inverter, and Slave or Follower for additional inverters.

### Meter Settings
The RS485 meter Device ID does not conflict with an inverter's Device ID when they are on different RS485 busses. The SolarEdge meter ships with default ID 2.

![Screenshot_20220702-171650_Chrome](https://user-images.githubusercontent.com/48533968/177020206-c76678c2-fc2d-49e2-b02f-406cf3a85cee.png)
![Screenshot_20220702-173918_Chrome](https://user-images.githubusercontent.com/48533968/177020357-6a4f33db-cdc9-478e-a53f-f49d944503d2.png)
![Screenshot_20220702-173931_Chrome](https://user-images.githubusercontent.com/48533968/177020302-8806cba0-c908-4d25-9f7f-d8dab1102e32.png)

### For inverters with LCD or without SetApp or without WiFi Direct mode
Note that these inverters (like SE5000H) can also have Modbus/TCP enabled. To do so:
1. Enter Installer mode on the inverter by pressing the "OK" button for 5 seconds and entering the installer password. The default password is "12312312", which maps to "⬆️⬇️✅⬆️⬇️✅⬆️⬇️" buttons on the inverter.
2. Go to "Communications" menu, then "LAN setup", where there will be an option to enter port for Modbus/TCP.
3. While you are there, if you have a multi-inverter configuration, check that Modbus IDs are set up correctly and no two identical Modbus IDs are used on the same RS485 interface. If you update Modbus IDs, ensure that inverter IDs are sequential and the master inverter has the ID of 1.

**IMPORTANT: The integration must connect to the inverter within 2 minutes the first time you enable Modbus/TCP.** After this the port will remain open. If you wait longer than two minutes turn Modbus/TCP off and then on again.

## Integration Configuration

In Home Assistant, add a new integration and search for "SolarEdge Modbus Multi".

<img width="477" alt="Screenshot 2024-08-28 at 10 37 26" src="https://github.com/user-attachments/assets/8d6d961c-38cf-40cd-b58e-4b12df1d7d38">

Enter the IP address or host name of your inverter with Modbus/TCP enabled. The default port number is 1502.

The Inverter Device ID List accepts the following configurations:

* List: `1,2,3,4` or `1,3,10`
* Range: `1-4` becomes `1,2,3,4`
* Combination: `1-3,5,10` becomes `1,2,3,5,10`

If you only have one inverter, leave it at the default setting of `1`. Otherwise, set this to the Device IDs in your Leader/Follower chain.

Meters will be automatically detected by default. If you want to enable battery auto-detection, configure the integration after adding it (see Integration Configuration Options).

**Important: SolarEdge inverters only allows one Modbus/TCP connection at a time.** Other integrations that connect to the same inverter using Modbus/TCP must be disabled or removed. Additional TCP connection attempts will result in a "connection refused" error. You can use multiple instances of `solaredge-modbus-multi` as long as the *Close Connection After Polling* option is enabled. You can also use a modbus proxy (this integration has not been tested with proxies).

## Integration Configuration Options
After setting up the integration, you can configure it by clicking on the gear icon "configure" button on your integrations panel for the hub:

<img width="791" height="513" alt="Screenshot 2026-09-17 at 10 29 03" src="https://github.com/user-attachments/assets/359c1b9a-d608-4390-9e5b-09e5fb7710b6" />

<img width="582" height="830" alt="Screenshot 2026-09-17 at 10 27 31" src="https://github.com/user-attachments/assets/5deecc67-778a-4ae9-8480-b653d3eb6538" />

### Polling Frequency
Default 300 seconds (5 minutes). This option changes how often the inverters are polled for updates.

### Close Connection After Polling

When enabled, this option will tell the integration to close the connection after each successful polling cycle. The default (disabled) is to let the modbus-connection library handle closing and/or reopening the connection when polling cycle completes.

### Auto-Detect Meters
Automatically look for and add meter devices on start up. Default is enabled.

### Auto-Detect Batteries
Automatically look for and add battery devices on start up. It enabled both the SolarEdge proprietary battery data and the SunSpec DER battery standard (Model 713). Default is disabled.

The proprietary battery registers are not officially supported by SolarEdge. If you enable this and your batteries aren't detected, read [Known Issues: Not All Inverters Support Battery Data](https://github.com/WillCodeForCats/solaredge-modbus-multi/wiki/Known-Issues#not-all-inverters-support-battery-data)

DER Battery (SunSpec Model 713) reporting appears to be available on most inverters as a standard. However, it only provides one SOC value per inverter. If you have multiple batteries they will be aggregated into a single SOC reading instead of per-battery readings. SolarEdge does not provide any other data besides SOC through this method. If your inverter does not have a battery it will always report a value of 0% for SOC.

### Auto-Detect Additional Entities
This option tries to detect support for Dynamic Power Control and Grid Control settings on the inverters.

### Power Control Options
This option allows enabling storage controls and site limit controls.

Warning: The Power Control Options can violate utility agreements, alter your utility billing (i.e increase your bills if used improperly), may require special equipment to be installed (such as meters), and overwrite provisioning by SolarEdge or your installer. Use at your own risk!

### Modbus Request Timeout
This configures the amount of time the integration will wait for a response from the inverter after sending a request.

Default: 3 seconds.

### Inverter Command Delay
After sending a command the integration will space the next request (reads or writes) to the inverter by the configured number of seconds. Some inverters may refuse reads or return bad data while processing a command.

Default: 0 seconds.

## Battery Options
Additional options for batteries are available when Auto-Detect Batteries is enabled.

<img width="407" alt="Screenshot 2024-05-22 at 11 09 28" src="https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/48533968/d8373af6-de8a-49f0-b5a9-ef4c4840bbbf">

### Allow Battery Energy to Reset
This option is used with batteries that do not treat battery energy import and export as lifetime counters. When enabled, this option allows battery energy to go backwards or reset to zero. For more information see: [Known Issues -> Battery Energy](https://github.com/WillCodeForCats/solaredge-modbus-multi/wiki/Known-Issues#battery-energy). The default is disabled.

If battery energy values go backwards (current poll value is less than previous polled value), the warning messages `Battery Import Energy went backwards` or `Battery Export Energy went backwards` will be logged. When this option is disabled the affected entities will change to unavailable state until the polled value is equal to or greater than the previous value. If it is enabled the backwards polled value will be displayed.

### Update Cycles to Reset Battery Energy
This number of polling intervals must pass before a battery energy value is allowed to reset. A value of `0` means immediately.

### Battery Rating Adjustment
Some batteries may report some values that are higher than their rated (nameplate) values. Setting this option allows related sensors to display values over the rated values in validation checks.

Default: 0 percent. Valid range: 0-100 percent.

## Power Control Options

By enabling these functions the user agrees that if something bad happens, or a large bill is generated, or you change a setting required by local laws or utility agreements, it's your problem. Don't open an issue to complain about settings: power control functions are disabled by default for this reason. If you know what you are doing and you recorded the original settings in case there are problems so you can revert to the last known good configuration, then you should be relatively safe.

<img width="609" alt="Screen Shot 2022-11-27 at 10 29 43 PM" src="https://user-images.githubusercontent.com/48533968/204208949-f890f7ff-6ed1-4c1d-ab56-89dfd2636c4a.png">

### Enable Storage Control
This option enables commands related to battery storage. The default is disabled.

### Enable Site Limit Control
This option enables commands related to export sites limits and production site limits. The default is disabled.

## Advanced Configuration with YAML

The `solaredge-modbus-multi` supports some settings in `configuration.yaml` for advanced users.

These options are available for YAML configuration (default values shown below):
```
solaredge_modbus_multi:
  retry:
    time: 1000  # First attempt in milliseconds.
    ratio: 2  # Time multiplier between each attempt.
    limit: 6  # Number of attempts before failing.
```

For example, if you want to change the retry logic to retry up to 15 times at a fixed interval of 10 seconds (up to 2.5 minutes before changing to unavailable state) you would use settings like this:

```
solaredge_modbus_multi:
  retry:
    time: 10000 
    ratio: 1
    limit: 15
```

These settings could be changed in `config.py` but placing them in YAML config allows changes to be persistent across updates. These settings are not in the configuration options UI because they can cause undesirable results. Setting `time` and/or `ratio` too high will result in extreme polling delays.