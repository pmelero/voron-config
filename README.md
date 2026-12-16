# voron-config

Configuration backup for a Voron 2.4 300 with a 4-gate MMU (QuattroBox v2 +
Happy Hare + Blobifier), pushed from the printer by
[klipper-backup](https://github.com/Staubgeborener/klipper-backup).

**Config only** — no Klipper, no Moonraker, no plugins. Install those first
([Install order](#install-order)) or Klipper will not start.

**Content flows one way**: printer → GitHub. Editing this repo changes nothing on
the machine.

Anything a config file already explains in its own comments is not repeated here.

## Layout

Everything mirrors `printer_data/config/`. The split is by question answered:
`hardware/` says what the machine is, `macros/` what it does, `leds/` owns one
subsystem end to end, `mmu/` is Happy Hare's.

```
printer.cfg              includes, MCUs, kinematics, idle timeout, SAVE_CONFIG
├── hardware/
│   ├── steppers.cfg     XY + four Z motors and their TMC2209 drivers
│   ├── extruder.cfg     extruder motor, PT1000 via MAX31865, pressure advance
│   ├── bed.cfg          heater_bed (SSR, max_power 0.8) and its thermistor
│   ├── probe.cfg        Cartographer MCU, the probe, and [bed_mesh]
│   ├── homing.cfg       safe_z_home and quad_gantry_level
│   ├── fans.cfg         hotend, part cooling, driver, Pi bay and bed fans
│   ├── temperature.cfg  chamber and MCU thermistors
│   ├── filament_sensors.cfg  empty on purpose: Happy Hare owns both toolhead sensors
│   ├── display.cfg      [display_status] only — the screen is not Klipper's
│   ├── input_shaper.cfg accelerometer, resonance tester, shaper, Shake&Tune
│   └── blobifier.cfg    Blobifier servo, bucket switch and _BLOBIFIER_VARS
├── leds/
│   ├── hardware.cfg     the two neopixel chains
│   ├── effects.cfg      the [led_effect] definitions
│   └── macros.cfg       LED_OFF, STATUS_* print states
├── macros/
│   ├── machine_positions.cfg  _MACHINE_POS — every fixed XY point the macros use
│   ├── print_start_end.cfg    PRINT_START, PRINT_START_PURGE, PRINT_END, nozzle profiles
│   ├── print_control.cfg      PAUSE / RESUME / CANCEL_PRINT (no-MMU versions), MR_NOTIFY
│   ├── clean_nozzle.cfg       CLEAN_NOZZLE, PARK, UNPARK
│   ├── filament.cfg           LOAD/UNLOAD/PURGE_FILAMENT, M600, bucket, EndlessSpool groups
│   ├── mmu_toolchange.cfg     toolchange sequence: cut, Blobifier hooks, minimum purge
│   ├── bedfans.cfg            bed fan logic and the M190/M140 overrides
│   ├── test_speed.cfg         TEST_SPEED
│   └── update_git.cfg         UPDATE_GIT, the manual backup trigger
├── mmu/
│   ├── base/            Happy Hare config (mmu.cfg, hardware, parameters, macro vars)
│   └── .mmu_config      the installer's menuconfig answers
├── KAMP_Settings.cfg    third-party, stays at the root
└── *.conf               Moonraker, crowsnest, mobileraker
```

## Conventions

- Klipper object names are `lowercase_with_underscores`, macros are
  `UPPER_WITH_UNDERSCORES`, and a leading underscore means internal — Mainsail
  hides those. Macros carry a `description:`; it is what Mainsail shows on the
  button. Indentation is four spaces per level, no tabs.
- **Never write `#` on a macro code line.** Klipper cuts every config line at the
  first `#`, even inside a Jinja string. Only comment lines may carry one.
- **Every fixed XY point lives in `_MACHINE_POS`**
  ([macros/machine_positions.cfg](printer_data/config/macros/machine_positions.cfg)):
  park stop, bucket, brush, Crossbow pin, `PRINT_END` position. Its header lists
  the values outside the macros (steppers, Blobifier, Happy Hare `park_*` and
  `pin_loc*`, saved mesh, Orca) that must change with it.
- **Y is referenced to the PEI sheet since 2026-12-15**: Y0 is the sheet's front
  edge, `stepper_y` runs from 10 to 316. Any Y older than that is +11 in today's
  coordinates. X was already right.
- **The MMU is optional.** Commenting out the `mmu/` includes and
  `hardware/blobifier.cfg` in `printer.cfg` gives back a single-filament printer:
  `PAUSE`, `RESUME` and `CANCEL_PRINT` fall back to `macros/print_control.cfg`
  (with the MMU, Happy Hare's `client_macros.cfg` is included later and wins), and
  `LOAD_FILAMENT`, `UNLOAD_FILAMENT` and `PURGE_FILAMENT` check
  `printer.mmu.enabled` to pick the right path.
- **Bed heating is overridden.** [macros/bedfans.cfg](printer_data/config/macros/bedfans.cfg)
  renames `M190`, `M140`, `SET_HEATER_TEMPERATURE` and `TURN_OFF_HEATERS` so the
  bed fans follow the bed. Any other heater (the MMU dryer) is passed through. If
  bed temperature commands behave oddly, that is why.
- **The fans outlive the print.** Those same fans are THE FILTER's, so a print
  that ran above the bed fan threshold (90 °C) leaves them running for
  `filter_minutes` afterwards — 20 min today — to scrub the chamber before it is
  opened. `PRINT_END` and `CANCEL_PRINT` start it; any later bed fan command
  cancels it, as does the 60-minute `[idle_timeout]`, which is why
  `filter_minutes` has to stay below it. Run it by hand with
  `BED_FANS_FILTER_RUN MINUTES=<n> SPEED=<0-1>`.
- **Nothing carries between prints.** `_RESET_PRINTER_TO_KLIPPER_CONFIG` puts
  speed factor, flow, velocity limits, pressure advance, Z offset and mesh back
  to what `printer.cfg` declares. `PRINT_START`, `PRINT_END` and `CANCEL_PRINT`
  all call it.
- **Heatsoak by time, not temperature.** The chamber is passive and
  `TEMPERATURE_WAIT` cannot be interrupted, so `CHAMBER=<degrees>` can block a
  print forever. Use `SOAK=<minutes>` unless the target is one you have measured.

## Printing

The slicer's start G-code calls, in this order:

```gcode
PRINT_START BED=105 EXTRUDER=255 SOAK=15 NOZZLE=[nozzle_diameter]
MMU_START_LOAD_INITIAL_TOOL
PRINT_START_PURGE
```

- `PRINT_START` takes `BED`, `EXTRUDER`, `EXTRUDER_STBY`, `CHAMBER`, `SOAK` and
  `NOZZLE`. It homes, levels the gantry in two passes (one fast pass from Z10, then
  a fine one at Z3), wipes, touches the bed with the Cartographer at 145 °C,
  builds an adaptive mesh with KAMP, and aborts if any object falls in the
  Crossbow lever zone (X0–10, Y196–220).
- `NOZZLE=` stores the nozzle diameter (`SET_NOZZLE`, kept across restarts) and
  applies its profile from `_NOZZLE_PROFILES`: Blobifier purge speed, KAMP flow
  and purge line height. 0.25 mm and 0.4 mm are defined.
- `PRINT_START_PURGE` draws the purge line (`_LINE_PURGE_SAFE`: KAMP's
  `LINE_PURGE`, kept out of the back-left corner). Without it there is no line.
- `PRINT_END` retracts, parks at X150 Y311 and cools down.

### Toolchange

Happy Hare drives the MMU; `macros/mmu_toolchange.cfg` replaces two of its cut
macros and fills the Blobifier hooks. One change, in order:

1. lift 1 mm in place (`park_toolchange: -999, -999, 1, 5, 2`);
2. cut at the Crossbow pin (X0, Y196 → Y215) and go back to the park stop;
3. unload, load the new gate, purge into the Blobifier tray (minimum 80 mm per
   change, `_MMU_PURGE_MIN`; the rest comes from Orca's flush matrix);
4. short brush (`CLEAN_NOZZLE PASSES=6`) and return to the print.

Orca prints a minimal wipe tower (20 mm, prime only, no purge in the tower, no
ramming) so the toolchange happens next to the part. Orca must also exclude the
back-left corner, where the Crossbow, bucket and Blobifier live. With MMU:
`0x207,10x207,10x271,15x271,15x276,44x276,44x300,0x300`; without:
`0x207,10x207,10x271,15x271,15x300,0x300`.

EndlessSpool is on. `MMU_AUTO_ENDLESS_SPOOL` (run at the start of every print)
groups gates holding the same Spoolman filament, and remembers each gate's
filament after it runs out.

MMU errors turn the LEDs red (`STATUS_ERROR`) and send a phone notification
through Mobileraker (`_MMU_STATE_NOTIFY`); a failed toolchange is retried once
before pausing.

## Hardware

| Component | Details |
|---|---|
| Printer | Voron 2.4, 300 × 300 (usable Z 270), `max_velocity` 300, `max_accel` 5000 |
| Mainboard | Fysetc Spider 2.2, STM32F446, 12 MHz crystal, plain USB, Klipper v0.13.0 |
| | `serial: /dev/serial/by-id/usb-Klipper_stm32f446xx_1E0027000F51303530323539-if00` |
| CAN bridge | BTT U2C V2.1, candleLight firmware, `can0` at 1 Mbit/s, USB id `1d50:606f` |
| | **Every CAN device below hangs off this, not off the Spider** |
| Toolhead | A4T on a CNC Xol carriage, Crossbow filament cutter |
| | EBB36 over CAN — `canbus_uuid: a701c91bc20c`, Katapult, Klipper v0.14.0 |
| | Spare, unused: `95b4bab5914c` (EBB36 WWG2) |
| Hotend | Dragon Ace, **0.25 mm nozzle** since 2026-12-01; **PT1000** via the EBB36's MAX31865 (2-wire) on `EBBCan:PA4` |
| Extruder | WWBMG Dual, 50:10, `rotation_distance: 22.6789511`; its two filament sensors (`EBBCan:PB6` before the gears, `EBBCan:PB5` after) belong to Happy Hare |
| Probe | Cartographer V4 over CAN — `canbus_uuid: 623c5a948da6`, offset Y 21.65, in the Xol's `Carto_v4_Module` |
| | Firmware `CARTOGRAPHER 6.2.0`, plugin `1.11.0`; touch homing, 20 × 20 adaptive mesh |
| Input shaper | ADXL345; MZV 48.2 Hz in X, MZV 36.6 Hz in Y (Shake&Tune, 2026-11-30) |
| Bed | Keenovo 750 W, 230 V through an SSR on `PB4`, `Generic 3950` on `PB0`, `max_power: 0.8` |
| Chamber | `Generic 3950` thermistor on `PC0` |
| MMU | QuattroBox v2 (4 gates, encoder, hub with proportional sync sensor, PTC dryer) |
| | Fysetc Chameleon X5 v1.0B over CAN — `canbus_uuid: a369a5b00d05`, Katapult, Klipper v0.14.0 |
| | Happy Hare v4.2.0, Spoolman `push`, EndlessSpool |
| Purge | Blobifier: servo on `PA2` (BL Touch header) **powered by an external 5 V supply**, common GND; bucket switch on `^PA1` |
| Display | BTT PITFT43 V2.0 on the Pi (`/dev/fb0`), driven by KlipperScreen |
| Camera | Logitech C920 (`046d:082d`), focus locked in `crowsnest.conf` |
| Case LEDs | Neopixel GRB ×36 on `PD3`, **powered by their own 5 V supply** |
| Toolhead LEDs | Neopixel GRBW ×3 on `EBBCan:PD3` (1 = logo, 2-3 = nozzle; still named `sb_leds`) |
| Fans | bed fans `PC8`, electronics bay `PB2`, Pi exhaust `PA14` (on/off at 63/57 °C of the Pi CPU) |
| Host | Raspberry Pi 4 4 GB (`VoronPrinter`), user `pi`, Debian 11 bullseye, Wi-Fi |
| Software | Klipper v0.14.0, Moonraker v0.11.0, Mainsail |

**Do not hang loads on the Spider's 5 V rail.** It sags under a servo (that is
why the Blobifier servo has its own supply) and it put noise into the Spider's
analog readings while it fed the case LEDs.

**MMU power and USB.** The X5 runs from the printer's 24 V (Mean Well
LRS-200-24). Never leave its USB jumper JP2 fitted while it is connected to the
Pi: the Pi then tries to power the MMU. A separate supply must share V− with the
printer and be earthed — never floating.

Rebuilding firmware:

- **Spider**: no Katapult. Build for F446, 32 KiB bootloader (application at
  `0x08008000`), 12 MHz, USB. Flash from a microSD card (`firmware.bin`) or by DFU.
- **EBB36 / X5**: Katapult over CAN,
  `python3 ~/katapult/scripts/flashtool.py -i can0 -u <uuid> -f ~/klipper/out/klipper.bin`
  with Klipper stopped. EBB36: G0B1, 8 KiB, 8 MHz. X5: F407, 32 KiB, 12 MHz, CAN on
  PD0/PD1 (`~/klipper/config.x5`).
- **Cartographer**: its own `fw_update.sh` from `~/cartographer_firmware`, never a
  `klipper.bin`.
- **U2C**: candleLight (source in `~/candleLight_fw`); Klipper has no section for
  it, it only provides `can0`.

## Printed mods

Listed because a rebuild has to reprint them, and because the panel and door mods
are what fix the panel thicknesses.

| Mod | Author | What it is |
|---|---|---|
| [THE FILTER, for Voron 2.4](https://www.printables.com/model/334276-the-filter-for-voron-24) | nateb16 (copy by AKinferno) | Carbon filter and the bed fans in one housing, front, under the bed |
| [Clicky-Clacky Door](https://github.com/tanaes/whopping_Voron_mods/tree/main/clickyclacky_door) | whopping | One-piece front door, lift-off hinges, magnet latch, foam seal |
| [BTT Pi TFT43 V2.0 case — clicky-clack mod](https://www.printables.com/model/1255057-btt-pi-tft43-v20-voron-24-touch-screen-case-clicky) | Ninefifty | PITFT43 housing under the front 2020, cut to clear the door |
| [Voron 2.4 Filament Latch](https://www.printables.com/model/172368-voron-24-filament-latch-or-any-2020-extrusion) | Richard M | Panel clips. **3 mm** top and back, **5 mm** sides |
| [Voron Rollback Stands](https://www.printables.com/model/408015-voron-rollback-stands) | Ken226 | Rear lower corners; the printer tips back to open the electronics bay |
| [VoronBFI — Beefy Front Idlers](https://github.com/clee/VoronBFI) | clee | Front idlers that turn belt tension into layer compression |
| [Voron Disco LED Mount Tray](https://www.printables.com/model/795364-voron-discodaylight-on-a-stick-led-mount-tray-with) | Krhom | Tray and snap-on diffuser for the case LED sticks |
| [V2.4 handle](https://mods.vorondesign.com/details/xa84lhUN5aMX4nmfZquaQ) | 1-0-R | Carrying handles, 6 mm clearance for the panel clamp |
| [A4T](https://github.com/Armchair-Heavy-Industries/A4T) | Armchair Heavy Industries | Toolhead, WW-BMG version, 3 mm Dragon Ace spacer |
| [Crossbow Filament Cutter](https://github.com/DW-Tas/Crossbow-Filament-Cutter) | DW-Tas | Cutter on top of the extruder; holder from the A4T repo (*Crossbow cutter holder - WW-BMG*) |
| [Xol Toolhead](https://github.com/Armchair-Heavy-Industries/Xol-Toolhead) | Armchair Heavy Industries | CNC Xol carriage; the Cartographer sits in its `Carto_v4_Module` |
| [Blobifier](https://github.com/Carrot-collective/Blobifier) | Carrot-collective | Purge tray, brush, bucket and shaker at the back-left |
| [QuattroBox](https://github.com/Batalhoti/QuattroBox) | Batalhoti | 4-gate MMU (v2) with dryer |

**THE FILTER is not cosmetic.** Its 5015 fans are `fan_generic bed_fans` on `PC8`
and the entire reason [macros/bedfans.cfg](printer_data/config/macros/bedfans.cfg)
exists — they blow across the underside of the bed, which is also the only thing
that warms the passive chamber. Drop the mod and that file goes with it.

## Install order

From [KIAUH](https://github.com/dw-0/kiauh): Klipper, Moonraker, Mainsail,
KlipperScreen, Crowsnest, Sonar.

Then, manually or through the `update_manager` entries already in
`moonraker.conf`:

| Plugin | Why it is needed |
|---|---|
| [moonraker-timelapse](https://github.com/mainsail-crew/moonraker-timelapse) | **Required** — creates `timelapse.cfg` |
| [KAMP](https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging) (`dev`) | **Required** — creates the `KAMP/` symlink |
| [Happy Hare](https://github.com/moggieuk/Happy-Hare) | **Required with the MMU** — links `mmu/macros/`, `mmu/optional/` and creates the state file |
| [klipper-led_effect](https://github.com/julianschill/klipper-led_effect) | `leds/effects.cfg` will not load without it |
| [Klippain Shake&Tune](https://github.com/Frix-x/klippain-shaketune) | provides `[shaketune]` |
| [Cartographer plugin](https://docs.cartographer3d.com/cartographer-probe/installation-and-setup/software-configuration/klipper-setup) | `cartographer3d-plugin` into `~/klippy-env` |
| [Katapult](https://github.com/Arksine/katapult) | CAN bootloader |
| [mobileraker_companion](https://github.com/Clon1998/mobileraker_companion) | phone app bridge and notifications |
| [klipper-backup](https://github.com/Staubgeborener/klipper-backup) | this backup |
| [Spoolman](https://github.com/Donkie/Spoolman) | **standalone**, not Docker, in `~/Spoolman`, `Spoolman.service` on 7912 |

Happy Hare: run `./install.sh` and pick QuattroBox v2, Chameleon X5 v1, CAN
`a369a5b00d05`, toolhead "A4T WWBMG for A4T Dragon Ace", and Spoolman `push`.
Then check the hand edits the installer does not know about:
`sense_resistor: 0.220` on the X5 gear driver (fixed upstream in Happy Hare
[#1608](https://github.com/moggieuk/Happy-Hare/pull/1608), not yet released),
`dir_pin` inverted on gates 2 and 3, the LED chain as GRB, and the overrides in
`macros/mmu_toolchange.cfg` (compare them with Happy Hare's `mmu_cut_tip.cfg`
after an update).

Spoolman gotchas:

- Its installer uses `uv`, which **downloads its own Python 3.10+**. Bullseye's
  3.9 does not satisfy `requires-python`, but nothing needs upgrading or
  compiling — `uv` handles it on aarch64.
- Data lives in `~/.local/share/spoolman` with the nightly backups and logs. The
  `.env` carries only `SPOOLMAN_HOST` and `SPOOLMAN_PORT`; `SPOOLMAN_DIR_DATA`
  was left out deliberately, so losing `.env` cannot start Spoolman against an
  empty database.
- The installer appends `Spoolman` to `~/printer_data/moonraker.asvc` **without a
  newline**, gluing it to the previous entry and invalidating both. Check it.

## Restoring

```bash
git clone https://github.com/pmelero/voron-config.git /tmp/restore
cp -r /tmp/restore/printer_data/config/. ~/printer_data/config/
sudo systemctl restart klipper
```

Then check the `SAVE_CONFIG` block at the end of `printer.cfg`: it carries the
bed and hotend PID, the bed mesh and the Cartographer scan and touch models.
Unchanged hardware can use them as-is; a new nozzle or probe means recalibrating.

**The MMU calibration is not here** (see below): gear rotation distances,
encoder, bowden lengths, gate map and spools have to be recalibrated with Happy
Hare's `MMU_CALIBRATE_*` commands.

## What is not in this backup

`klipper-backup` skips symlinks by design. These live in the config folder, are
not in the repo, and their own installers recreate them:

- `KAMP` → `~/Klipper-Adaptive-Meshing-Purging/Configuration`
- `timelapse.cfg` → `~/moonraker-timelapse/klipper_macro/timelapse.cfg`
- the files in `mmu/macros/` and `mmu/optional/` → `~/Happy-Hare`

That is why the KAMP and timelapse `[include]` lines use wildcards
(`timelapse*.cfg`, `Line_Purge*.cfg`): Klipper treats a glob that matches nothing
as empty rather than as an error, so the printer **still boots** before those
plugins are reinstalled and you can repair it from the web UI.

Also excluded, via the `exclude` array in the `.env`: `*.db`, `*.stdata`, `*.csv`,
`*.zip`, `*.bak`, `*.bkp`, `*.tmp`, the automatic `printer-<timestamp>.cfg`
copies, and:

- `mmu_vars.cfg` — Happy Hare rewrites it on every filament change (520 of 599
  commits in one week were its own). Its last version is in commit `b7979b0`.
- `sonar.conf` — byte-for-byte the installer default, for a service that is
  disabled.
- `KlipperScreen.conf` — 37 of 38 lines auto-generated, rewritten on every touch
  of the screen.

Kept on purpose, because they carry settings that are not obvious to rebuild:
`crowsnest.conf` (locked webcam focus, 30 fps), `mobileraker.conf` (timezone,
snapshot rotation, printer name), `mmu/.mmu_config` (the Happy Hare installer
answers) and `KAMP_Settings.cfg` (hand-edited `probe_dock_enable: False`, and it
holds the `Line_Purge*.cfg` include).

**Shake&Tune**: the `.png` graphs are backed up, the ~4 MB `.stdata` captures are
not. Retention is `number_of_results_to_keep` in `hardware/input_shaper.cfg` —
read the comment there, it counts files rather than calibration runs, and `0`
wipes the folder instead of meaning "unlimited". Retention does not bound this
repo: every graph ever committed stays in git history regardless.

## How the backup works

Configured in `~/klipper-backup/.env`, which holds the GitHub token and is never
pushed. Only `printer_data/config/*` is backed up, and the repo's `.gitignore` is
**regenerated from the `.env` on every run** — editing it by hand achieves
nothing.

The working repo is `~/config_backup`, emptied after each push; the source of
truth is always `~/printer_data/config/`. **`README.md` is the exception**: it
lives only in `~/config_backup`, never under `printer_data/config/`. The script
keeps it and commits whatever it holds on the next run.

| Trigger | When |
|---|---|
| `klipper-backup-filewatch.service` | every config change, unless printing |
| `klipper-backup-on-boot.service` | at boot |
| cron `0 */4 * * *` | every 4 hours |
| `UPDATE_GIT`, or `bash ~/klipper-backup/script.sh` | by hand |

Commit messages: `ai_describe_commit_command` in the `.env` points at
`~/klipper-backup-msg.sh`, which uses `~/.klipper-backup-msg` as the message if
that file is less than 10 minutes old, then deletes it. Write the message there
**before** saving a config file to get a descriptive commit instead of
`<file> modified - <date>`.

Avoid running it by hand right after saving a file: filewatch is already running
its own backup and the two collide on `.git/index.lock`. Harmless — wait a few
seconds and retry.

**History was rewritten on 2026-12-01** to drop 595 commits that only touched
`mmu_vars.cfg`; every commit after 2026-11-24 changed hash. A bundle with the
previous history is kept outside the repo.

**There is deliberately no `.gitattributes`.** The script wipes everything at the
repo root except `.git`, `README.md` and `.gitmodules`, and only recreates
`.gitignore` — so a `.gitattributes` committed here would be deleted on the next
run and the deletion pushed. Everything the printer writes is LF already; a clone
that edits on Windows should set `core.autocrlf=true` and, if it wants the
guarantee, put `* text=auto eol=lf` in its own `.git/info/attributes`, which is
per-clone and never committed.
