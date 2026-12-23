# Third-party notices

| Component | Licence | Where |
|---|---|---|
| cgltf (jkuhlmann/cgltf) | MIT | `third_party/cgltf/LICENSE` |
| OpenXR-SDK loader and headers (KhronosGroup, release-1.1.41) | Apache-2.0 | `third_party/OpenXR-SDK/LICENSE` |
| basis_universal transcoder (BinomialLLC, c9891ef) | Apache-2.0 | `third_party/basisu/LICENSE` |
| Zstandard decoder (zstddeclib, bundled with basis_universal) | BSD-3-Clause | `third_party/basisu/zstd/LICENSE` |
| Meta Platform SDK loader `libovrplatformloader.so` (v210, release builds only; not in git) | Oculus SDK License Agreement | `third_party/ovr_platform_sdk/LICENSE.txt` (local) |
| Inter 4.1, Medium and SemiBold (rsms/inter; rendered into `quest/assets/ui_atlas.bin`, the font files are not shipped) | SIL Open Font License 1.1 | `third_party/inter/LICENSE.txt` |
| Android NDK native_app_glue | Apache-2.0 | compiled from the NDK |
| DejaVu Sans Bold (wordmark in the logo, icons and store art; rendered into the PNGs, the font file is not shipped) | Bitstream Vera / DejaVu licence | matplotlib's bundled copy, `LICENSE_DEJAVU` |
| cadquery-ocp 8.0.1.1.0 (OCP, Python binding of OCCT; companion STEP reader, dynamically linked, optional) | Apache-2.0 | `cadquery_ocp/LICENSE` in the wheel |
| Open CASCADE Technology 8.0.1 (inside cadquery-ocp, shared libraries `libTK*.dylib` / `TK*.dll`) | LGPL-2.1 with the Open CASCADE exception | https://dev.opencascade.org/resources/licensing; the notice ships with the companion app |
| VTK 9.6.2 (shared libraries linked by OCP, shipped with the companion app) | BSD-3-Clause | `vtk` wheel licence files |
| pystray 0.19.5 (companion menu-bar / tray icon, imported dynamically, optional) | LGPL-3.0 | https://github.com/moses-palmer/pystray; the notice ships with the companion app |
| Pillow 13.0.0 (icon image for pystray, the model's picture in the companion) | MIT-CMU (HPND) | `pillow-*.dist-info/LICENSE` in the wheel |
| tkinterdnd2 0.7.0 (files dropped on the companion's window, optional) | MIT | `tkinterdnd2-*.dist-info/licenses/LICENSE` in the wheel |
| tkdnd 2.10.3 (the library inside tkinterdnd2, shipped with the companion app) | Tcl/Tk licence (BSD style) | https://github.com/petasis/tkdnd |
| PyObjC 13.1 (pyobjc-core, -Cocoa, -Quartz; macOS backend of pystray) | MIT | `pyobjc_*.dist-info/LICENSE.txt` in the wheels |
| six 1.17.0 (used by pystray) | MIT | `six-*.dist-info/LICENSE` in the wheel |
| CPython 3.14 with its bundled libraries (OpenSSL, SQLite, libffi and others; shipped with the companion app) | PSF-2.0 and the licences listed there | https://docs.python.org/3.14/license.html |
| Tcl/Tk (the companion's window, shipped with the companion app) | Tcl/Tk licence (BSD style) | https://www.tcl-lang.org/software/tcltk/license.html |
| PyInstaller 6.22.3 bootloader (starts the packaged companion app) | GPL-2.0-or-later with the bootloader exception | `pyinstaller-*.dist-info/COPYING.txt` in the wheel |
| Inno Setup 6 (the Windows setup program) | Inno Setup License | https://jrsoftware.org/files/is/license.txt |
