# EventScripts-Emulator for Windows 7 (Python 3.13) — WCS edition

A fork of [Ayuto/EventScripts-Emulator](https://github.com/Ayuto/EventScripts-Emulator) packaged to run **EventScripts-format WCS races** (such as the [Content-Package-Master-Collection](https://github.com/ManifestManah/Content-Package-Master-Collection)) on a **Windows 7 CS:S dedicated server** with the Windows 7 builds of Source.Python.

## Part of the Windows 7 CS:S + WCS stack

This repo is one of three releases that together run **WCS (Warcraft: Source) on a Windows 7 Counter-Strike: Source server**, with no VxKex or other compatibility layer. Each does a different job. The full setup needs all three, plus the third-party pieces listed below.

| Release | What it does | Depends on |
|---|---|---|
| [sourcemod-Win7](https://github.com/FootMassage1/sourcemod-Win7) | SourceMod 1.12 that loads on Windows 7. Provides the admin system and SourceMod plugins, including the Master Collection's `custom_ManifestCommandLibrary.smx`. | Metamod:Source |
| [Source.Python-Win7](https://github.com/FootMassage1/Source.Python-Win7) | Source.Python with Python 3.13 for Windows 7. WCS is a Source.Python plugin, so nothing else in the stack runs without this. | Metamod:Source |
| [EventScripts-Emulator-Win7](https://github.com/FootMassage1/EventScripts-Emulator-Win7) | Runs old EventScripts-format content as a Source.Python plugin. The Master Collection's 270+ races are in that format, so WCS needs it to load them. | Source.Python-Win7 |

SourceMod and Source.Python do not depend on each other; both load through Metamod. The emulator runs inside Source.Python, and WCS uses the emulator to read the races.

**Third-party pieces:**
- [Metamod:Source](https://www.metamodsource.net/) 1.12 (the official 32-bit files work as they are)
- [srpg/WCS, branch `Fixed`](https://github.com/srpg/WCS/tree/Fixed)
- [ManifestManah/Content-Package-Master-Collection](https://github.com/ManifestManah/Content-Package-Master-Collection) (races and items)

**Install order:**
1. Metamod:Source, then check the server starts.
2. [sourcemod-Win7](https://github.com/FootMassage1/sourcemod-Win7)
3. [Source.Python-Win7](https://github.com/FootMassage1/Source.Python-Win7)
4. WCS (`Fixed` branch)
5. [EventScripts-Emulator-Win7](https://github.com/FootMassage1/EventScripts-Emulator-Win7)
6. The Master Collection. Load order in `autoexec.cfg` matters: `es_emulator`, then `wcs`, then `commandsx`.

Tested together on Windows 7 with the current CS:S dedicated server: all three load and WCS runs with the Master Collection's races.

## What differs from upstream

- `helpers.py`: `ctypes.util.find_library` is imported lazily, only on non-Windows platforms. On Windows the import is never executed. In testing on Windows 7 with the Source.Python-Win7 bundle, a top-level `import ctypes` crashed srcds with an access violation. The likely cause is that the bundle's `_ctypes.pyd` comes from Python 3.13.2 while `python313.dll` is PythonVista's 3.13.18, but that is a suspicion, not a proven cause. Avoiding the import is what made the emulator load.
- `keymenulib.py`: removed a stray `)` that was a syntax error.
- Removed `packages/site-packages/lib2to3` (a stale Python 3.5.1 copy). The Python 3.13 copy in `packages/custom/lib2to3` is the one used.
- `wcs-extras/`: the pieces WCS needs on top of the emulator, taken from [ManifestManah/EventScripts-Emulator-For-WCS](https://github.com/ManifestManah/EventScripts-Emulator-For-WCS): the `wcs/tools` EventScripts addons (`wcs_essentials`, `commands`, `mani_gravityfix`, `abilitys`), the `commandsx` Source.Python plugin, the SourceMod plugin `custom_ManifestCommandLibrary.smx` (with source), and the effect materials/models/sounds.

Everything else is unchanged upstream code (based on upstream commit `469a131`). It includes `muparser.cp313-win32.pyd`, a 32-bit Python 3.13 build of the muparser binding.

## Tested on

Windows 7, the latest CS:S dedicated server at the time of testing (December 2026), Metamod 1.12, SourceMod 1.12.0.7266 (Win7 fork), Source.Python-Win7, srpg/WCS `Fixed`, and the Master Collection. WCS loads with ESC support enabled, the emulator loads, and the races load.

## Requirements

- Windows 7 SP1 with the stack above already working.
- [Visual C++ 2015–2022 Redistributable, **x86**](https://aka.ms/vs/17/release/vc_redist.x86.exe). The muparser module needs `msvcp140.dll`, which the Source.Python-Win7 package does not include. A Windows 7 machine may also need the Universal C Runtime update (KB2999226) before the redistributable installs.

## Install

Paths are relative to your server's `cstrike` folder.

1. **Remove old emulator files**, if you have any. Do not merge over them:
   - `addons\source-python\plugins\es_emulator\`
   - `addons\source-python\plugins\commandsx\`
   - `addons\source-python\packages\custom\muparser.cp36-win32.pyd` and any `muparser*.so`
   - `addons\source-python\packages\site-packages\lib2to3\`
2. **Copy `addons\`** from this repo into `cstrike\`.
3. **Copy `wcs-extras\cstrike\`** contents (`addons`, `materials`, `models`, `sound`) into `cstrike\`. Put the effect files on FastDL too if you use it.
4. **Install WCS** from srpg/WCS `Fixed` and the **Master Collection** as their READMEs describe. Copy the Master Collection's `addons`, `cfg` and `resource` folders into `cstrike\`.
5. **`cfg\autoexec.cfg`** must load things in this order, emulator first:
   ```
   sp plugin load es_emulator
   sp plugin load wcs
   sp plugin load commandsx
   es_load wcs/tools/wcs_essentials
   es_load popup
   ```
   The Master Collection's own `autoexec.cfg` already has this, followed by its `es_load wcs/loaders/racepack_*` lines.
6. Start the server. Loading 270+ races takes a while. Wait for the "Server is hibernating" line.

`wcs` or `wcsmenu` in chat opens the menu and `changerace` picks a race. Put your SteamID in `cfg\source-python\wcs\privileges.json` for admin access.

## Troubleshooting

- **"No races found (ESC: True)":** the Master Collection (`cfg\source-python\wcs\races.ini` and the loaders) is not installed yet.
- **`No module named 'muparser'`:** a stale cp36 muparser is still in `packages\custom`, or the VC++ x86 runtime is missing.
- **Crash or hang at startup:** add this at the very top of `plugins\es_emulator\es_emulator.py`. It writes Python tracebacks to a file even on a hard crash:
  ```python
  import faulthandler
  _fault_file = open(r'C:\cssserver\cstrike\es_fault.log', 'w')
  faulthandler.enable(file=_fault_file, all_threads=True)
  ```
  Console `print` output is not captured by `-condebug`, so use this file for crashes.
- **Other plugins crash on `import ctypes`:** that is the Python bundle mismatch described above. It lives in the Source.Python packaging, not in this emulator.

## Credits and licensing

- EventScripts Emulator by [Ayuto](https://github.com/Ayuto). Upstream has no `LICENSE` file as of the commit this fork is based on, so check with the author before redistributing beyond this fork. The bundled EventScripts libraries carry their own `eventscripts/license.txt`.
- `wcs-extras/` content by [ManifestManah](https://github.com/ManifestManah). I did not find a license file in the sources I used, so the same caveat applies.
- WCS by Tha Pwned and srpg (`Fixed` branch). Python 3.13 for Windows 7 by [adang1345 (PythonVista)](https://github.com/adang1345/PythonVista).

## Upstream usage notes

The upstream emulator can also run any EventScripts addon placed in `plugins\es_emulator\eventscripts\`. Run `ese convert <addon name>` to run the Python 2 to 3 converter, then `es_load <addon name>`. Upstream's development status and known gaps are in the [original README](https://github.com/Ayuto/EventScripts-Emulator#readme).
