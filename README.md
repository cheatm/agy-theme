# agy-theme

Custom dark UI theme plugins for Antigravity.

## Included Themes

### 1. Event Horizon (`event-horizon-theme`)
A calm, eye-friendly dark cosmic theme featuring a photorealistic black hole Home wallpaper, clean solid deep-space Chat view, and a harmonious low-saturation starry-sky syntax palette.

- **Mode:** Dark
- **Background / Sidebar / Card:** `#0f1218` / `#0c0f14` / `#171b24`
- **Foreground / Primary / Code:** `#c8d1e0` / `#d8a472` / `#a6c8e8`
- **Wallpapers:** Home (`assets/home-black-hole.jpg`)

### 2. Arctic Aurora (`arctic-aurora-theme`)
A deep arctic-night dark theme featuring an animated photorealistic aurora borealis Home curtain and a full-width, top-to-bottom fading Chat aurora canopy (with `prefers-reduced-motion` support).

- **Mode:** Dark
- **Background / Sidebar / Card:** `#080c13` / `#06090f` / `#101621`
- **Foreground / Primary / Code:** `#cad4e0` / `#63c9b9` / `#99d5e6`
- **Wallpapers:** Home (`assets/home-aurora-curtain.svg`), Chat (`assets/chat-top-bottom-frost.svg`)

### 3. Matrix Rain (`matrix-rain-theme`)
An eye-friendly cool jade-emerald dark theme featuring multi-layer animated SVG digital rain on Home and a subtle, slow top-fading rain canopy on Chat (with `prefers-reduced-motion` support).

- **Mode:** Dark
- **Background / Sidebar / Card:** `#0a0b0d` / `#07080a` / `#131519`
- **Foreground / Primary / Code:** `#cfd5dc` / `#52c48c` / `#8ee3b8`
- **Wallpapers:** Home (`assets/home-matrix-rain.svg`), Chat (`assets/chat-matrix-canopy.svg`)

## Installation

Copy the theme plugin directories you want into `~/.gemini/config/plugins/`:

```bash
cp -R event-horizon-theme ~/.gemini/config/plugins/
cp -R arctic-aurora-theme ~/.gemini/config/plugins/
cp -R matrix-rain-theme ~/.gemini/config/plugins/
```

Then open **Settings > Appearance > Preset** (or the plugin's page under **Customizations**) and click **Apply** on **Event Horizon**, **Arctic Aurora**, or **Matrix Rain**.
