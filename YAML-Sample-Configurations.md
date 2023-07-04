# Dashboard for Controls
This dashboard is an example of site limit and storage controls in groups of related controls.

```
  - theme: Backend-selected
    title: SolarEdge Controls
    path: solaredge-controls
    badges: []
    cards:
      - type: entities
        entities:
          - entity: select.solaredge_i1_storage_control_mode
            name: Storage Control Mode
          - entity: select.solaredge_i1_storage_default_mode
            name: Storage Default Mode
          - entity: number.solaredge_i1_storage_charge_limit
            name: Charge Limit
          - entity: number.solaredge_i1_storage_discharge_limit
            name: Discharge Limit
        title: I1 Storage Control
      - type: entities
        entities:
          - entity: select.solaredge_i1_storage_command_mode
            name: Command Mode
          - entity: number.solaredge_i1_storage_command_timeout
            name: Command Timeout
        title: I1 Command Mode
      - type: entities
        entities:
          - entity: select.solaredge_i1_ac_charge_policy
            name: AC Charge Policy
          - entity: number.solaredge_i1_ac_charge_limit
            name: AC Charge Limit
          - entity: number.solaredge_i1_backup_reserve
            name: Backup Reserve
        title: I1 AC Charge Policy
      - type: entities
        entities:
          - entity: select.solaredge_i1_limit_control_mode
            name: Limit Control Mode
          - entity: select.solaredge_i1_limit_control
            name: Limit Mode
          - entity: number.solaredge_i1_site_limit
            name: Site Limit
          - entity: switch.solaredge_i1_negative_site_limit
            name: Negative Site Limit
          - entity: switch.solaredge_i1_external_production
            name: External Production
          - entity: number.solaredge_i1_external_production_max
            name: External Prod Max
        title: I1 Site Limits
        show_header_toggle: false
```

![Dashboard for controls](https://github.com/WillCodeForCats/solaredge-modbus-multi/blob/main/doc/example_controls.png)