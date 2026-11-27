# Colors10 AMD Gaming Build

This repository builds the Colors10 Windows Forms application on GitHub Actions.

## Build
- Push to `main` or run **Actions → Build Colors10 → Run workflow**.
- The workflow decodes `Colors10_AMD_Gaming.zip.b64`, compiles `Colors10.cs` using the Windows .NET Framework C# compiler, and uploads `Colors10.exe` as an artifact.
- The build verifies that the EXE exists and has a Windows PE (MZ) header.

## Important
A successful compile is not a hardware test. AMD ADL availability and in-game behavior (exclusive fullscreen / borderless) still require testing on a PC with a compatible AMD Radeon driver and display. The app does not inject code into games and does not poll every second.
