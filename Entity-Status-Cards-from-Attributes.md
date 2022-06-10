Starting with v2.0.0 status information is available as attributes.

This is an example how to use the status attribute to display in an entity card:

```
type: entities
entities:
  - type: attribute
    entity: sensor.solaredge_i1_status
    attribute: status_text
  - type: attribute
    entity: sensor.solaredge_i2_status
    attribute: status_text
```
OR
```
type: entities
entities:
  - type: attribute
    entity: sensor.solaredge_i1_status
    attribute: description
  - type: attribute
    entity: sensor.solaredge_i2_status
    attribute: description
```

The examples above will display like this:

<img width="511" alt="Screen Shot 2022-06-10 at 3 33 02 PM" src="https://user-images.githubusercontent.com/48533968/173158910-e0946511-9e13-46b0-a633-6f0d9eadf78d.png">

