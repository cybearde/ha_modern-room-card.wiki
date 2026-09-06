# Conditional appearance

The optional `appearance` block changes the card when an entity state or attribute matches. Rules are opt-in; when
none match, normal Home Assistant theme styling remains active.

```yaml
appearance:
  transition: subtle
  states:
    - entity: light.living_room
      attribute: brightness
      condition: above
      value: 128
      priority: 10
      background: rgba(255, 152, 48, 0.12)
      accent: rgb(255, 152, 48)
      foreground: var(--primary-text-color)
      opacity: 0.8
```

## Rule options

| Option | Description |
| --- | --- |
| `entity` | Required entity to evaluate |
| `attribute` | Optional attribute; otherwise the state is evaluated |
| `condition` | `equals`, `not_equals`, `above`, or `below` |
| `value` | Required comparison value |
| `priority` | Numeric priority; defaults to 0 |
| `background` | CSS background value or `entity-color` |
| `accent` | CSS color value or `entity-color` |
| `foreground` | Explicit text/foreground CSS color |
| `opacity` | Background-only opacity from 0 through 1 |

Every matching rule is evaluated. The highest numeric priority wins. The first matching rule in configuration order
wins a priority tie. Missing, `unknown`, and `unavailable` entities do not match.

## Examples

```yaml
appearance:
  transition: subtle
  states:
    - entity: binary_sensor.living_room_smoke
      condition: equals
      value: "on"
      background: var(--error-color)
      accent: var(--error-color)
      foreground: white
      priority: 100
    - entity: light.living_room
      condition: equals
      value: "on"
      background: entity-color
      accent: entity-color
      opacity: 0.12
      priority: 10
```

An attribute and numeric threshold can be used for environmental states:

```yaml
appearance:
  states:
    - entity: climate.living_room
      attribute: current_temperature
      condition: above
      value: 27
      background: linear-gradient(135deg, rgba(255, 87, 34, 0.08), rgba(255, 152, 0, 0.2))
      accent: var(--error-color)
```

`entity-color` uses a light's `rgb_color` or `color_temp_kelvin` when available. Other entities use Home Assistant's
state-color variables with `var(--primary-color)` as a fallback. An entity-color background defaults to opacity
`0.12`. Background opacity never makes card content transparent.

## Precedence and accessibility

Appearance precedence is:

1. Explicit `card_styles`
2. The highest-priority matching rule
3. Home Assistant theme defaults

The resolved accent is exposed as `--modern-room-card-accent`. Advanced styles may also override
`--modern-room-card-conditional-background`, `--modern-room-card-conditional-background-opacity`, and
`--modern-room-card-conditional-foreground`.

Foreground is never inferred automatically. Omit it to keep the theme's accessible text colors. State-colored icons
continue to use Home Assistant entity-state colors. The subtle transition lasts about 200 ms and is disabled when
the browser requests reduced motion.
