# Changes in can4vscp-odessa

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Documentation: removed docs/start.md, an old start page with broken links that was not in the menu
- Documentation: replaced dead links

## v1.1.0 - 2026-12-09

- Build with XC8 v4.00 (was XC8 1.21). The peripheral library (plib) is not part of newer XC8 versions: the Timer0, data EEPROM and other functions the firmware used are now in xc8-compat.c. They do what the plib functions did, with the same constants
- The interrupt routine is now at the high priority vector (0x808 behind the bootloader). Interrupt priorities are not enabled, so all interrupts go there; before, the routine was at the low priority vector and was reached by running through empty flash
- On the PIC18F26K80 the ECAN receive flags are read from PIR5 (the PIC18F2580 has them in PIR3)
- vscp-firmware.c and its headers are taken from vscp-firmware/src (the common folder was renamed); the old vscp-firmware/pic/common folder is no longer on the include path, because its inttypes.h conflicts with the compiler's
- Fixed firmware bugs: decision matrix subzone flag compared with the zone, class mask bit 8, SET/CLR read the pin subzone before checking the pin, SETALL/CLRALL wrote all ports, page 1 register 64 accepted, zone checks on short events, restore defaults left the outputs on, register pages used reported as 1, CAN send timeout never expired (8-bit timer), decision-matrix CAN filter read from the wrong EEPROM and built wrongly.
- Corrected spelling in documentation, MDF and comments, the CAN4VSCP bus name and mailto links.
- Updated license to CERN (8cc1d2b)
- Cleaned up (01f1985)
- Formatting (02b2584)
- Formating (36e8b34)
- Added VSCP logo (5a83145)
- Added folder for register sets (6d63db3)
- test rendering (f7b3b88)
- Testing register rendering (d1f75f2)
- Added missing files (dbf041b)
- Renamed register description file (3cf0523)
- Added images from wiki (944246c)
- Added tema (152ea62)
- Start translation of manual (d8f3dd5)
- Changed license to MIT (6a0710a)
- Expansion updated (3ee0bc4)
- Added folder for design documents (e2c00a3)
- Files modified for now nameing convention (224d8aa)
- Converted schema to kicad (56b5719)
- Updated firmware (ffeee68)

## v1.0.3 - 2020-05-15

- init timer is noe 2500 ms (7be9c92)
- Added new link to bit timing (4f7d349)
- Brwn out now ar 3V (378265c)
