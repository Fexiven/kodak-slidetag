# KODAK SlideTag Web

Send photos to the **KODAK SlideTag** (KODAK Memory Link) e-paper tag straight from your browser over Bluetooth. You don't need the app.

**Open it:** https://fexiven.github.io/kodak-slidetag/

## Features

- Show a photo now, or save it to the tag
- Album and slideshow (multiple slots, slideshow interval)
- Countdown and calendar modes
- Delete one or all saved images, clear the screen to white
- Find the tag (beep), sync the clock, reboot it
- Six-colour E6 dithering (Floyd–Steinberg, Atkinson or none) with a preview
- Raw command console and protocol log for debugging

## Requirements

- A browser with **Web Bluetooth**: Chrome or Edge on Android, Windows, macOS, Linux or ChromeOS. Safari and iOS browsers don't support it, and Firefox doesn't either.
- Served over HTTPS or localhost. GitHub Pages already uses HTTPS.

## Usage

1. Open the page and press the button on the SlideTag to wake it.
2. Click **Connect** and choose the tag (it advertises as `MS01…`).
3. Pick a photo, choose fit or fill and a dither, then send it.

## Local use

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Notes

This is an unofficial tool. It isn't affiliated with or endorsed by Kodak or the makers of the Memory Link app. The BLE protocol was worked out through interoperability research. Apple Find My and Google Find My Device keep working, and this tool doesn't touch them.
