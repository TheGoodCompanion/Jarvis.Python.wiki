# Raspberry Pi Setup & Troubleshooting Cheat Sheet

A quick-reference sheet for the Raspberry Pi setup, desktop troubleshooting, VNC, packages, VS Code, webcam streaming, and networking work.

---

## System Information

Check the Raspberry Pi model:

```bash
cat /proc/device-tree/model
```

Check the OS version:

```bash
cat /etc/os-release
```

Check the kernel:

```bash
uname -a
```

Check the installed Python version:

```bash
python3 --version
```

---

# Package Management

Refresh the available package list:

```bash
sudo apt update
```

Fully update the current Raspberry Pi OS release:

```bash
sudo apt full-upgrade
```

Fix partially installed packages:

```bash
sudo dpkg --configure -a
```

Fix broken dependencies:

```bash
sudo apt --fix-broken install
```

Remove packages that are no longer needed:

```bash
sudo apt autoremove --purge
```

Clear downloaded package files:

```bash
sudo apt clean
```

Typical full refresh:

```bash
sudo dpkg --configure -a
sudo apt --fix-broken install
sudo apt update
sudo apt full-upgrade
sudo apt autoremove --purge
sudo reboot
```

Check available upgrades:

```bash
apt list --upgradable
```

---

# Desktop / GUI Troubleshooting

Check which boot target the Pi uses:

```bash
systemctl get-default
```

For a normal desktop installation this should normally be:

```text
graphical.target
```

Check which display manager is configured:

```bash
readlink -f /etc/systemd/system/display-manager.service
```

Check the display manager:

```bash
systemctl status display-manager --no-pager
```

Check LightDM specifically:

```bash
systemctl status lightdm --no-pager
```

Stop the graphical login system:

```bash
sudo systemctl stop display-manager
```

Start it again:

```bash
sudo systemctl start lightdm
```

Restart it:

```bash
sudo systemctl restart display-manager
```

Check LightDM logs:

```bash
journalctl -u lightdm -b --no-pager -n 100
```

Check LightDM's own log:

```bash
sudo cat /var/log/lightdm/lightdm.log
```

Check X server log if present:

```bash
sudo cat /var/log/lightdm/x-0.log
```

See which graphical processes are running:

```bash
ps -ef | grep -E 'lightdm|labwc|wayfire|Xorg|wayland' | grep -v grep
```

---

# Wayland / labwc / Wayfire

Check which desktop sessions LightDM is configured to launch:

```bash
grep -E 'greeter-session|user-session|autologin-session' /etc/lightdm/lightdm.conf
```

Old installations may show:

```text
greeter-session=pi-greeter-wayfire
user-session=LXDE-pi-wayfire
autologin-session=LXDE-pi-wayfire
```

Current Raspberry Pi OS uses `labwc`.

Install labwc:

```bash
sudo apt install labwc
```

Open Raspberry Pi configuration:

```bash
sudo raspi-config
```

Then use:

```text
Advanced Options
→ Wayland
→ labwc
```

Reboot afterwards:

```bash
sudo reboot
```

---

# Disk Space

Check disk usage:

```bash
df -h
```

Especially check that `/` is not close to 100%.

---

# VS Code

Launch VS Code:

```bash
code
```

Launch with verbose logging:

```bash
code --verbose
```

Force X11:

```bash
code --ozone-platform=x11
```

Force native Wayland:

```bash
code --ozone-platform=wayland
```

Disable GPU acceleration for testing:

```bash
code --disable-gpu
```

Check running VS Code processes:

```bash
ps -ef | grep [c]ode
```

Kill all VS Code processes:

```bash
pkill -f code
```

Force-kill them if necessary:

```bash
pkill -9 -f code
```

Remove stale VS Code instance locks:

```bash
rm -f ~/.config/Code/SingletonLock
rm -f ~/.config/Code/SingletonSocket
rm -f ~/.config/Code/SingletonCookie
```

Reinstall the package without deleting user settings:

```bash
sudo apt install --reinstall code
```

Fully uninstall VS Code:

```bash
sudo apt purge code
sudo apt autoremove
```

Remove VS Code settings, caches, and extensions:

```bash
rm -rf ~/.config/Code
rm -rf ~/.cache/Code
rm -rf ~/.vscode
```

Reinstall:

```bash
sudo apt update
sudo apt install code
```

---

# Python

Check system Python:

```bash
python3 --version
```

Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Deactivate it:

```bash
deactivate
```

Install packages into the current Python environment:

```bash
python -m pip install PACKAGE_NAME
```

---

# Webcam / Video4Linux

Install Video4Linux utilities:

```bash
sudo apt install v4l-utils
```

List supported webcam formats, resolutions, and frame rates:

