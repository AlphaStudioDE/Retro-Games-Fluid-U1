# Core build notes for v0.1.1-lab

The companion source asset contains Git source archives of the pinned repositories. Extract each into its own directory. Each core is a Linux AArch64 Libretro shared object. The six existing core binaries were built using Zig's C and C++ drivers targeting `aarch64-linux-gnu.2.38` and `-mcpu=cortex_a53`. Use compiler wrappers or pass these commands as the upstream `CC` and `CXX` values. Build without LTO where it is unsupported by the target toolchain.

| Core | Build entry point |
|---|---|
| FCEUmm | GNU Make in the repository root, `platform=unix`. |
| Gambatte | GNU Make in the repository root, `platform=unix`. |
| Snes9x | GNU Make in `libretro/`, `platform=unix`. |
| Genesis Plus GX | GNU Make with `Makefile.libretro` in the repository root, `platform=unix`. |
| mGBA | CMake with an ARM64 Linux toolchain, Release mode, and the options below. Build `mgba_libretro`. |
| Mupen64Plus-Next | Apply `mupen64plus-u1.patch`, then use GNU Make with `platform=unix ARCH=aarch64 FORCE_GLES=1 HAVE_EGL=1`. Build the AArch64 dynamic recompiler with GLideN64, using Khronos EGL/GLES headers and linking to the U1 Mali runtime. The optional Parallel RSP is outside this configuration. |

```text
-DBUILD_LIBRETRO=ON -DSKIP_LIBRARY=ON -DBUILD_QT=OFF -DBUILD_SDL=OFF
-DDISABLE_DEPS=ON -DENABLE_SCRIPTING=OFF
```

The mGBA compiler probes must compile and link for ARM64. Its optional cinema test fixture directory is excluded from the source download. The Mupen64Plus-Next tree has an unused Parallel RSP Git submodule reference that is outside this build. When linking Mupen64Plus-Next on Windows, pass a response file with the object list to avoid the command length limit. Use `llvm-strip --strip-debug` on the release artifacts.

## Virtual Jaguar

Extract virtualjaguar-fe9b5a0.tar.gz from the companion source archive. The standalone app and test fixtures are excluded. The core was rebuilt from this archive on Ubuntu 24.04 with GCC 13.

```sh
cd virtualjaguar
make -j3 platform=unix CC="aarch64-linux-gnu-gcc -mcpu=cortex-a55" CXX=aarch64-linux-gnu-g++ AR=aarch64-linux-gnu-ar LD=aarch64-linux-gnu-gcc
```

The output is virtualjaguar_libretro.so. Rebuilt binaries require their own reviewed Games profile.
