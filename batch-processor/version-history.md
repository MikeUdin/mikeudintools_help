# Version history

### v2.0.0

* Completely rewritten from Python to C++ with a new architecture for **Cinema 4D 2023–2027** (Windows x64 and macOS Universal 2: Apple Silicon & Intel).
* Significantly faster UI and queue handling: cached table rendering without disk I/O during redraws, thread-safe background processing, and fixed natural sorting on numeric columns (`Size`, `Spent Time`).
* Separate installers for Windows (`.exe`) and macOS (user-scoped `.pkg`).
* Upgraded native license activation with AES-256 encrypted local storage (existing 1.x customers can use their existing license key and re-activate in v2.0.0).
* Switched presets to a readable JSON format (`.json`) that preserves queued files and all settings, including Import and Export format selections.
* User Script dialogs (`UserScriptDialog`) now open in a dedicated **Script Options...** window with full Python 3 compatibility.
* Added **Collect Assets** and **Skip Missing Assets** options for Cinema 4D project export, plus improved USD and glTF output extension handling.
* Removed the legacy built-in SVG importer in favor of Cinema 4D 2023+'s native SVG/Vector import.

**1.0.7 - Feb 2, 2021**

Version 1.0.7\
New: Import SVG files\
New: New Script Create Animated Sequence\
Fixed: Updated script Merge To Active Document

**1.0.6 - Jan 11, 2021**

**Version 1.0.6.1**\
\*Fixed low resolution of buttons\
\
**Version 1.0.6**\
\*Fixed errors with Non latin path names\
\*Big Sur Issues with licence activations\
\
**Version 1.0.5**\
\*General code reformating\
\
**Version 1.0.4**\
\*New - Fixed issue with exporting formats 'USD' and 'glTF'

**1.0.3 - Sep 25, 2020**

Cinema 4D R23 support

**1.0.2 - Jul 9, 2020**

Enhanced: Licence now valid for all Cinema 4D installations on a user computer

**1.0.1 - Apr 7, 2020**

\*Fix - Files with Extentions with All Caps was not supported

**1.0.0 - Apr 1, 2020**

Initial release
