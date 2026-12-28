# Dustoff

Lock your Mac's keyboard and trackpad so you can wipe them down without shutting the laptop off. The screen stays usable for watching: Dustoff has no window, just a menu-bar icon and a small notice at the bottom of the screen.

**To exit, hold the trackpad down for 5 seconds.** A countdown appears while you hold; let go early and it cancels.

## What it does

- Swallows every input event at the HID level: keys, media keys, clicks, pointer movement, scrolling and gestures.
- Shows "Keyboard and trackpad locked" for 3 seconds once input is blocked, and a menu-bar icon for as long as it runs (dimmed while it waits for permission).
- Quitting by any route, including a crash, gives input straight back: the block lives only as long as the process.

The power button can't be blocked. Holding it is the last-resort way out.

## Install

Requires macOS 15 or newer on Apple silicon, the Xcode Command Line Tools (16.3 or newer) and [Blood](https://blood-lang.org). `package.blood` pins Blood 0.0.25; if you have another version, `blood` offers to download that one.

```sh
./bundle.sh
open ~/Applications/Dustoff.app
```

`bundle.sh` builds a release binary and installs `~/Applications/Dustoff.app`. On first launch macOS asks to allow Dustoff under **System Settings → Privacy & Security → Accessibility**; it starts blocking as soon as you do. Until then the menu-bar icon has a Quit item.

The first run of `bundle.sh` also creates a self-signed code-signing certificate, "Dustoff Local Signing", in your login keychain. Signing every build with it keeps the app's identity stable, so the Accessibility grant survives rebuilds. Delete it in Keychain Access to remove it.

`blood run` works too, but then macOS asks for Accessibility on behalf of your terminal app instead of Dustoff.

## How it works

- `src/main.blood` is the app: its state, the overlay and the main loop. The countdown and notice are drawn with [`ui`](https://github.com/anomalyco/blood/tree/dev/pkg/ui), Blood's native UI package.
- `src/mac.blood` is the macOS side: an active `CGEventTap` that drops all input, and the menu-bar item, a plain AppKit `NSStatusItem`. The tap's callback writes trackpad presses and releases to a pipe that the main loop watches, so everything runs on one thread.
- `assets/` holds the app icon. The menu-bar icon is an SVG in `src/mac.blood`, drawn as a template image.

## License

[MIT](LICENSE)
