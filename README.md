# Quietcast downloads

Quietcast is a small Windows tray app that removes background noise from your microphone and sends the cleaned voice to VB-Cable, so Discord, games and OBS can use it.

This repository only holds the program for download and its update file. The source code is kept elsewhere.

## Install

1. Install VB-Cable first from the official site, https://vb-audio.com/Cable/ (needs admin rights and a restart). Quietcast tells you if it is missing.
2. Download `quietcast.exe` from this repository and double-click it. Click Yes to install it for your Windows user (no admin rights needed).
3. In Discord or your game, choose `CABLE Output (VB-Audio Virtual Cable)` as the microphone.

Quietcast checks this repository once a day and asks before it updates. Remove it any time from Settings > Apps.

## Files

- `quietcast.exe`: the program.
- `latest.txt`: version and SHA-256 checksum. Quietcast refuses an update whose checksum does not match.
- `THIRD-PARTY-LICENSES.txt`: licenses of the model and libraries inside the exe.

## License

Quietcast is MIT OR Apache-2.0. The noise removal model is DPDFNet-2 by Ceva (Apache-2.0). See `THIRD-PARTY-LICENSES.txt`.
