# agy-theme

Custom dark UI theme plugins for Antigravity.

## Included Themes

### 1. Event Horizon (`event-horizon-theme`)
A Vesper-inspired dark cosmic theme featuring a photorealistic black hole Home wallpaper, clean solid carbon-charcoal Chat view, and pale champagne-gold highlights paired with moonlit slate-blue accents.

- **Mode:** Dark
- **Background / Sidebar / Card:** `#101012` / `#0c0c0e` / `#17171a`
- **Foreground / Primary / Secondary / Code:** `#d4d4d8` / `#e5cfa5` / `#8fb3d4` / `#e5cfa5`
- **Wallpapers:** Home (`assets/home-black-hole.jpg`)

### 2. Arctic Aurora (`arctic-aurora-theme`)
A deep arctic-night dark theme featuring an animated photorealistic aurora borealis Home curtain and a full-width, top-to-bottom fading Chat aurora canopy (with `prefers-reduced-motion` support).

- **Mode:** Dark
- **Background / Sidebar / Card:** `#080c13` / `#06090f` / `#101621`
- **Foreground / Primary / Code:** `#c6cfd4` / `#63c9b9` / `#7c95d6`
- **Wallpapers:** Home (`assets/home-aurora-curtain.svg`), Chat (`assets/chat-top-bottom-frost.svg`)

### 3. Matrix Rain (`matrix-rain-theme`)
An eye-friendly cool jade-emerald dark theme featuring multi-layer animated SVG digital rain on Home and a subtle, slow top-fading rain canopy on Chat (with `prefers-reduced-motion` support).

- **Mode:** Dark
- **Background / Sidebar / Card:** `#0a0b0d` / `#07080a` / `#131519`
- **Foreground / Primary / Code:** `#cfd5dc` / `#52c48c` / `#5c9c7d`
- **Wallpapers:** Home (`assets/home-matrix-rain.svg`), Chat (`assets/chat-matrix-canopy.svg`)

## Installation

Copy the theme plugin directories you want into `~/.gemini/config/plugins/`:

```bash
cp -R event-horizon-theme ~/.gemini/config/plugins/
cp -R arctic-aurora-theme ~/.gemini/config/plugins/
cp -R matrix-rain-theme ~/.gemini/config/plugins/
```

Then open **Settings > Appearance > Preset** (or the plugin's page under **Customizations**) and click **Apply** on **Event Horizon**, **Arctic Aurora**, or **Matrix Rain**.
