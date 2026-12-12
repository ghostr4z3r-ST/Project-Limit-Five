# Building Project Limit Five 0.8.16

## Requirements

- 64-bit Windows and 64-bit Python 3 (Python 3.9 or newer is required by the source).
- PyInstaller (the exact tested version is not yet recorded).
- An existing EDOPro installation for gameplay testing.

## Build

From the repository root, run `Build_Windows_Release.cmd`. The script installs PyInstaller if missing and invokes `Build_Release.py`. Alternatively, install the build dependency with `python -m pip install -r requirements-build.txt` and run `python Build_Release.py` using 64-bit Python on Windows.

The expected output is `LimitFive_v0.8.16_Windows_x64.zip`. Record the Python and PyInstaller versions used for successful builds.

## Testing and distribution

Close EDOPro before installing or changing its directory. Extract the generated archive and launch `script/Project_Limit_Five/LimitFive_ControlCenter.exe`. Select the existing EDOPro installation. Use only intended local or private duels; disable the ruleset before public server play. Set the manual SP perspective for each duel.

This source preparation does not establish that the Windows build, installation or multiplayer works. The compiled dependency inventory, required licence notices and Lua integration licence review remain pending. Do not distribute the binary until these checks are complete.
