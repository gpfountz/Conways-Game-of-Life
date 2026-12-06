<!-- SPDX-FileCopyrightText: 2026 Greg Pfountz -->
<!-- SPDX-License-Identifier: GPL-3.0-only -->

# Third-party notices

Conway's Game of Life is copyright (C) 2026 Greg Pfountz, GPL-3.0-only.
Other components retain their own copyright notices and license terms.
The complete upstream texts listed below are included locally in this package.
They have not been rewritten or replaced with the project's copyright.

## Runtime components reviewed through December 6, 2026

| Component | Observed version | Terms / attribution |
| --- | --- | --- |
| PySide6 Essentials, Shiboken6 | 6.12.1 | The Qt Company and contributors; package metadata offers LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only. Open-source GPLv3 use is compatible with this project's chosen license; included modules and their dependencies retain separate terms. |
| Qt native frameworks | QtCore reports 6.12.1 | The Qt Company and contributors; module-specific GPL/LGPL terms and third-party licenses apply. The Python package's license field is not an exhaustive license inventory of its native payload. |
| PyObjC Core and Cocoa | 13.1 | MIT; complete original copyright, permission, and warranty notice in `third-party/PyObjC/LICENSE.txt`. The Core upstream license and Cocoa wheel license are byte-identical to the preserved copy. |
| CPython used for review | 3.14.8 | Python Software Foundation and historical contributors; complete upstream license in `third-party/Python/LICENSE`. A release must record the interpreter it actually supplies or requires. |

macOS Cocoa/Foundation and the inspected PyObjC extension's `/usr/lib/libffi.dylib`
are supplied by macOS. No libffi source or library is vendored by this repository;
the PyObjC license's historical reference to `libffi-src` does not establish that
the inspected wheel redistributes a separate libffi library.

This repository does not bundle dependency code in its own application wheel.
The deployment instructions install dependency distributions into a bundle venv;
such a resulting application payload must be reviewed as a whole. Pip and its
vendored dependencies are also present in the existing installed app's venv;
their separate redistribution notices have not been collected here. Development
tools such as pytest, Ruff, and mypy are not part of this runtime notice snapshot.

## Preserved documents and provenance

`SOURCES.json` records original URLs/distribution paths, versions, and SHA-256
digests for every preserved upstream notice and all four reviewed runtime wheels.
Downloaded wheel bytes were verified against exact PyPI release metadata.
Text files in `third-party/` are
byte-for-byte snapshots. They include PySide6's GPLv2/GPLv3/LGPLv3 texts,
Apache-2.0, BSD-3-Clause, Qt GPL exception, and GFDL document, plus the MIT
and Python documents above. Their inclusion does not claim that every
alternative is selected for this program or that documentation licenses apply
to the program's original source.

The Qt 6.12.1 and PyObjC 13.1 notice texts match their previous snapshots
byte for byte.

## Native payload and remaining release work

