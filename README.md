# Tesseract for Windows: Unofficial build

Builds Tesseract OCR for Windows (64 bit) from the official source at
https://github.com/tesseract-ocr/tesseract, as a portable folder (no installer): `tesseract.exe`,
the DLLs it needs, the English and orientation models and the licences. Used when the official
project hasn't published a Windows build for a new version yet.

It builds natively on Windows with MSYS2 (UCRT64), the way the project's own MSYS2 check does.
The official installer script (`nsis/build.sh`) can't be used at the moment: it takes its libraries
from MSYS2's "mingw64" package set, which no longer lists them.

Run it from **Actions > Build Tesseract for Windows > Run workflow** and enter the version tag
(for example `5.5.5`). The zip is attached to the run as an artifact. The run's log shows the source
commit, every DLL with the MSYS2 package it came from, and the zip's SHA-256. The last step runs
the built `tesseract.exe` outside MSYS2 to check that nothing is missing.

Tesseract is licensed under the Apache License 2.0.
