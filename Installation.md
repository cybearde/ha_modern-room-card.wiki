# Installation

## HACS

Until the repository is submitted to the HACS default catalog, install it as a custom repository:

1. Open HACS and select **Dashboard**.
2. Open the three-dot menu and select **Custom repositories**.
3. Enter `https://github.com/cybearde/ha_modern-room-card` and choose category **Dashboard**.
4. Install **Modern Room Card** and reload Home Assistant.

HACS installs `dist/modern-room-card.js`. If the resource is not created automatically, add this dashboard resource:

```text
/hacsfiles/ha_modern-room-card/modern-room-card.js
```

Select **JavaScript module** as its type.

## Manual installation

Build the bundle:

```bash
npm ci
npm run build
```

Copy `dist/modern-room-card.js` to Home Assistant's `config/www` directory and register this JavaScript module:

```text
/local/modern-room-card.js
```

Reload the browser after installing or updating. A hard refresh may be necessary if the previous JavaScript bundle
is still cached.

## Adding a card

Open a dashboard in edit mode, choose **Add card**, and select **Modern Room Card**. The card supports Home
Assistant's visual editor and the manual YAML editor.
