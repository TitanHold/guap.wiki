# GUI Framework Decision and Comparison

| Dimension | `guap-win32` (`WinSafe`) | `guap-iced` (`Iced 0.14`) |
| --- | --- | --- |
| Target OS | Windows 10/11 & Server Core / Rescue PE | Windows, Linux, macOS |
| GPU Requirement | Zero GPU (`COMCTL32.dll` v6 `SysListView32`) | `wgpu` with automatic `tiny-skia` CPU fallback |
| Memory Footprint | Minimal native Win32 virtual list view | Declarative Elm-architecture data grid |
| Operator Actions | Built-in `ActionCommand` execution & Approval Card sign-off | Unified cross-platform browsing, `GuapQuery` filtering, and 7-format export |
