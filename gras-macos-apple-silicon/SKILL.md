---
name: gras-macos-apple-silicon
description: Use when installing, repairing, verifying, or explaining ESA GRAS 06.00.01 on macOS Apple Silicon, especially with an isolated Geant4 10.7.p04 build, CMake 4 compatibility fixes, zsh setup, clean batch tests, and Qt/OpenGL visualization.
---

# GRAS macOS Apple Silicon

Use this skill for ESA GRAS installation and repair on macOS Apple Silicon. Optimize for a controlled user-level install that does not disturb other Geant4 versions, shell startup files, proxy/VPN settings, or API-key environments.

## Defaults

- Keep GRAS separate from Geant4 installs.
- Preferred GRAS version for the ESA 06.00 line: `06.00.01`.
- Preferred GRAS install prefix: `~/Applications/gras/06.00.01`.
- Preferred GRAS source/build layout:
  - Source: `~/program/gras/gras-06-00-01`
  - Build: `~/program/gras/build-06.00.01`
- Use a dedicated Geant4 for GRAS:
  - Geant4 install: `~/Applications/geant4/10.7.p04-gras`
  - Geant4 package dir: `~/Applications/geant4/10.7.p04-gras/lib/Geant4-10.7.4`
- Do not edit `.zshrc`, proxy variables, Claude/Codex/API-key settings, or unrelated Geant4 installs unless the user explicitly asks.

## Geant4 Requirement

GRAS 06.00.01 is intended for Geant4 10.7.x. For this setup, use Geant4 `10.7.p04` (`geant4-config --version` reports `10.7.4`).

If Geant4 10.7.p04 is not already installed, use the `geant4-macos-apple-silicon` skill, but build it into an isolated GRAS-specific prefix instead of replacing existing Geant4 installs.

Useful Geant4 configuration choices:

```bash
-DGEANT4_INSTALL_DATA=ON
-DGEANT4_USE_QT=ON
-DGEANT4_USE_QT_QT5=ON
-DGEANT4_USE_GDML=ON
-DGEANT4_USE_OPENGL_X11=ON
-DGEANT4_USE_RAYTRACER_X11=ON
-DGEANT4_BUILD_MULTITHREADED=ON
-DGEANT4_USE_SYSTEM_ZLIB=ON
```

On newer macOS/CMake combinations, Geant4 10.7.p04 may need small local fixes:

- Bundled zlib may fail; prefer `-DGEANT4_USE_SYSTEM_ZLIB=ON`.
- `source <prefix>/bin/geant4.sh` may fail in zsh because of old self-location logic. Workaround:

```zsh
cd "$HOME/Applications/geant4/10.7.p04-gras/bin"
source ./geant4.sh
```

- If GRAS configure fails in `Geant4PackageCache.cmake` with `Macro invoked with incorrect arguments`, patch only the isolated Geant4 metadata:

```cmake
geant4_set_and_check_package_variable(EXPAT_LIBRARY "" FILEPATH "")
```

## Configure GRAS

Use the old Geant4 package directory, not the newer Geant4 11-style `lib/cmake/Geant4` path:

```bash
env -u Geant4_DIR -u G4INSTALL -u G4SYSTEM -u G4INCLUDE -u G4LIB \
  -u G4LIB_BUILD_SHARED -u G4LIB_BUILD_STATIC \
  cmake -S "$HOME/program/gras/gras-06-00-01" \
  -B "$HOME/program/gras/build-06.00.01" \
  -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_POLICY_VERSION_MINIMUM=3.5 \
  -DGRAS_INSTALL_PREFIX="$HOME/Applications/gras/06.00.01" \
  -DSTATIC_BUILD=OFF \
  -DGeant4_DIR="$HOME/Applications/geant4/10.7.p04-gras/lib/Geant4-10.7.4" \
  "-DCMAKE_INSTALL_RPATH=@loader_path/../lib;$HOME/Applications/geant4/10.7.p04-gras/lib"
```

The `CMAKE_INSTALL_RPATH` is important on macOS because GRAS links to Geant4 libraries via `@rpath`. Without it, `gras` may fail at runtime with messages like:

```text
Library not loaded: @rpath/libG4Tree.dylib
```

Build and install:

```bash
cmake --build "$HOME/program/gras/build-06.00.01" -j4
cmake --install "$HOME/program/gras/build-06.00.01"
```

