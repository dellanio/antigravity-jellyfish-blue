# Antigravity Jellyfish Blue

A dark deep-sea theme for **Google Antigravity**, with a palette, syntax colors and two animated wallpapers.

![Antigravity Jellyfish Blue preview](docs/preview.gif)

- **Home**: 21 jellyfish at different depths, each with its own behavior: some hover, some swim up and out of view and return from below, some rest and sink before swimming again, and some wander. The bell stroke follows timings measured frame by frame in [a video of a real moon jelly](https://commons.wikimedia.org/wiki/File:Aurelia_labiata_swimming.webm), and the arms trail behind it in a wave modeled on the same footage. Light shafts brighten and fade, sparks blink and particles sink.
- **Chat**: the jellyfish stay at the sides and the reading column stays dark and calm.
- Both are plain SVG and CSS: no scripts, filters, network requests or build step.
- With reduced motion turned on in the system, the animation pauses.

## Install

Requires Antigravity App 2.42.0 or later. Copy this folder to the global plugins folder, keeping the name `antigravity-jellyfish-blue`:

- **Windows:** `%USERPROFILE%\.gemini\config\plugins\antigravity-jellyfish-blue`
- **macOS / Linux:** `~/.gemini/config/plugins/antigravity-jellyfish-blue`

Only `plugin.json`, `themes/` and `assets/` are needed.

Then open **Settings > Appearance > Preset**, choose **Antigravity Jellyfish Blue** and open a new conversation. Choose **Default** there to go back.

## Check

```sh
agy plugin validate . --strict
```

## License

[MIT](LICENSE)
