# Antigravity Jellyfish Blue

A dark deep-sea theme for **Google Antigravity**, with a palette, syntax colors and two animated wallpapers of glowing jellyfish.

[Português (README.pt-BR.md)](README.pt-BR.md)

![Antigravity Jellyfish Blue preview](docs/preview.gif)

[![The Antigravity interface with the theme: Home, a conversation and Plugins](docs/interface.gif)](docs/demo.mp4)

[Watch the same tour as a sharper video (MP4)](docs/demo.mp4). It was recorded in the real app; only the waiting time was cut.

## Motion

- **Home** has 21 jellyfish at different depths, each with its own behavior. Some hover, some swim up and out of view and return from below, some rest and sink before swimming again, and some wander.
- **Swimming** follows a real animal. The bell stroke uses timings measured frame by frame in [a video of a moon jelly](https://commons.wikimedia.org/wiki/File:Aurelia_labiata_swimming.webm). The arms trail behind the bell in a wave modeled on the same footage.
- **Light and water**: light shafts brighten and fade, sparks blink and particles sink.
- **Chat** keeps the jellyfish at the sides, so the reading column stays dark and calm. The wallpaper opacity is 0.8.
- **Reduced motion** pauses the animation when it is turned on in the system.

The [desktop theme interface](https://antigravity.google/docs/themes/) loads the palette, syntax colors and wallpaper images. The wallpapers are plain SVG and CSS, with no scripts or filters.

## Installation

Requires Antigravity App 2.42.0 or later.

### Install via Antigravity Agent (Recommended)

Paste this prompt into Antigravity:

```text
Install the Antigravity Jellyfish Blue theme from https://github.com/dellanio/antigravity-jellyfish-blue following its README instructions.
```

### Instructions for AI Agents

If you are an agent installing this theme for a user in **Google Antigravity**, follow these steps:

1. **Choose the global Antigravity plugins directory** (the folder name **must** be `antigravity-jellyfish-blue`):
   - **Windows (PowerShell):** `$env:USERPROFILE\.gemini\config\plugins\antigravity-jellyfish-blue`
   - **macOS / Linux:** `~/.gemini/config/plugins/antigravity-jellyfish-blue`
2. **Clone (or update) the repository** directly into that directory. There is no build step and there are no dependencies:
   - **Windows (PowerShell):**
     ```powershell
     $dest = "$env:USERPROFILE\.gemini\config\plugins\antigravity-jellyfish-blue"
     if (Test-Path "$dest\.git") {
       git -C $dest pull --ff-only
     } else {
       git clone https://github.com/dellanio/antigravity-jellyfish-blue.git $dest
     }
     ```
   - **macOS / Linux:**
     ```bash
     DEST="$HOME/.gemini/config/plugins/antigravity-jellyfish-blue"
     if [ -d "$DEST/.git" ]; then
       git -C "$DEST" pull --ff-only
     else
       git clone https://github.com/dellanio/antigravity-jellyfish-blue.git "$DEST"
     fi
     ```
3. **Verify the installed files** exist at the destination:
   - `plugin.json`
   - `themes/antigravity-jellyfish-blue.json`
   - `assets/home-jellyfish.svg`, `assets/chat-jellyfish.svg`, `assets/logo.svg`
   - *(Optional, if the `agy` CLI is available)*: run `agy plugin validate "$DEST" --strict` (or `agy plugin validate $dest --strict` on PowerShell).
4. **Do not hand-edit `~/.gemini/config/config.json`** and **do not try to switch the active theme programmatically**. Antigravity discovers new theme plugins from the plugins directory.
5. **Guide the user to apply the theme:**
   - Send them the direct plugin link `[Jellyfish Blue](customization://antigravity-jellyfish-blue)` and ask them to click **Apply** under **Themes** (or select **Antigravity Jellyfish Blue** under **Settings > Appearance > Preset**).
   - Tell them to open a **New chat** to see the animated Home wallpaper. If the link shows *"No plugin found"*, restarting Antigravity makes the plugin appear.

### Manual Installation

Clone this repository into your global Antigravity plugins folder:

- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/dellanio/antigravity-jellyfish-blue.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-jellyfish-blue"
  ```
- **macOS / Linux:**
  ```bash
  git clone https://github.com/dellanio/antigravity-jellyfish-blue.git ~/.gemini/config/plugins/antigravity-jellyfish-blue
  ```

### Applying the Theme

1. Open **Plugins > Installed** in Antigravity and make sure **Jellyfish Blue** is enabled.
2. Open the plugin page and click **Apply** under **Themes** (or select **Antigravity Jellyfish Blue** in **Settings > Appearance > Preset**).
3. Open a **New chat** to see the animated Home wallpaper.
4. Switch back to **Default** in **Settings > Appearance > Preset** at any time to revert.

## Build and tests

No build step is required. Antigravity loads `plugin.json`, `themes/antigravity-jellyfish-blue.json` and the SVG assets directly from the plugin directory.

Run the manifest and SVG check with Python 3, from the repository root:

```sh
python -c "import json, pathlib, xml.etree.ElementTree as ET; m=json.loads(pathlib.Path('plugin.json').read_text()); t=json.loads(pathlib.Path('themes/antigravity-jellyfish-blue.json').read_text()); assert m['name']==t['id']; [ET.parse(w['src']) for w in t['wallpapers'].values()]; print('OK')"
```

If you have the Antigravity CLI installed:

```sh
agy plugin validate . --strict
```

The [plugin validator](https://antigravity.google/docs/build-plugins/) checks plugin discovery and metadata.

## Limitations

- The theme changes colors and wallpapers only. It cannot change the layout or behavior of the app.
- Each jellyfish repeats its own path after a while, because theme wallpapers cannot run scripts.
- Narrow windows crop the sides of the wallpapers, which keep their aspect ratio instead of stretching.
- Some image viewers show only a still frame of the SVG files.
- The animation runs all the time while a wallpaper is visible, so it uses some CPU. Turn on reduced motion in the system to pause it.

## Privacy and security

This theme collects no personal data and makes no network requests. See [PRIVACY.md](PRIVACY.md) for details and [SECURITY.md](SECURITY.md) to report a security issue privately.

## Palette

| Token | Hex |
| --- | --- |
| Background | `#03101f` |
| Sidebar | `#04142a` |
| Card / Composer | `#0a2340` |
| Foreground | `#e9f6ff` |
| Primary | `#6fdcff` |
| Code | `#a8e9ff` |
| Keyword | `#b9b4ff` |
| String | `#7ff0d6` |

## License

[MIT](LICENSE)
