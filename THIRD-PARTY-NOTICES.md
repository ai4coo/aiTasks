# Third-party notices

aiTasks is licensed under GPL-3.0-or-later (see `LICENSE`). These parts come from other projects:

## Rust crates and fonts

aiTasks is compiled with open-source Rust crates (MIT, Apache 2.0, BSD, ISC, Zlib, Boost and Unicode licenses)
and the four fonts its interface embeds (Ubuntu Light, Hack, Noto Emoji and an emoji icon font; Ubuntu Font
Licence, MIT with the Bitstream Vera license, SIL Open Font License 1.1, MIT). Their copyright notices and
license texts are in `THIRD-PARTY-LICENSES.txt`, next to this file.

## PawnIO.Modules (Windows)

`aitasks-helper.exe` contains two unmodified, signed modules from PawnIO.Modules 0.1.6 by namazso,
`AMDFamily17.bin` and `IntelMSR.bin`, licensed under the GNU Lesser General Public License 2.1. The license
text is in `LICENSE-PawnIO.Modules.txt`. Their source code is at
https://github.com/namazso/PawnIO.Modules/releases/tag/0.1.6 and is also attached to each aiTasks release as
`PawnIO.Modules-0.1.6-source.zip`.

## PawnIO driver (Windows setup.exe only)

`aiTasks-Setup-<version>-win-x64.exe` contains the official installer of the PawnIO driver, PawnIO_setup.exe
2.2.0 by namazso (https://pawnio.eu), unmodified and signed by its author. It runs that installer when PawnIO
is not installed yet. PawnIO is licensed under the GNU General Public License, version 2 or (at your option)
any later version; the license text is in `LICENSE-PawnIO.txt`. Its source code is at
https://github.com/namazso/PawnIO and https://github.com/namazso/PawnIO.Setup/releases/tag/2.2.0, and is also
attached to each aiTasks release as `PawnIO-2.2.0-source.zip`. The plain MSI and the portable zip do not
contain PawnIO. aiTasks only talks to the driver through its device interface; uninstalling aiTasks leaves
PawnIO installed, and it can be removed on its own in Apps > Installed apps.

## LibreHardwareMonitor

LibreHardwareMonitor (https://github.com/LibreHardwareMonitor/LibreHardwareMonitor), Mozilla Public License
2.0. Some of the Windows sensor reading methods in `aitasks.exe` and `aitasks-helper.exe` (CPU and GPU
temperature and power) are ported from or derived from LibreHardwareMonitor 0.9.6. Those files remain under
the MPL 2.0; the rest of aiTasks is GPL-3.0-or-later. These are the files:

- `crates/aitasks-core/src/a_cpu_temperature.rs`
- `crates/aitasks-core/src/a_gpu_temperature.rs`
- `crates/aitasks-core/src/a_intel_cpu.rs`
- `crates/aitasks-core/src/a_watts.rs`
- `crates/aitasks-helper/src/a_intel.rs`
- `crates/aitasks-helper/src/a_pawnio.rs`
- `crates/aitasks-helper/src/a_zen.rs`
- `crates/aitasks-sys/src/a_windows/a_adl.rs`
- `crates/aitasks-sys/src/a_windows/a_nvidia.rs`

Their source, as it is at each release tag, with the MPL notice at the top of each file and the MPL 2.0 text,
is attached to each aiTasks release (from 0.4.3 on) as `aiTasks-<version>-MPL-source.zip`.
