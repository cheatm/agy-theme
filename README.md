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

## Installation

Copy (or symlink) the theme plugin directories you want into `~/.gemini/config/plugins/`:

```bash
cp -R event-horizon-theme ~/.gemini/config/plugins/
cp -R arctic-aurora-theme ~/.gemini/config/plugins/
```

Or link them directly from this repository so future updates stay in sync:

```bash
ln -s "$(pwd)/event-horizon-theme" ~/.gemini/config/plugins/event-horizon-theme
ln -s "$(pwd)/arctic-aurora-theme" ~/.gemini/config/plugins/arctic-aurora-theme
```

Then open **Settings > Appearance > Preset** (or the plugin's page under **Customizations**) and click **Apply** on **Event Horizon** or **Arctic Aurora**.
