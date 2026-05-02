Since Release v3.2.3 a "Last Update" sensor is available for use in template or automation triggers. Triggers are useful for running templates that depend on multiple calculations so it doesn't run until the polling cycle is complete and all sensors are guaranteed to be up to date.

As of Release v3.2.4 the "Last Update" sensors are disabled by default. You can enable them on the device page under the Diagnostic section. These are disabled by default because they can cause unwanted entries in the Activity logs or increase your recorder database size without extra YAML configuration in Home Assistant.

To use this sensor as a template trigger:

```
template:
  - trigger:
      - platform: state
        entity_id: sensor.solaredge_i1_last_update
```

You could also use it in an automation to send an alert if it stopped updating. Pair it with a `time_pattern` trigger to keep checking the age of the last update sensor. In this example it's 5 minutes (300 seconds):

```
trigger:
  - platform: time_pattern
    minutes: "/1"

condition:
  - condition: template
    value_template: >
      {{ (now() - states('sensor.solaredge_i1_last_update') | as_datetime).total_seconds() > 300 }}

action:
  - action: notify.mobile_app_your_phone
    data:
      message: "SolarEdge inverter hasn't updated in over 5 minutes"
```

This sensor will create entries for every update, so you may want to exclude it from the Activity dashboard (logbook) or recorder.

To exclude from Activity (logbook):

```
logbook:
    exclude:
        entity_globs:
          - sensor.solaredge_*_last_update
```

Excluding from the recorder will save database space on this sensor (especially if you have frequent updates). Excluding from logbook but not recorder can be used to look for trends where retries or failures caused updates to take longer than the normal polling interval.

To exclude from recorder:
```
recorder:
    exclude:
        entity_globs:
          - sensor.solaredge_*_last_update
```

If your hub name is different than `solaredge` change it in the YAML above as appropriate.