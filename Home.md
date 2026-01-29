This document explains how to install and run the EDCoPTER desktop application and the most common user tasks.

Installation (Windows)

- Download the latest installer (EXE) from your project's Releases page.
- Run the installer and follow the prompts (default install path recommended).
- If prompted by Windows Defender / SmartScreen, choose "More info" → "Run anyway" if you trust this build.

Firewall & Permissions

- On first run the app may need firewall access HTTP (PORT NUMBER).
- On Windows run as Administrator to add rules.

First Run

- Launch EDCoPTER from Start Menu (or run the installed `edcopter.exe`).
- In the Server Controller window:
  - Choose the network adapter to bind to.
  - Enter the IP address where the Python EDCoPilot is running (use `127.0.0.1` if on same machine).
  - Click Save, then Open EDCoPTER in Browser to open the UI.

Headless / Server Mode

- The packaged app supports a headless mode for server-only use:
  - `edcopter --headless --port 4500`
  - Access the UI at `http://localhost:4500` or `http://<your-ip>:4500` from the network.

Auto-update

- When enabled, EDCoPTER can check for updates using the configured publish provider (GitHub Releases).
- Updates are handled by the app and shown in the UI when available.

Troubleshooting (common)

- WebSocket connection fails: verify that EDCoPilot process is running.
- UI not loading:
  - confirm the `edcopter/` folder exists and contains `index.html`.
  - check firewall rules.
- Installer won't run: ensure antivirus or SmartScreen isn't blocking the binary.

Privacy & Data

- Local configuration and logs are stored in `%USERPROFILE%\.edcopter\` (Windows). No telemetry is sent by default.