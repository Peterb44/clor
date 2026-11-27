# Colors10 AMD Gaming Build

This repository contains a Windows build workflow for Colors10.

## Build it
1. Upload `Colors10_AMD_Gaming.zip` to the repository root (the ZIP must contain `Colors10.cs`).
2. Commit the upload to `main`. GitHub Actions starts automatically.
3. Open **Actions → Build Colors10** and download the `Colors10-AMD-Windows` artifact when the run succeeds.

You can also start the workflow manually from the Actions tab after the ZIP is present.

## Validation limits
The workflow compiles the Windows Forms executable and checks that it has a Windows PE header. This is a build/smoke test, not a live AMD hardware test. ADL availability and actual Fullscreen/Borderless game behavior still require an AMD Radeon PC with a supported driver and display. Colors10 does not inject into games or poll every second.