## GRAS Source Fixes

GRAS 06.00.01 has small macOS compatibility issues. Apply minimal local patches when needed.

### zsh/PYTHONPATH setup

In `CMakeLists.txt`, set `pythonpathname` for Darwin too:

```cmake
if(${CMAKE_SYSTEM_NAME} STREQUAL "Darwin")
    set(libpathname DYLD_LIBRARY_PATH)
else()
    set(libpathname LD_LIBRARY_PATH)
endif()
set(pythonpathname PYTHONPATH)
```

In `cmake/Templates/gras-env.sh.in`, test the variable value:

```bash
if test "x${@pythonpathname@}" = "x" ; then
```

Regenerate CMake and reinstall after patching.

### Qt visualization after macro execution

GRAS creates a `G4UIExecutive` only when no macro is supplied. For Qt visualization launched from a macro, patch `source/executable/gras.cc` so `gras -u Qt -m macro.g4mac` creates a UI session, executes the macro, then starts the UI session.

Pattern:

```cpp
G4UIExecutive *ui = nullptr;
if (GrasConf->GrasMacroFiles.size() == 0 || !GrasConf->GrasUISession.empty())
   ui = new G4UIExecutive(argc, argv, GrasConf->GrasUISession);
```

Then execute macros if present, and call:

```cpp
if (ui) {
   ui->SessionStart();
   delete ui;
}
```

Use this only for local usability; keep normal batch behavior unchanged when `-u` is not supplied.

## Local Setup Script

Prefer a standalone opt-in script instead of changing shell startup files:

```zsh
# ~/Applications/gras/06.00.01/setup-gras-06.00.01.zsh
export GEANT4_GRAS_INSTALL="$HOME/Applications/geant4/10.7.p04-gras"
export GRASINSTALL="$HOME/Applications/gras/06.00.01"

_gras_setup_old_pwd="$PWD"
cd "$GEANT4_GRAS_INSTALL/bin" || return 1
source ./geant4.sh
cd "$_gras_setup_old_pwd" || return 1
unset _gras_setup_old_pwd

source "$GRASINSTALL/bin/gras-env.sh"
```

Use:

```zsh
source ~/Applications/gras/06.00.01/setup-gras-06.00.01.zsh
```

## Verification

Check versions:

```bash
zsh -lc 'source ~/Applications/gras/06.00.01/setup-gras-06.00.01.zsh && geant4-config --version && gras-config --version && command -v gras'
```

Expected:

```text
10.7.4
06.00.01
~/Applications/gras/06.00.01/bin/gras
```

For a clean GDML verification, use an example that includes `GDMLSchema`, such as:

```text
~/Applications/gras/06.00.01/share/examples/gras_tutorial/seeds/gras_example
```

Copy the whole example to a scratch directory, keep `geometry/` and `GDMLSchema/` together, create `data/`, and run a small batch macro. Avoid judging installation health from examples that reference `gdml.xsd` but do not include it.

## Visualization

For Qt/OpenGL visualization, run GRAS from the normal macOS GUI Terminal, not a headless/background tool process. Use:

```bash
gras -u Qt -m macros/visual_qt_interactive.g4mac
```

In the macro, prefer explicit Qt OpenGL:

```text
/vis/scene/create
/vis/open OGLSQt 1000x800-0+0
/vis/drawVolume
/vis/viewer/set/style w
/vis/viewer/set/auxiliaryEdge true
/vis/viewer/flush
```

If the log says `Using fallback graphics system: OpenGLStoredX (OGLSX)` or `couldn't open display`, the process did not get a Qt UI session or GUI display. Do not tune XQuartz first; use `-u Qt` and run from the user GUI Terminal.

## Troubleshooting

- `No viewer created`: find the first visualization error above it. Later `no current viewer` messages are symptoms.
- `Cannot create window: no screens available`: process is not running in a GUI session. Launch from Terminal/Finder.
- `G4GDML: VALIDATION` warnings about `gdml.xsd`: the schema file is missing relative to the GDML file. Use a complete example folder with `GDMLSchema`.
- CMake warns about removed Python modules under CMake 4: usually non-fatal for GRAS 06.00.01 when `CMAKE_POLICY_VERSION_MINIMUM=3.5` is supplied.
- Do not use Geant4 11 for GRAS 06.00.01 unless doing a porting project; use isolated Geant4 10.7.x.
