# flint-giac

Pruned 40-file headless embedded Giac 1.9 CAS core for **FlintOS**.

## Overview

- Based on Bernard Parisse's Giac / Xcas / KhiCAS engine (1.9 snapshot imported from `ExistOS-Team/giac_xcas-for-39gii`).
- All unused KhiCAS calculator UI, viewer, font, image, Casio/NumWorks/Nspire build files, and uncompiled CAS modules have been removed (leaving only the 40 compiled CAS `.cc` sources plus compiler-verified headers, `SConstruct`, `.gitignore`, and license files).
- Note: `-DKHICAS` is retained as Giac's internal embedded-engine macro (static builtin lexer tables, `NO_STDEXCEPT`, `NO_RTTI`, LibTomMath integer backend, abort/console hooks). Minimal legacy-named headers (`kdisplay.h`, `k_csdk.h`, `k_defs.h`, `syscalls.h`) remain because core Giac files reference them under `-DKHICAS -DHP39`.

## Key Embedded Patches

- **No GMP dependency**: uses `LibTomMath` via `gmp_replacements.h` and `config.h`.
- **28 KB fixed `ALLOC32` slab (`gen_slab.h`)**: ARM926 `CLZ` fast-path for `tab16` / `tab24` / `tab32` / `tab48`.
- **Lightweight matrix reduction (`small_rref.h`)** and embedded CAS fixes.
- **`Bidon` stream sink & `HP39` guards**: strips `libstdc++` `iostream` / `fstream` bloat.
- **Strict improper-integral divergence checks** across poles (`intg.cc`, `intgab.cc`).
- **x86_64 `-DKHICAS` lexer lookup fix** (`global.cc`): dereferences `builtin_lexer_functions_` consistently on x86_64 and ARM so host/SDL2 builds need no external shim.

## Building Standalone

```bash
scons -j$(nproc)
```

Requires `arm-none-eabi-gcc` / `arm-none-eabi-g++` and `LibTomMath` headers at `../LibTomMath` (override with `tommath_dir=...`).

## Attribution & License

- **Bernard Parisse** — author of Giac / Xcas / KhiCAS.
- **ExistOS-Team** — original HP 39GII port (`giac_xcas-for-39gii`).
- Licensed under **GPL-3.0** (matching Giac/Xcas/FlintOS). `tinymt32.{cc,h}` carries its BSD license notice in `tinymt32_license.h`.