```bash
v4l2-ctl --device=/dev/video0 --list-formats-ext
```

For the current webcam, the useful modes discovered were:

```text
YUYV 800x448 @ 30 fps
YUYV 1280x720 @ 10 fps

MJPG 1280x720 @ 30 fps
MJPG 1920x1080 @ 30 fps
```

MJPEG gives much higher frame rates at higher resolutions because the webcam compresses the frames itself.

---

# uStreamer

Start a basic webcam stream:

```bash
ustreamer \
  --device=/dev/video0 \
  --format=YUYV \
  --resolution=800x448 \
  --desired-fps=30 \
  --host=0.0.0.0 \
  --port=8080
```

The stream is then available at:

```text
http://PI_IP:8080/stream
```

The browser interface is:

```text
http://PI_IP:8080
```

Try native MJPEG passthrough:

```bash
ustreamer \
  --device=/dev/video0 \
  --format=MJPEG \
  --resolution=1280x720 \
  --desired-fps=30 \
  --host=0.0.0.0 \
  --port=8080
```

On the current webcam, native MJPEG produced:

```text
unable to decode APP fields:
Invalid data found when processing input
```

Using YUYV avoids this because uStreamer creates fresh JPEG frames rather than forwarding the webcam's own slightly malformed MJPEG frames.

Check uStreamer version:

```bash
ustreamer --version
```

See all supported options:

```bash
ustreamer --help
```

Check whether TCP_NODELAY is supported:

```bash
ustreamer --help | grep tcp-nodelay
```

If available:

```bash
ustreamer \
  --device=/dev/video0 \
  --format=YUYV \
  --resolution=800x448 \
  --desired-fps=30 \
  --tcp-nodelay \
  --host=0.0.0.0 \
  --port=8080
```

---

# Wi-Fi Diagnostics

Check the Pi's current Wi-Fi connection:

```bash
iw dev wlan0 link
```

Useful fields include:

```text
signal
freq
tx bitrate
```

Frequency roughly indicates:

```text
2412–2472 MHz = 2.4 GHz
5180+ MHz     = 5 GHz
```

Approximate signal strength guide:

```text
-40 to -55 dBm    Excellent
-55 to -65 dBm    Good
-65 to -70 dBm    Weakening
Below -70 dBm     Poor
```

Check Wi-Fi power saving:

```bash
iw dev wlan0 get power_save
```

Temporarily disable Wi-Fi power saving:

```bash
sudo iw dev wlan0 set power_save off
```

For a persistent setting, use:

```bash
sudo raspi-config
```

Then find the WLAN power-save option under Advanced Options.

---

# Network Testing

From the Windows PC, continuously ping the Pi:

```powershell
ping -t PI_IP
```

This is useful for diagnosing stream freezes.

A healthy local network should generally give relatively stable low latency.

Large spikes such as:

```text
2 ms
3 ms
650 ms
2 ms
```

strongly suggest Wi-Fi/network jitter.

For the current camera-stream problem, these latency spikes correlate with OpenCV's:

```python
cap.read()
```

occasionally blocking for hundreds of milliseconds.

Ethernet is the best A/B test to determine whether Wi-Fi is responsible.

---

# SSH / Remote Access

SSH into the Pi by hostname:

```bash
ssh pi@raspberrypi.local
```

Or by IP address:

```bash
ssh pi@192.168.x.x
```

PuTTY can be used from Windows for the same purpose.

---

# Useful Process Commands

Show all processes:

```bash
ps -ef
```

Search for a process:

```bash
ps -ef | grep NAME
```

Avoid showing the `grep` process itself:

```bash
ps -ef | grep [c]ode
```

Kill matching processes:

```bash
pkill -f NAME
```

Force kill:

```bash
pkill -9 -f NAME
```

---

# Reboot / Shutdown

Reboot:

```bash
sudo reboot
```

Shut down:

```bash
sudo shutdown -h now
```

---

# Current Sentry Camera Architecture

The current setup is:

```text
USB Webcam
    ↓
Raspberry Pi
    ↓
uStreamer
    ↓
Wi-Fi / Ethernet
    ↓
Windows PC
    ↓
OpenCV capture thread
    ↓
Latest frame only
    ↓
CUDA YOLO person detection
    ↓
Bounding box / tracking
```

The Raspberry Pi is deliberately doing as little computer vision work as possible.

Its eventual responsibilities can be:

```text
Camera streaming
Servo control
LED control
Speaker/audio control
Receiving commands from the PC
```

The PC handles:

```text
YOLO person detection
Face recognition
Tracking
JARVIS logic
Decision making
```

This prevents the Raspberry Pi from becoming the computer-vision performance bottleneck.
