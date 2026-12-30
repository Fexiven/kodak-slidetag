# KODAK SlideTag Web

Send photos to the **KODAK SlideTag** (KODAK Memory Link) e-paper tag straight from your browser over Bluetooth. You don't need the app.

**Open it:** https://fexiven.github.io/kodak-slidetag/

## Features

- Show a photo now, or save it to the tag
- Drag, pinch or use the slider to place and zoom the photo (up to 4×), rotate it, fill the screen or show the whole photo
- Fill the empty space around a photo with a blurred copy or one of the tag's colours
- Album and slideshow with up to 12 photos
- To-do list with up to 5 tasks, QR code for a link, and name badge
- Date stamp on photos
- Calendar and countdown with a choice of looks, on a plain card or your own photo, with a live preview
- Delete one or all saved images, clear the screen to white
- Find the tag (beep), sync the clock, reboot it
- Cool tone and warm tone with the palettes of the Memory Link app, plus high contrast and flat, with a preview in the tag's six colours. The app's own dithering may differ a little.
- Raw command console and protocol log for debugging

## Requirements

- **Chrome on Android or macOS**, or **Chrome or Edge on Windows**.
- **Linux** needs a small BlueZ patch, see [Linux](#linux) below. **ChromeOS** doesn't work.
- **iPhone and iPad:** Safari and Chrome have no Web Bluetooth. The Bluefy browser app adds it; the page has settings for it, but this hasn't been tested on a real device yet.
- Safari on Mac and Firefox have no Web Bluetooth.
- Served over HTTPS or localhost. GitHub Pages already uses HTTPS.

## Usage

1. Open the page and choose what the tag should show: photo, album, slideshow, calendar, countdown, to-do list, QR code or name badge.
2. Select your photos and place them, or fill in the card. The cards need no photo.
3. Press the button on the SlideTag to wake it, then click **Connect and send** and choose the tag (it advertises as `MS01…`).

Deleting photos and clearing the screen are under **Tag settings**. Connection options and the log are under **Troubleshooting**.

## Firmware update

**Tag settings → Firmware update** downloads the latest official firmware from the Memory Link server, checks it, and installs it over Bluetooth (Nordic Secure DFU).

- The tag only tells its version in its Bluetooth adverts, which many browsers keep from the page. The page then asks which version you have; the Memory Link app shows it.
- Up to 1.0.28, you switch the tag off with 5 presses of its button and on again with one. From 1.0.29 on, it restarts in update mode by itself.
- **At your own risk.** An interrupted or failed update could leave the tag unusable. Keep the tag close and the page open.
- Unlink the tag from Apple Find My or Google Find Hub first, and make sure its battery is above 20%.
- The page may offer a version that Kodak has switched off in its own app. It says so when that's the case.
- Tested on one real tag, from 1.0.27 to 1.0.30, with the page's Bluetooth calls passed through BlueZ rather than Chrome's own Bluetooth. The automatic restart used from 1.0.29 on has only been simulated.

## Linux

The SlideTag firmware answers both of BlueZ's service-discovery requests (primary and secondary) with the same service. BlueZ stores the second answer and marks the service as *secondary*. Chrome hides secondary services from web pages, so the page connects but then says the service isn't found. Android, Windows and macOS don't have this problem.

[`linux/bluez-keep-primary.patch`](linux/bluez-keep-primary.patch) fixes it: BlueZ ignores a secondary answer that repeats a service it already knows as primary. The patch is made against BlueZ 5.87. BlueZ's unit tests still pass with it, and it has been tested with a real SlideTag in Chrome on Linux.

**NixOS:**

```nix
hardware.bluetooth.package = pkgs.bluez.overrideAttrs (old: {
  patches = (old.patches or [ ]) ++ [ ./bluez-keep-primary.patch ];
});
```

**Other distributions:** rebuild your distribution's BlueZ package with the patch added.

After installing it, restart Bluetooth (`sudo systemctl restart bluetooth`) so the tag's services are discovered again.

## Local use

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Notes

This is an unofficial tool. It isn't affiliated with or endorsed by Kodak or the makers of the Memory Link app. The BLE protocol was worked out through interoperability research. Apple Find My and Google Find My Device keep working, and this tool doesn't touch them.
