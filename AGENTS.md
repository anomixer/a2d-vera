# a2d-vera Repository Structure

This repository consolidates Apple II DeskTop with VERA card support into a single repo with two branches.

## Branches

### `main`
- Synced with upstream [a2stuff/a2d](https://github.com/a2stuff/a2d)
- Clean, baseline a2d source
- No VERA modifications

### `vera`
- Contains all VERA-related work in two subdirectories:
  - `vera-mirror/` - VERA screen mirroring support (DHGR → 640x480 VGA)
  - `vera-sd/` - VeraSD SD-card support with boot disk integration

## Directory Layout on `vera` Branch

```
c:\dev\a2d-vera/
├── [Standard a2d source files and directories]
├── vera-mirror/           ← VERA display driver & screen mirroring
│   ├── driver/           (vera_drv.s, vera_lc.s)
│   ├── src/              (DeskTop source overrides for VERA)
│   ├── bin/              (Build utility overrides)
│   ├── build.py          (Build script - creates isolated workspace)
│   ├── images/           (Output: A2D-vera-mirror.hdv)
│   ├── tools/            (Verification utilities)
│   └── AGENTS.md         (Detailed engineering log)
│
├── vera-sd/              ← VeraSD SD-card boot disk integration
│   ├── A2-Desktop-1.5-en_800k-VeraSD.2mg  (Boot disk with VeraSD installer)
│   ├── VeraSD-IFS-ProDOS.img.zip          (32 MiB SD card fixture archive)
│   ├── README.md         (Integration documentation)
│   └── AGENTS.md         (Rebuild procedures using Cadius + verasdtool)
│
├── docs/                 (GitHub Pages landing page)
│
└── [Other a2d source: src/, bin/, res/, tests/, etc.]
```

## Building

### VERA Mirror Build
Requires [cc65](https://cc65.github.io/cc65/) on PATH:

```powershell
cd c:\dev\a2d-vera
git checkout vera
$env:PATH = 'C:\cc65\bin;' + $env:PATH
python vera-mirror\build.py
```

Output: `vera-mirror\images\A2D-vera-mirror.hdv`

### VeraSD Boot Disk
Follow procedures in `vera-sd/AGENTS.md`:
- Clone [verasdtool](https://github.com/anomixer/verasdtool)
- Build the VeraSD ProDOS installer
- Use Cadius to update the boot disk image

## Syncing with Upstream

To pull latest changes from a2stuff/a2d into the `main` branch:

```powershell
cd c:\dev\a2d-vera
git checkout main
git pull upstream main
git push origin main
```

Then rebase `vera` branch onto the updated `main` if needed:

```powershell
git checkout vera
git rebase main
```

## Key Files

- **vera-mirror/AGENTS.md**: Complete VERA mirroring engineering log, memory map, and design decisions
- **vera-sd/AGENTS.md**: VeraSD integration procedures and rebuild instructions
- **Main README.md**: Original a2d project documentation (unchanged)
