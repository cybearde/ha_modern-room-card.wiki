# Configuration

## Card options

| Option | Purpose |
| --- | --- |
| `type` | Required: `custom:modern-room-card` |
| `title` | Card heading; defaults to the main entity's friendly name when available |
| `entity` | Main entity shown in the header |
| `icon` | Optional main icon override |
| `show_icon` | Show or hide the main icon |
| `state_color` | Use Home Assistant's state-aware color for the main icon; enabled by default |
| `layout` | `default` or `compact` |
| `title_size` | Title size in pixels from 12 through 40 |
| `title_wrap` | `auto`, `wrap`, or `ellipsis` |
| `content_size` | `small`, `default`, or `large` |
| `info_entities` | Compact entities at the inline end of the header |
| `rows` | Normal content entities grouped into aligned rows |
| `appearance` | Conditional card appearance rules |
| `tap_action` | Header tap action |
| `hold_action` | Header hold action |
| `double_tap_action` | Header double-tap action |
| `card_styles` | Advanced CSS custom-property overrides scoped to the card |

## Complete example

```yaml
type: custom:modern-room-card
title: Living room
entity: light.living_room
icon: mdi:sofa
show_icon: true
state_color: true
layout: compact
title_size: 22
title_wrap: ellipsis
content_size: default
tap_action:
  action: toggle
info_entities:
  - entity: sensor.living_room_temperature
    format: precision1
  - entity: sensor.living_room_humidity
    format: precision0
rows:
  - content_alignment: left
    entities:
      - entity: light.ceiling
        name: Ceiling
        tap_action:
          action: toggle
      - entity: media_player.living_room
        name: Media
  - content_alignment: right
    entities:
      - entity: climate.living_room
        show_name: false
```

## Rows and empty slots

All normal content entities belong to `rows`; `info_entities` is reserved for the header. Each row accepts
`content_alignment: left`, `center`, or `right`.

An empty object reserves an invisible slot. Use `width` to give it an explicit width:

```yaml
rows:
  - content_alignment: center
    entities:
      - entity: light.office
      - {}
      - width: 12
      - entity: climate.office
```

The default empty width is controlled by `--modern-room-card-empty-slot-width`.

## Entity options

Entries in `info_entities` and row `entities` accept an entity ID or an object. Common object keys are:

`entity`, `name`, `attribute`, `unit`, `icon`, `show_icon`, `show_name`, `show_state`, `state_color`, `toggle`,
`format`, `hide_unavailable`, `hide_if`, `styles`, `template`, `tap_action`, `hold_action`, and
`double_tap_action`.

Supported formats are `relative`, `total`, `date`, `time`, `datetime`, `brightness`, `duration`, `duration-m`,
`kilo`, `invert`, `position`, and `precision0` through `precision9`.

Conditions in `hide_if.conditions` and `icon.conditions` support `equals`, `not_equals`, `above`, and `below`.
A condition can inspect the current value or specify another `entity` and optional `attribute`.

Missing row and info entities are omitted. A missing main entity does not remove the title or remaining content.
An unavailable displayed attribute uses `—` until a value is available.

## Actions

The card delegates actions to Home Assistant's action handler. Supported action types include `more-info`, `toggle`,
`navigate`, `url`, `perform-action`, `assist`, `fire-dom-event`, `none`, and legacy `call-service`.

```yaml
tap_action:
  action: perform-action
  perform_action: light.turn_on
  target:
    entity_id: light.living_room
  data:
    brightness_pct: 60
hold_action:
  action: assist
  start_listening: false
```

In the visual editor, **Default** removes an action override; **None** explicitly disables the action. Enter and
Space activate a focused clickable control. Hold and double-tap recognition are enabled only when configured.

## Layout and sizing

`layout: compact` reduces spacing while preserving the same configuration model. These geometry variables can be
overridden through `card_styles`:

```yaml
card_styles:
  --modern-room-card-compact-padding: 8px
  --modern-room-card-compact-entity-gap: -8px
  --modern-room-card-compact-entity-top: -12px
  --modern-room-card-compact-entity-inline-offset: -2px
  --modern-room-card-compact-row-icon-top: 4px
  --modern-room-card-compact-row-icon-inline-offset: -2px
  --modern-room-card-compact-main-width: 32px
```

The older `--modern-room-card-compact-entity-left` and `--modern-room-card-compact-row-icon-left` variables remain
fallback aliases. Prefer the logical `*-inline-offset` names because they mirror correctly in RTL layouts.

`title_size` affects title typography independently. `content_size` scales icons, labels, states, and placeholders.
Advanced configurations can override `--modern-room-card-title-size` and `--modern-room-card-content-scale`.
