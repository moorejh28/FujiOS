# FujiOS v1.0

**A unified way to launch Atari 8-bit software.**

FujiOS is a patch for the Atari XL/XE Revision 2 operating system that gives you an easy way to return to software selection menus and switch between cartridge and floppy disk software without power cycling the Atari.

FujiOS preserves the original operating system's normal RESET behavior and adds two console-key shortcuts.

## Three projects working together

| Project | What it does |
| --- | --- |
| FujiCart v1.0 | (https://github.com/moorejh28/FujiCart) Modified [A8PicoCart](https://github.com/robinhedwards/A8PicoCart) firmware with a simple menu to launch supported CAR, ROM and XEX files from cartridge flash storage. |
| FujiFloppy v1.1 | (https://github.com/moorejh28/FujiFloppy) Modified [FujiNet](https://fujinet.online) firmware that boots ATR disk images directly from an SD card using a simple selection menu. |
| FujiOS v1.0 | Atari OS ROM patch that coordinates reset-to-menu and switching between the two devices. |

## Console-key controls

| Keys | Action |
| --- | --- |
| RESET | Normal Atari reset |
| SELECT + RESET | Return to the active software selection menu |
| OPTION + RESET | Switch between FujiCart and FujiFloppy |

Hold SELECT or OPTION while pressing RESET. With both devices installed, FujiCart is the default at power-on. Switching starts the other launcher; it does not preserve a running program or unsaved progress.

With FujiFloppy alone, SELECT + RESET returns to its menu. FujiCart and FujiFloppy can also be used independently with the standard Atari OS, but the special reset shortcuts require FujiOS.

## Requirements

- Atari XL/XE with the exact 16 KB Revision 2 OS ROM.
- A compatible programmable OS ROM replacement, such as [One ROM](https://onerom.org/).
- FujiCart v1.0 and/or FujiFloppy v1.1 for their respective menu features; both are needed for switching.
- Python 3.8 or later and your own authorized copy of the original OS ROM.

The integrated configuration has been successfully tested on a real Atari 800XL using One ROM. Other OS revisions are not supported by this release.

## Build and install

1. Download or clone the FujiOS source and extract it if necessary.
2. Obtain your own authorized, unmodified Atari XL/XE Revision 2 ROM image.
3. Open Terminal in the extracted source directory and run:

   ```bash
   python3 patch_fujios.py /path/to/stock-rev2.rom FujiOS-v1.0.rom
   python3 test_reset_hook.py /path/to/stock-rev2.rom FujiOS-v1.0.rom
   ```

   Replace the example ROM path with your actual file path. No external assembler or Python packages are required. The builder checks the original ROM hash to prevent patching an incompatible revision.

4. Verify the generated 16 KB ROM:

   - Stock Rev. 2 CRC32: `1F9CD270`
   - FujiOS v1.0 CRC32: `E202D747`
   - FujiOS v1.0 SHA-256: `9653c1daf58b81a36c14b2001ae92ee5858e9a9ce82c4f663590b4603699daa7`

5. Program your compatible ROM replacement following its manufacturer's instructions and install or select the FujiOS image with the Atari powered off. Keep the original OS available for recovery.
6. Install the compatible FujiCart and FujiFloppy firmware, if not already installed, and test the reset shortcuts.

Do not use the custom reset shortcuts with unrelated cartridges whose control registers may respond to FujiCart commands.

## License and credits

FujiOS was developed by Jason H. Moore. Thanks to Robin Edwards, the FujiNet Team and the Atari community.

The original FujiOS patch and development tools are licensed under GNU GPLv3. The Atari OS ROM is not included or covered by this license. Users must supply an authorized copy of the original ROM to build FujiOS.

See `LICENSE` and `NOTICE.md` in the source package.
