# Integration diagnostics

Integration diagnostics give you a snapshot of internal data without having to use debug logs. This snapshot will download a JSON file with internal data from the integration. You must upload this diagnostic file with all issue reports.

Click on the integration menu from "Devices & Services" in Home Assistant, and choose "Download diagnostics" from the hub menu. 

<img width="753" alt="Screenshot 2025-03-15 at 09 11 24" src="https://github.com/user-attachments/assets/a32056ab-dff5-4823-816e-2b5b700edc29" />

# Debug logging for the integration

You can also enable/disable debug logging from this menu while the integration is running. 

To get startup debug logs: turn on debug logging, reload the integration, then turn off. When debug logging is turned off it will download a log file that you can upload with your issue report.

<img width="815" alt="Screenshot 2025-03-15 at 09 00 58" src="https://github.com/user-attachments/assets/8d445db4-494c-423d-821a-b1200809cd4a" />

# Debug logging for pymodbus in configuration.yaml

If your issue requires `pymodbus` debug logs you will have to edit `configuration.yaml` and reload Home Assistant. This is rarely needed and increases the log size.

```
logger:
    default: warning
    logs:
        pymodbus: debug
```