The reviewed PySide6 Essentials and Shiboken6 wheels have the tag
`cp310-abi3-macosx_14_0_universal2`; representative QtCore, Shiboken, and PyObjC
binaries contain both arm64 and x86_64 slices. Native evidence and representative
checksums are recorded in `SOURCES.json`. The Qt frameworks and plugins declare
a minimum of macOS 14.4, which the deployment check enforces. The PySide6 and
Shiboken binding modules were built with a declared minimum of macOS 26.0
(6.11.3's were 15.0 despite its macOS 13 wheel tag); they load on the macOS
version used for validation, but this repository has not verified them on
macOS 14 or 15. This evidence is narrower than a full source/build
reproducibility audit.

The application depends only on PySide6 Essentials (QtCore, QtGui, and
QtWidgets are imported). The PySide6 meta-package, PySide6 Addons, and the
separate WebEngine and PDF distributions are not installed, so the FFmpeg,
multimedia, and Chromium libraries they carried are no longer part of the
runtime. The Essentials wheel still contains other Qt modules, plugins, and
QML components that the application does not import. Do not infer the shipped
payload from those imports alone.

The Essentials and Shiboken 6.12.1 wheels add CycloneDX and SPDX SBOM documents
under `dist-info/sboms/`. They describe the PySide6 modules and declare Qt's
LGPL-3.0-only/GPL-2.0-only/GPL-3.0-only terms, but they do not list Qt's nested
third-party components or include complete LICENSE, COPYING, or NOTICE texts.
The upstream texts preserved here recover available notices; they do not
reconstruct every bundled Qt image, font, compression, or other third-party
obligation.

Before redistributing a compiled app: inventory the exact shipped Qt modules and
nested libraries; obtain their complete matching copyright/license notices and
required dependency source/build materials; review each component's compatibility;
address pip/interpreter payloads; and provide the required source to recipients.
These tasks remain open. A generic Qt documentation page is not evidence of the
exact 6.12.1 wheel contents.

The older installed bundle's Info.plist reports 1.0.6 while its application package
metadata reports 1.0.12. It was inspected read-only and was not updated. That
bundle is not the artifact verified by this source adoption.

## Dependency refresh on October 26, 2026

Qt was updated from 6.11.1 to 6.11.3, including fixes to event exception handling,
QAction.menu(), and QObject.thread() ownership. PyObjC was updated from 12.2.1
to 12.2.2, which supports building with Xcode 27. The Qt wheel's FFmpeg build
changed from 7.1.3 to 7.1.5, whose upstream changelog includes decoder bounds
and memory-safety fixes; this is not a complete audit of the native payload.

Qt 6.12.0 was deferred: its macOS wheel minimum rises from 13 to 14 and its
dependency closure adds separate WebEngine/PDF distributions. The manifests
retain the 6.11 family with `<6.12`; that family supports Python 3.10–3.14.
Review platform support, the new closure, notices, and GUI behavior before
removing that bound. Python itself is supplied externally, not updated here.

## PyObjC refresh on October 31, 2026

Core and Cocoa were updated together from 12.2.2 to 13.0. The application now
requires Python 3.11–3.14; macOS 13 remains supported. The 13.0 changes to bound
selectors and keyword arguments were reviewed against the application's bundle
metadata calls. The real Foundation calls and Qt integration were exercised
locally; Intel/Python 3.11 wheel resolution was checked without executing it.

Both downloaded CPython 3.14 universal2 wheel hashes match official PyPI release
metadata. `SOURCES.json` records their metadata and updated representative native
evidence. The inspected bridge contains arm64 and x86_64 slices and links to
macOS-supplied Foundation, CoreFoundation, libffi, libSystem, and libobjc. The
upstream Core license and Cocoa wheel license match the preserved MIT text
byte for byte, so the license file and its hash did not change. This focused
review does not close the binary-release inventory tasks above.

## PyObjC refresh on December 6, 2026

Core and Cocoa were updated together from 13.0 to 13.1, the latest stable PyPI
release. Its changes are bug fixes (a CGEventTap callback reference leak and a
module-initialization leak in Swift object support), macOS 27.3 API bindings,
a deprecation warning for an implicit `objc.loadBundle` *scanClasses* default
that this application does not use, and removal of `.dSYM` debug symbols from
binary wheels. The last change reduces the Core wheel's recorded native files
from 146 to 2; the two extension modules are unchanged in name. Python 3.11–3.14
and the universal2 `macosx_10_15` tag are unchanged.

Both CPython 3.14 universal2 wheel hashes match official PyPI release metadata,
and `SOURCES.json` records the new wheels and `_objc` extension hash. The
inspected bridge still contains arm64 and x86_64 slices and links only to
macOS-supplied Foundation, CoreFoundation, libffi, libSystem, and libobjc. The
v13.1 Core `License.txt` and the Cocoa wheel license match the preserved MIT
text byte for byte, so the license file and its hash did not change.

## Qt Essentials refresh on December 6, 2026

The application moved from the full PySide6 6.11.3 package to PySide6
Essentials 6.12.1 with Shiboken6 6.12.1, and its supported platform is now
macOS 14.4 or later. Qt 6.12 drops macOS 13 wheels. The 6.12.0 and 6.12.1
changes reviewed include security hardening (blocking deserialization of
non-trivial classes from QSettings/QDataStream; the application stores only
window geometry bytes), layout double-deletion and parent/child ownership
fixes, and Python 3.15 support. No application code changes were required.

Both wheel hashes match official PyPI release metadata. The seven PySide6
license texts at tag v6.12.1 are byte-identical to the preserved copies. The
FFmpeg notices were removed because no FFmpeg library is installed with
Essentials.

Upstream references:
- https://doc.qt.io/qtforpython-6/release_notes/pyside6_release_notes.html
- https://pyobjc.readthedocs.io/en/latest/changelog.html#version-13-0
- https://pyobjc.readthedocs.io/en/latest/changelog.html#version-13-1
- https://github.com/pyside/pyside-setup/blob/v6.12.1/doc/changelogs/changes-6.12.0
- https://github.com/pyside/pyside-setup/blob/v6.12.1/doc/changelogs/changes-6.12.1
- https://github.com/pyside/pyside-setup/tree/v6.12.1/LICENSES
- https://doc.qt.io/qtforpython-6/licenses.html
- https://doc.qt.io/qt-6/licenses-used-in-qt.html
- https://github.com/ronaldoussoren/pyobjc/tree/v13.1
- https://github.com/python/cpython/tree/v3.14.8
