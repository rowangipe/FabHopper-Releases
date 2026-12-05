# Qt and PySide6 source code

FabHopper uses Qt and Qt for Python (PySide6 and shiboken6) under the GNU Lesser General Public License version 3 (LGPL-3.0). Each folder here holds the unmodified source code of the versions that FabHopper releases ship, as published by The Qt Company, with a SHA-256 checksum for each archive.

| Folder | Archives | Shipped with |
|---|---|---|
| [6.12.1](6.12.1) | qtbase, qtsvg and qtimageformats 6.12.1, and pyside-setup 6.12.1 (PySide6 and shiboken6) | FabHopper 1.0.0 and 1.0.1 |

The same source is also on The Qt Company's download site: [Qt](https://download.qt.io/official_releases/qt/) and [Qt for Python](https://download.qt.io/official_releases/QtForPython/).

The licence texts (LGPL-3.0 and GPL-3.0) are in the LICENSES.txt file installed with FabHopper. You may replace the Qt and PySide6 libraries in your copy of FabHopper with your own builds of them. FabHopper's licence check never reads those files.

To check a download, compare its checksum with the `.sha256` file beside it. In PowerShell:

```powershell
Get-FileHash .\qtbase-everywhere-src-6.12.1.tar.xz -Algorithm SHA256
```

You can also ask for this source by email at rowan@thegipes.com, for at least three years after the last FabHopper version that ships it.
