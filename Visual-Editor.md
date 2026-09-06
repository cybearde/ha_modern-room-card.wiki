# Visual editor

Modern Room Card registers a native Home Assistant visual editor. Add the card from the card picker or open an
existing card and choose **Edit**.

## Sections

- **Main entity**: entity, icon, title, visibility, and state-aware icon color
- **Info entities**: compact header entities, including the option to show an icon instead of the value
- **Rows**: aligned content rows, entities, custom names, empty slots, and nested cards
- **Appearance**: transition mode and conditional rules
- **Layout and sizing**: default/compact layout, title size, wrapping, and content scale
- **Actions**: tap, hold, and double-tap behavior

The editor updates Home Assistant's preview immediately and preserves explicit existing values. Opening and saving a
card without edits does not replace configured values with displayed defaults. Cancel leaves the persisted card
unchanged.

The editor adapts from multi-column desktop groups to one- or two-column mobile groups. Controls remain inside the
dialog at narrow widths, including expanded info entities, rows, appearance rules, and advanced YAML.

## Visual editor and YAML

Everyday options are available visually. Use **Show code editor** for advanced nested-card configurations, complex
actions, templates, conditional icons, per-entity styles, and arbitrary `card_styles` values. Switching to YAML does
not change the card schema.

An empty row entry can be added as an alignment slot. It serializes as an empty object or an object containing only a
custom `width`.

Action **Default** means no explicit override and normally opens more-info. Action **None** writes an explicit
disabled action.
