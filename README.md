# POSTURE FIT desktop starter

This is an initial Electron desktop prototype. It is **not yet verified with your ESP32 or three MPU-6050 sensors**. The sample BLE service UUID and JSON keys (`s1`, `s2`) are placeholders.

## Build using a browser-based cloud workspace (phone-friendly)
1. Upload this folder/project ZIP to a GitHub repository.
2. Open the repo in GitHub Codespaces (a cloud computer; requires account/availability).
3. In its terminal run `npm install`, then `npm start` if the workspace supports a graphical desktop. The app window may not be visible in Codespaces; use the build step instead.
4. To produce a Windows portable `.exe`, run `npm install` then `npm run build-win` in a Windows build environment. This starter's BLE behavior must be tested in Windows/Electron.

## BLE notes
- The prototype prompts for a BLE device and automatically selects the first discovered device; a proper device chooser is a later improvement.
- BLE characteristics, UUIDs, and payload format must be coordinated with the ESP32 firmware.
- Scores are demonstration calculations, not medical assessments.
