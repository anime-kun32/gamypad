 <div align="center">

# Gamypad

**Turn your Android phone into a wireless gamepad for Linux.**

Gamypad emulates an Xbox 360 controller via the Linux `uinput` subsystem — no drivers, no complicated configuration. Just scan, connect, and play.

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![Linux](https://img.shields.io/badge/Linux-x86__64%20%7C%20ARM64-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://kernel.org)
[![Android](https://img.shields.io/badge/Android-8.0+-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)](LICENSE)

> **Beta** — APK and Linux binaries available on the [Releases](https://github.com/abhijeetsagr-g/gamypad/releases) page.

</div>

---

## Screenshots

### Linux App

| Server Idle | QR Code |
|-------------|---------|
| ![idle](screenshots/linux_idle.png) | ![qr](screenshots/linux_qr.png) |

### Android App

| Home | Controller |
|------|------------|
| ![home](screenshots/android_home.png) | ![controller](screenshots/android_controller.png) |

---

## ✨ What It Is

Gamypad is two pieces of software that work together:

- **Linux app** — runs a small UDP server on your PC and speaks directly to the kernel's `uinput` interface, so games see your phone as a real Xbox 360 controller.
- **Android app** — connects to that server over your local network and streams button presses, joystick, and trigger inputs in real time.

Both devices must be connected to the **same local network**. A regular Wi-Fi network is sufficient; a phone hotspot is not required.

### Features

- Full Xbox 360 controller: A/B/X/Y, LB/RB, LT/RT, Start, Back, Guide, LS, RS
- Dual analog sticks with deadzone tuning and D-Pad
- Automatic pairing via QR code scan (manual IP entry also works)
- Resize and reposition every pad element with the built-in layout editor
- Optional haptic feedback and digital-trigger mode
- Realtime rumble *(experimental)* — when a game rumbles the virtual pad, your phone vibrates. Off by default; turn it on in the Android app's settings
- Connection watchdog — detects disconnects on both ends automatically

---

## Requirements

| | Requirement |
|---|---|
| Linux | x86_64 or ARM64 with `uinput` support, GTK 3 |
| Android | 8.0 (API 26) or newer |
| Network | Both devices connected to the same local network |

---

## Installation

Download the appropriate release from the [Releases](https://github.com/abhijeetsagr-g/gamypad/releases) page.

### Linux

Linux releases are available in multiple formats.

#### TAR.GZ (recommended)

The TAR.GZ archive includes the application bundle, `install.sh`, and `uninstall.sh`.

1. Download the archive matching your architecture:
   - `x86_64` for Intel/AMD 64-bit systems.
   - `arm64` for ARM 64-bit systems.

2. Extract the archive:

   ```bash
   mkdir gamypad-release
   tar -xzf Gamypad-*-linux-*.tar.gz -C gamypad-release
   cd gamypad-release
   ```

3. Run the installer:

   ```bash
   chmod +x install.sh
   ./install.sh
   ```

The installer configures `uinput` permissions, installs Gamypad to `/opt/gamypad`, and creates a desktop entry.

Launch Gamypad from your application menu or run:

```bash
gamypad
```

#### Debian / Ubuntu (.deb)

```bash
sudo apt install ./Gamypad-*-linux-*.deb
```

You must configure `uinput` permissions separately. See [Manual uinput setup](#manual-uinput-setup).

#### Arch Linux (.pkg.tar.zst)

```bash
sudo pacman -U Gamypad-*-linux-*.pkg.tar.zst
```

You must configure `uinput` permissions separately. See [Manual uinput setup](#manual-uinput-setup).

#### AppImage

```bash
chmod +x Gamypad-*.AppImage
./Gamypad-*.AppImage
```

You must configure `uinput` permissions separately. See [Manual uinput setup](#manual-uinput-setup).

### Android

Download the APK from the [Releases](https://github.com/abhijeetsagr-g/gamypad/releases) page and install it.

You may need to allow "install from unknown sources" for your browser or file manager.

---

## Manual uinput setup

The Linux application needs permission to access `/dev/uinput` to create a virtual gamepad.

If you installed using the TAR.GZ installer, this setup is already handled for you.

For AppImage, DEB, and Arch package installations, configure it manually.

### 1. Load the uinput module

```bash
sudo modprobe uinput
```

To load it automatically at boot:

```bash
echo uinput | sudo tee /etc/modules-load.d/uinput.conf
```

### 2. Create the uinput group

```bash
getent group uinput || sudo groupadd uinput
```

### 3. Add your user to the group

```bash
sudo usermod -aG uinput "$USER"
```

### 4. Configure device permissions

Create a udev rule:

```bash
sudo tee /etc/udev/rules.d/99-uinput.rules <<'EOF'
KERNEL=="uinput", SUBSYSTEM=="misc", GROUP="uinput", MODE="0660", TAG+="uaccess"
EOF
```

Reload the rules:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Apply permissions to the current device:

```bash
sudo chown root:uinput /dev/uinput
sudo chmod 0660 /dev/uinput
```

### 5. Verify setup

```bash
ls -l /dev/uinput
lsmod | grep uinput
id
```

You should see `/dev/uinput` owned by the `uinput` group, with group read/write permissions.

**Important:** Log out and back in after adding yourself to the `uinput` group so your session picks up the new group membership.

---

## Usage

### First-time setup

1. Connect your Linux PC and Android phone to the same local network.
2. Make sure the network allows devices to communicate with each other.

**That's it.** No hotspot configuration is necessary.

### Every session

1. Open **Gamypad** on your PC and click **Start Server** — a QR code with the connection address appears.
2. Open the **Gamypad** app on your phone and tap the **scan** button.
3. Point the camera at the QR code — the address fills in automatically. (Or type the address shown on the PC manually.)
4. Tap **Connect**. The status badge turns green when paired.
5. Tap **GAMEPAD** to open the controller, then play!

When you're done, hit the stop button on the PC or exit the controller — the connection closes on both ends automatically.

### Network troubleshooting

If your phone cannot connect to your PC:

- Check that both devices are connected to the same local network.
- Check that your firewall allows the required UDP traffic.
- Check whether your router has AP isolation or client isolation enabled.
- Verify that the IP address and port displayed by the Linux application are correct.

A phone hotspot is an **optional alternative for troubleshooting** if your normal Wi-Fi network prevents devices from communicating. It is not required for normal operation.

---

## Uninstall

### TAR.GZ installation

Run the included uninstall script from the extracted release directory:

```bash
chmod +x uninstall.sh
sudo ./uninstall.sh
```

### Debian / Ubuntu

```bash
sudo apt remove gamypad
```

### Arch Linux

```bash
sudo pacman -R gamypad
```

### AppImage

Delete the downloaded AppImage file.

### Manual uinput cleanup

If you configured `uinput` manually and no longer need the configuration, remove the rule and module-loading file:

```bash
sudo rm -f /etc/udev/rules.d/99-uinput.rules
sudo rm -f /etc/modules-load.d/uinput.conf
sudo udevadm control --reload-rules
sudo udevadm trigger
```

If you added your account to the `uinput` group solely for Gamypad, you can remove it:

```bash
sudo gpasswd -d "$USER" uinput
```

Log out and back in for group changes to take effect.

---

## License

MIT

---

<div align="center">

Made with ❤️ and Flutter &nbsp;·&nbsp; [GitHub](https://github.com/abhijeetsagr-g/gamypad)

</div>
