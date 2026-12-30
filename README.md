# Retro Games for FluidU1

> **FluidU1 1.3.8 · Compatibility check**  
> The v0.1.1-lab ZIP matches the 1.3.8 Games profile. We compared the manifest and every file listed in the firmware’s checksum table. Add Retro once, then choose a system inside the launcher. Atari Jaguar remains experimental. Performance varies by ROM. Earlier gameplay results were measured on previous builds. We have not run this package on a printer with 1.3.8 yet.

I wanted to see what else the Snapmaker U1 could do with its little screen and a USB controller. That turned into **Retro**, a small launcher for ten classic console families that you can carry on a flash drive.

The idea is to give the printer one more thing it can do while it’s idle. Retro has its own menu and emulator cores. FluidU1 adds it as a single game from USB, the same way it can add a compatible game built by anyone else. You pick a console, choose a game with your controller, and return to FluidU1 when you’re done.

**This is a LAB preview.** You need a [FluidU1](https://github.com/jarczakpawel/fluid-u1) build with **portable USB game support**. A build that only has the original Doom launcher requires the portable Games update. The ZIP is a game package.

> **Atari Jaguar preview** requires the updated Retro v0.1.1-lab Games profile in FluidU1. Check your firmware before upgrading. If it only supports the old profile, keep [v0.1.0-lab](https://github.com/AlphaStudioDE/Retro-Games-Fluid-U1/releases/tag/v0.1.0-lab). Back up your ROMs and saves before replacing any files.

[Download the USB package](https://github.com/AlphaStudioDE/Retro-Games-Fluid-U1/releases/tag/v0.1.1-lab)

**[USB package · v0.1.1-lab](https://github.com/AlphaStudioDE/Retro-Games-Fluid-U1/releases/download/v0.1.1-lab/Retro-Portable-U1-v0.1.1-lab.zip)** · [Verify the download and check compatibility](LAUNCH-CHECK.md)

## Using the portable FluidU1 Games launcher

On a build with the Games adapter, open **FluidU1 Labs → Games → Add game**, select **Retro**, then choose **Use this folder**. Play from USB with the drive connected or choose **Copy to printer** with at least 1 GiB free beyond the package size. Copying will stop if a local installation already exists.

Keep cores/ and roms/ together. Add your own ROMs before copying to printer storage. Keep the original `fluid-game.json` and runtime files together. If the folder is missing from Games, check that your FluidU1 build includes the matching **v0.1.1-lab** profile. Editing the manifest or mixing files from different releases can prevent launch.

**Tested on a Snapmaker U1** — The Retro menu reached the LCD. Its idle refresh rate does not measure emulator performance. Each console needs a separate gameplay check. We launched the adapter directly from internal test storage with sound muted and verified FluidU1 returned after a timed stop. USB selection from the touchscreen and normal controller exit remain to be checked on the integrated build.

## Set up the flash drive

1. Download **`Retro-Portable-U1-v0.1.1-lab.zip`** from the release. Extract it and copy the resulting **`Retro` folder** to the root of your flash drive.
2. Put your own cartridge images in the matching folders in **`Retro/roms/`**. For example, put an NES game in `Retro/roms/nes/`. The download ships with empty ROM folders.
3. Eject the drive from your computer and plug it into the U1. Connect a USB gamepad. Keep the printer idle and enable **Root Access** in the printer’s settings, as the Games launcher uses it for recovery.
4. On the U1, open **FluidU1 Labs → Games → Add game**. Open the **Retro** folder, select **Use this folder**, then choose **Play from USB**.
5. Open **Retro** from the Games list. Use the **D-pad** to move, **A** to select and **B** to go back. During gameplay, hold **Start + L + R** for about one second to return to FluidU1.

Your drive should look like this. The filenames for your own games can be different.

```text
USB drive/
└── Retro/
    ├── fluid-game.json
    ├── bin/
    ├── cores/
    └── roms/
        ├── nes/
        │   └── My game.nes
        ├── snes/
        ├── jaguar/
        └── ...
```

Keep the drive plugged in until you have returned to FluidU1. Cartridge saves are kept on the printer. For setup checks and controller tips, see the [USB guide](USB-SETUP.md).

## Supported systems

| System | ROM folder | Extensions |
|---|---|---|
| NES / Famicom | `nes` | `.nes` |
| Super Nintendo | `snes` | `.sfc`, `.smc` |
| Game Boy | `gb` | `.gb` |
| Game Boy Color | `gbc` | `.gbc` |
| Game Boy Advance | `gba` | `.gba` |
| Sega Master System | `sms` | `.sms` |
| Sega Game Gear | `gg` | `.gg` |
| Mega Drive / Genesis | `md` | `.md`, `.gen` |
| Nintendo 64 (LAB) | `n64` | `.z64`, `.v64`, `.n64` |
| Atari Jaguar (LAB) | `jaguar` | `.j64`, `.jag`, `.rom` |

Place your uncompressed cartridge dumps in `Retro/roms/jaguar/`. Jaguar CD and keypad overlays are outside this preview. Two ARM64 tests under QEMU returned 120/120 and 300/300 frames with audio samples. Physical U1 performance and controller mapping remain unverified.

## On the U1

<img src="screenshots/retro-menu-u1.png" width="480" height="320" alt="The Retro console picker on the Snapmaker U1 display">

<img src="screenshots/n64-savetest-u1.png" width="480" height="320" alt="The N64 SaveTest cartridge running on the Snapmaker U1 display">

Both frames were captured from the U1’s display path. The second shows [Christopher Bonhage’s SaveTest-N64](https://github.com/meeq/SaveTest-N64). In a separate end-to-end test, I went from the portable Retro menu into an NES test cartridge and back to FluidU1. That run used a test USB mount and a virtual gamepad on the physical U1. Retail game compatibility and physical USB controller testing are still open for this preview.

If you try it, I’d like to hear what controller you used and which system you played. If something fails, opening an issue with your FluidU1 build and console makes it much easier to reproduce.

— Damian Borkowski

## Credits and source

Thanks to Paweł Jarczak and the FluidU1 project, and to the authors of Libretro and the emulator cores. This is a free, non-commercial preview. The release includes the cores’ notices and a separate corresponding-source archive. See [Third-party notices](THIRD-PARTY.md).
