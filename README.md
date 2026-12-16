# Tesseract for Windows: own build

Builds the Tesseract OCR installer for Windows (64 bit) from the official source at
https://github.com/tesseract-ocr/tesseract, using that project's own build script
(`nsis/build.sh`), unchanged. Used when the official project hasn't published a Windows
installer for a new version yet.

Run it from **Actions > Build Tesseract for Windows > Run workflow** and enter the version tag
(for example `5.5.5`). The installer is attached to the run as an artifact, and the run's log
shows the source commit and the installer's SHA-256.

Tesseract is licensed under the Apache License 2.0.
