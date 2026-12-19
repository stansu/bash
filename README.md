# bash

> 🌐 English | [繁體中文](README.zh-TW.md)

Small shell utilities from 2017. The main file, `tablet.sh`, configures Wacom Intuos tablet express buttons (button 1 / 3 / 8 / 9) on X11 with `xsetwacom`, mapping them to zoom shortcuts and Ctrl/Shift.

## Usage

```bash
bash tablet.sh
```

The device names in the script are hard-coded for two variants of "Wacom Intuos PT S 2". List your own devices first:

```bash
xsetwacom list devices
```

Then adjust the device names or remove the entries for hardware you do not have. `xsetwacom` only works on X11 (not Wayland); your user must have permission to access the input devices (usually membership in the `input` group).

## Tests / verification

No automated tests. Verify manually on an X11 desktop:

1. Run `xsetwacom list devices` and confirm the names match.
2. Run `bash tablet.sh` and press each configured tablet button in an application (e.g. a browser) to confirm the shortcut.
3. Reboot or replug the tablet if it is not detected; consider adding the script to your session startup.
4. Undo by remapping the buttons with `xsetwacom set ... Button <n> "button <n>"`.

## License

GPL-3.0 — see `LICENSE`.
