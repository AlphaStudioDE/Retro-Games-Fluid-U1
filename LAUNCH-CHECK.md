# Retro Games on Fluid U1

Select Retro once in Games. Keep the emulator cores and the roms directory together. Supply your own ROMs.

## Verify the download

Download [Retro-Portable-U1-v0.1.1-lab.zip](https://github.com/AlphaStudioDE/Retro-Games-Fluid-U1/releases/download/v0.1.1-lab/Retro-Portable-U1-v0.1.1-lab.zip) from the [release page](https://github.com/AlphaStudioDE/Retro-Games-Fluid-U1/releases/tag/v0.1.1-lab). Run one of these commands from the download directory and compare the result with the SHA-256 below.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Retro-Portable-U1-v0.1.1-lab.zip'
```

```sh
sha256sum 'Retro-Portable-U1-v0.1.1-lab.zip'
```

```text
9ebcc859732bbb228d4bdd7a55fbd7baed5c2d76127386560d6024fb8be93f5e
```

## Before starting

Use a Fluid build with the matching Games adapter. The presence of the Games menu alone does not confirm compatibility. If the launcher does not recognize the folder, check the folder layout in the [setup guide](README.md) and confirm adapter support with the firmware maintainer. Keep the printer idle and leave the drive connected until Fluid returns.

The U1 integration tests used internal storage. Touchscreen registration from removable media, normal controller exit and save recovery still need a full test on the integrated firmware.

**Jaguar requires the v0.1.1-lab Retro profile.** Use uncompressed .j64, .jag or .rom files in `Retro/roms/jaguar/`. Keep v0.1.0-lab on older firmware.
