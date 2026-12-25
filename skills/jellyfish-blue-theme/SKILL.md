---
name: jellyfish-blue-theme
description: Helps install, apply, check and remove the Antigravity Jellyfish Blue theme, and find out why it does not show up or does not animate in Google Antigravity.
---

# Antigravity Jellyfish Blue

Use this skill when the user asks for help with the Jellyfish Blue theme:
installing it, applying it, switching back or troubleshooting it.

## What the theme is

A dark, animated deep-sea theme for Google Antigravity, with a palette,
syntax colors and two wallpapers (Home and Chat). It is made only of JSON
and SVG with CSS. It has no scripts, collects no data and makes no network
requests.

## Quick checks

- The plugin folder is named exactly `antigravity-jellyfish-blue` and is in the
  global plugins folder: `%USERPROFILE%\.gemini\config\plugins\` on Windows,
  `~/.gemini/config/plugins/` on macOS and Linux.
- It contains `plugin.json`, `themes/antigravity-jellyfish-blue.json` and, in
  `assets/`, `home-jellyfish.svg`, `chat-jellyfish.svg` and `logo.svg`.
- The plugin is enabled in **Plugins > Installed**.
- The theme is selected in **Settings > Appearance > Preset**. Open a new
  conversation to see the Home wallpaper.
- If the theme is not listed after installing, restart Antigravity.
- If nothing moves, check the reduced motion setting of the system. The
  animation pauses on purpose when it is on.
- To go back, choose **Settings > Appearance > Preset > Default**.

## Limits

- The theme changes colors and wallpapers only, not the layout or behavior
  of the app.
- Each jellyfish repeats its own path after a while, because theme
  wallpapers cannot run scripts.
