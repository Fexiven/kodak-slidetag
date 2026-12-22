# KODAK SlideTag Web

Send photos to the **KODAK SlideTag** (KODAK Memory Link) e-paper tag straight from your browser over Bluetooth. You don't need the app.

**Open it:** https://fexiven.github.io/kodak-slidetag/

## Features

- Show a photo now, or save it to the tag
- Album and slideshow (multiple slots, slideshow interval)
- Countdown and calendar modes, with a live preview of where the tag draws the number or date
- Delete one or all saved images, clear the screen to white
- Find the tag (beep), sync the clock, reboot it
- Six-colour E6 dithering (Floyd–Steinberg, Atkinson or none) with a preview
- Raw command console and protocol log for debugging

## Requirements

- **Chrome on Android or macOS**, or **Chrome or Edge on Windows**.
- **Linux** needs a small BlueZ patch, see [Linux](#linux) below. **ChromeOS** doesn't work.
- **iPhone and iPad:** Safari and Chrome have no Web Bluetooth. The Bluefy browser app adds it; the page has settings for it, but this hasn't been tested on a real device yet.
- Safari on Mac and Firefox have no Web Bluetooth.
- Served over HTTPS or localhost. GitHub Pages already uses HTTPS.

## Usage

1. Open the page and choose one or more photos.
2. Choose what the tag should do: show a photo, album, slideshow, countdown or calendar.
3. Press the button on the SlideTag to wake it, then click **Connect and send** and choose the tag (it advertises as `MS01…`).

Deleting photos, clearing the screen, troubleshooting options and the log are under **Tag settings and help**.

## Firmware update

**Tag settings and help → Firmware update** downloads the latest official firmware from the Memory Link server, checks it, and installs it over Bluetooth (Nordic Secure DFU).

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
