Warning: These options can violate utility agreements, alter your utility billing, may require special equipment, and overwrite provisioning by SolarEdge or your installer. Use at your own risk!

By enabling these functions the user agrees that if something bad happens, or a large bill is generated, or you change a setting required by local laws or utility agreements, it's your problem. Don't open an issue to complain about settings: power control functions are disabled by default for this reason. If you know what you are doing and you recorded the original settings in case there are problems so you can revert to the last known good configuration, then you should be relatively safe.

Before you can send commands to your inverters you will need to enable Power Control Options. Read the [Integration Configuration Options section of the wiki.](https://github.com/WillCodeForCats/solaredge-modbus-multi/wiki/Configuration#integration-configuration-options)

Please note: after sending a command to your inverters it may take some time for them to process commands. During this time some inverters become unresponsive or return bad data, which can cause entities to become unavailable until the next successful update cycle. You can try to work around this by adjusting the value of the Inverter Command Delay option (default 0 seconds).

If you're upgrading from a different integration, be aware that many of the names used here are difference since this integration prefers names based on similar settings available in the SolarEdge portals and SetApp.

## Site Limit Control

**Total**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/b7e3e8df-9bcb-4cc3-b8b6-62ac6c637ba8)

Limit Control is done as a total of all phases.

**Per Phase**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/7bf59ba5-51af-456b-b9b8-81a9c2bcecc9)

Limit Control is done on a per phase basis.

## Site Limit Control Mode

**Disabled**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/322ef591-3379-46bc-925f-537ec9c794c1)

Site Limit is not used to control export or production. i1_site_limit will be greyed out and in the entity-list it will be shown as unavailable until you select one of the values below for Limit Control Mode.

**Export Control (Export/Import Meter)**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/f7037f13-e348-4e85-8248-aff55f26662f)

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/7487bf78-d7ab-4cda-b07e-d41a3acdcdd5)

The Site Limit is an export control using a Export/Import Meter for feedback. _Requires an external export/import meter._

**Export Control (Consumption Meter)**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/ef559526-7f16-4c8e-9aa2-ffa25ae5f450)

The Site Limit is an export control using a Consumption Meter for feedback. _Requires an external consumption meter._

**Production Control**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/98a50886-4d83-47bf-b2a2-ab9ac9377238)

The Site Limit is a PV production control.

**External Production**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/3d55d323-8e92-4bf5-b503-beaf00b8bc1a)

Enable when there is an additional non-SolarEdge power source (such as a third-party inverter) in the system.

Calculated meters will only be sent if there is a production meter configured to measure the external power source.

**Negative Site Limit**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/4a655c47-7503-4421-b19c-99f7fb8e063e)

Site limit is used to set a minimum import power requirement.

The system will not start production until the minimum import requirement is met.

**Grid Control**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/ff7acb12-6a82-4e6a-979f-0377de178c2d)

**Refresh**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/caf12de8-54ba-490c-9d32-bee8c01e207c)

## AC Charge Policy

**Disabled**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/8d527b84-28e8-4620-8c31-d0ae49f29b94)

**Always Allowed**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/3cd1c7e7-6953-4277-a4a8-044216aafa7a)

**Fixed Energy Limit**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/ccc5efa5-ee25-4e33-9c66-0281e6d6d231)

**Percent of Production**

![image](https://github.com/WillCodeForCats/solaredge-modbus-multi/assets/79175134/afc918b0-6207-4162-8fa5-5b2fd95ce611)



