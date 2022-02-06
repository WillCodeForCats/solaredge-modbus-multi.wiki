Make sure the Device ID of your second (or third, forth, etc. ) inverter is set correctly on the RS485 connection. Each inverter on the bus must have a unique Device ID. If your Leader/Master inverter is Device ID 1, then the Follower/Slave inverters must start with Device ID 2 and increase by one.

![Screenshot_20220206-074745_Chrome](https://user-images.githubusercontent.com/48533968/152689438-9b742842-e5b2-4c36-a4f2-a61bd41d07a1.png) ![Screenshot_20220206-074750_Chrome](https://user-images.githubusercontent.com/48533968/152689441-d1cd15ad-e4ed-4f87-a7f1-66a2c02b3fba.png) ![Screenshot_20220206-074756_Chrome](https://user-images.githubusercontent.com/48533968/152689442-c3f5157e-f5df-44ce-8096-cff294758d46.png)

If the Device ID is not set correctly the inverters can still report data to SolarEdge, but will not work with Modbus/TCP or this integration.

Depending on the firmware version of your inverter it may read Master or Leader for the first inverter, and Slave or Follower for additional inverters.