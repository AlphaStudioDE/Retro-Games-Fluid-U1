# Prepare Retro on a USB flash drive

See [portable launcher compatibility and test coverage](README.md#using-the-portable-fluid-games-launcher) before copying files. Keep cores/ and roms/ together. Add your own ROMs before copying to printer storage.

## Check Fluid first

You need a Snapmaker U1 running Fluid with **portable USB game support**. The first LAB package was tested using the portable runtime on a physical U1. Check with the Fluid release notes if your build only recognises the Doom data folder.

## Copy the files

- Extract `Retro-Portable-U1-v0.1.1-lab.zip` on your computer. On Windows, right-click it and choose **Extract All**.
- Open the extracted result and copy the **Retro** folder to the flash drive. On Windows, if the drive is `E:`, the manifest should be at `E:\Retro\fluid-game.json`.
- Add cartridge images you have permission to use to the appropriate subfolders. For a first check, put an uncompressed `.nes` file in `Retro/roms/nes/`. Keep its `.nes` extension.
- Eject the drive, connect it to the U1 and connect a controller. Leave the U1 idle and enable **Root Access** in printer settings before launching.

## Add Retro to Games

1. Open **Fluid Labs → Games → Add game**.
2. Enter **Retro** and select **Use this folder**, then **Play from USB**.
3. From Games, open **Retro**. Press **A** to enter a console and **A** again to launch a game. **B** goes back in the menu.
4. Hold **Start + L + R** during gameplay to exit. You can unplug the flash drive when Fluid is back.

## If something is missing

| What you see | Check |
|---|---|
| Retro folder is missing in Add game | Confirm the U1 sees the drive and that you copied the extracted folder. |
| Retro folder opens without **Use this folder** | Check for `Retro/fluid-game.json` beside `bin`, `cores` and `roms`. A second nested `Retro` folder is a common extraction mistake. Check that the build has portable game support. |
| A console has an empty list | Check the file extension and the matching [ROM folder](README.md#supported-systems). |
| The launch ends immediately | Check that the U1 is idle, Root Access is enabled and all files from the ZIP are still present. |
| A gamepad doesn’t respond | Connect it before opening Retro and try again. Report its model and USB connection if the problem persists. |

**Jaguar requires the v0.1.1-lab Retro profile.** Use uncompressed .j64, .jag or .rom files in `Retro/roms/jaguar/`. Keep v0.1.0-lab on older firmware.
