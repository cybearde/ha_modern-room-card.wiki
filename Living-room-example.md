# Living room example

A complete Modern Room Card configuration matching the showcase dashboard. It demonstrates a state-aware main icon, header information, aligned entity rows, and conditional appearance.

## YAML

```yaml
type: custom:modern-room-card
title: Living room
entity: input_boolean.floor_lamp
icon: mdi:sofa-outline
show_icon: true
state_color: true
title_size: 24
content_size: large
tap_action:
  action: toggle
info_entities:
  - entity: sensor.test_room_temperature
    format: precision1
  - entity: sensor.test_room_humidity
rows:
  - content_alignment: left
    entities:
      - entity: input_boolean.ceiling_light
        name: Ceiling
        show_icon: true
        tap_action:
          action: toggle
      - entity: input_boolean.floor_lamp
        name: Floor lamp
        show_icon: true
        tap_action:
          action: toggle
  - content_alignment: right
    entities:
      - entity: input_boolean.room_occupied
        name: Presence
        show_icon: true
      - entity: input_select.room_mode
        name: Scene
        show_icon: true
appearance:
  transition: subtle
  states:
    - entity: input_boolean.floor_lamp
      condition: equals
      value: 'on'
      background: linear-gradient(135deg, rgba(30, 80, 74, 0.96), rgba(56, 38, 91, 0.96))
      foreground: '#ffffff'
      accent: entity-color
      priority: 10
```

The entity IDs above are the sample helpers and sensors used by the project’s local Home Assistant showcase. Replace them with entities from your own installation. For field details, see [Configuration](Configuration) and [Conditional-Appearance](Conditional-Appearance).