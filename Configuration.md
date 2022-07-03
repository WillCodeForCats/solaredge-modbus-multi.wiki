## Enabling Modbus/TCP
1. Enable WiFi Direct on the inverter by switching the red toggle switch on the inverter to "P" position for less than 5 seconds.
2. Connect to the inverter access point like you would for a normal network. The WiFi password is published at the right side of the inverter, OR scan the QR code on the side of your inverter.
3. Open up a browser and go to http://172.16.0.1 then click on Site Communication. From this page you can enable Modbus/TCP.

![Screenshot_20220702-171625_Chrome](https://user-images.githubusercontent.com/48533968/177019957-f6056ffc-62f5-4227-bc8e-a50981fe3a39.png) ![Screenshot_20220702-171650_Chrome](https://user-images.githubusercontent.com/48533968/177019959-1d527eca-9c8d-457d-b878-4863445a592d.png) ![Screenshot_20220702-171713_Chrome](https://user-images.githubusercontent.com/48533968/177019960-7e1b5555-37c1-46c3-8a22-638081f104d4.png)

This only needs to be done on the Leader (Master) inverter with the IP (network) connection.

### Wi-Fi Incompatibility with Modbus/TCP
There have been reports that newer SolarEdge firmware versions block Modbus/TCP over wireless connections. You may need to contact SolarEdge to downgrade firmware if this is the case, or switch to using the wired Ethernet port on your inverter (recommended).

One possibility is an external device connected to the inverter's Ethernet port such as a [TP-Link TL-WR802N](https://www.tp-link.com/us/home-networking/wifi-router/tl-wr802n/). It supports a "client mode" which allows devices that require a wired connection to access an existing Wi-Fi network.

## Inverter Configuration
Important: The inverters must have sequential unit IDs (i.e. 1, 2, 3, ...). Either RS485 bus can be used for your inverter chain is on as long as it's configured as SolarEdge leader/follower (master/slave). If you have meters connected, the meter ID can overlap an inverter Device ID because they're on different RS485 busses (the SolarEdge meter ships with default ID 2).

You can configure the starting inverter address with the "Inverter Modbus Address (Device ID)" option when setting up the integration. This will be the starting device address if "Number of Inverters" is greater than 1. For example, if you configure the Device ID to 4 and Number of Inverters to 3, then your inverters will be addressed as IDs 4, 5, 6. The default is 1, which will address additional inverters as 2, 3, 4, etc.

If you only have one inverter, leave "Number of Inverters" set to the default of 1.

Meters will be automatically detected by default. If you want to enable battery auto-detection, configure the integration after adding it (see Integration Configuration Options).

## Additional Inverters
Make sure the Device ID of your second (or third, forth, etc. ) inverter is set correctly on the RS485 connection. Each inverter on the bus must have a unique Device ID. If your Leader/Master inverter is Device ID 1, then the Follower/Slave inverters must start with Device ID 2 and increase by one.

![Screenshot_20220206-074745_Chrome](https://user-images.githubusercontent.com/48533968/152689438-9b742842-e5b2-4c36-a4f2-a61bd41d07a1.png) ![Screenshot_20220206-074750_Chrome](https://user-images.githubusercontent.com/48533968/152689441-d1cd15ad-e4ed-4f87-a7f1-66a2c02b3fba.png) ![Screenshot_20220206-074756_Chrome](https://user-images.githubusercontent.com/48533968/152689442-c3f5157e-f5df-44ce-8096-cff294758d46.png)

If the Device ID is not set correctly the inverters can still report data to SolarEdge, but will not work with Modbus/TCP or this integration.

Depending on the firmware version of your inverter it may read Master or Leader for the first inverter, and Slave or Follower for additional inverters.

## Integration Configuration Options
After setting up the integration, you can configure it by clicking on the "configure" button on your integrations panel:

<img width="314" alt="Screen Shot 2022-06-10 at 5 46 27 PM" src="https://user-images.githubusercontent.com/48533968/173166027-80e876c9-4d3f-47b7-9370-01f5fc423e7c.png">

### Polling Frequency
Default 300 seconds (5 minutes). This option changes how often the inverters are polled for updates.

### Single Device Entity
This option changes the presentation of static device information. Default is enabled.

Select this option to use the `_device` entity for device information. They will be attributes of the entity.

Disable this option to create individual sensor entities for device information.

### Auto-Detect Meters
Automatically look for and add meter devices on start up. Default is enabled.

### Auto-Detect Batteries
Automatically look for and add battery devices on start up. Default is disabled.

Battery registers are not officially supported by SolarEdge. Use at your own risk!

<img width="406" alt="Screen Shot 2022-06-10 at 5 46 36 PM" src="https://user-images.githubusercontent.com/48533968/173166026-c0f51bc0-0516-4e6b-8813-fc50168351ce.png">
