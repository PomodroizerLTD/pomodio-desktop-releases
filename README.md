# Pomodio Desktop Companion — Official Releases

Official compiled installers for the **Pomodio Focus Companion** desktop app (**Windows** and **Linux**).

Visit **[pomod.io](https://www.pomod.io)** to create or access your Pomodio workspace.

---

## Downloads (Latest Release)

Visit the **[Latest Release](https://github.com/PomodroizerLTD/pomodio-desktop-releases/releases/latest)** page or use the direct links below:

| Platform | Package | Architecture | Notes |
| :--- | :--- | :--- | :--- |
| **Windows** | `.exe` (NSIS Setup) | x64 (Windows 10/11) | Recommended standard installer |
| **Windows** | `.msi` (Windows Installer) | x64 (Windows 10/11) | Enterprise / silent deployment |
| **Linux** | `.AppImage` | x86_64 (Universal) | Works across Ubuntu, Debian, Fedora, Arch, Pop!_OS |
| **Linux** | `.deb` | amd64 | Native Debian / Ubuntu / Mint package |

---

## Installation Instructions

### Windows (`.exe` / `.msi`)

1. Download `Pomodio_1.0.0_x64-setup.exe` (recommended) or `Pomodio_1.0.0_x64_en-US.msi`.
2. Run the installer.
   - *Note:* If Windows Defender SmartScreen displays an *"Unknown publisher"* warning during initial rollout, click **More info** -> **Run anyway**.
3. Launch **Pomodio** from the Start Menu. Sign in with your Pomodio account (or Google OAuth) to sync your active sprints.

### Linux — Universal `.AppImage`

```bash
chmod +x Pomodio_1.0.0_amd64.AppImage
./Pomodio_1.0.0_amd64.AppImage
```

*(Ensure `libwebkit2gtk-4.1` and `libfuse2` are installed on minimal distributions.)*

### Linux — Debian / Ubuntu `.deb`

```bash
sudo apt install ./Pomodio_1.0.0_amd64.deb
```

---

## Verifying Checksums

Every release includes a `SHA256SUMS.txt` manifest. Verify your download before installing:

- **Linux:**
  ```bash
  sha256sum -c --ignore-missing SHA256SUMS.txt
  ```
- **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\Pomodio_1.0.0_x64-setup.exe -Algorithm SHA256
  ```

---

## Support

Need help? Contact us at [pomod.io/contacts/new](https://www.pomod.io/contacts/new).
