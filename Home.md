# Modern Room Card

Modern Room Card is a responsive Home Assistant dashboard card for presenting a room title, a main entity, compact
header information, and one or more aligned entity rows. Version 1.0 includes a visual editor, compact and default
layouts, actions, state-aware icons, conditional appearance rules, theme compatibility, and accessible interaction.

## Documentation

- [Installation](Installation)
- [Configuration](Configuration)
- [Visual editor](Visual-Editor)
- [Conditional appearance](Conditional-Appearance)
- [Development and testing](Development-and-Testing)

## Minimal example

```yaml
type: custom:modern-room-card
title: Living room
entity: light.living_room
icon: mdi:sofa
info_entities:
  - sensor.living_room_temperature
rows:
  - entities:
      - light.ceiling
      - media_player.living_room
```

Use the repository [issue tracker](https://github.com/cybearde/ha_modern-room-card/issues) for reproducible bugs and
feature proposals.
