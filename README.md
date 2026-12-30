<img src="assets/icon.svg" width="72" height="72" alt="Endura icon">

# Endura

Battery health monitor and charge limiter for Deepin 25 (also works on other
Linux desktops). Written in Python 3 with Qt 6 (PyQt6) and the Deepin
chameleon style.

![Endura Dashboard](assets/screenshots/dashboard.png)

## Screenshots

| Charge Control | History |
| --- | --- |
| ![Charge Control](assets/screenshots/charge.png) | ![History](assets/screenshots/history.png) |

| Calibration | Settings |
| --- | --- |
| ![Calibration](assets/screenshots/calibration.png) | ![Settings](assets/screenshots/settings.png) |

![About page](assets/screenshots/about.png)

## Features

- Dashboard with battery health gauge, charge level, power source and state.
- Technical page: manufacturer, model, cycles, voltage, current, temperature,
  capacity, and live charts.
- Charge limit (`charge_control_end_threshold`), written through polkit.
- Sailing Mode (start/end range) when the firmware provides
  `charge_control_start_threshold`.
- Thermal protection: lowers the charge limit when the battery gets hot.
- Guided calibration: charge to 100 %, discharge to 10 %, recharge to 100 %.
- Battery history in SQLite, recorded every 60 s by a background daemon, with
  daily stats, 30-day trends and automatic cleanup.
- Background daemon as a systemd user service: starts with the session,
  restarts on failure, rotates its log and restarts automatically after an
  update.
- About page with the daemon version, its start mode and the log path.
- Themes: light, dark, Coati and Pro. Follows the Deepin portal color scheme
  and accent color.
- Interface in 8 languages: de, en, es, fr, ja, pt, th, zh.

## Requirements

- Python 3.8 or newer
- PyQt6, Qt 6 SVG (`python3-pyqt6`, `python3-pyqt6.qtsvg`)
- Deepin chameleon style (`dde-qt6integration`); Fusion is the fallback
- `pkexec` (polkit) for charge limit changes
- `notify-send` (libnotify) for daemon notifications

## Install

Build the Debian package:

```sh
./build-deb.sh
sudo dpkg -i coati-endura_*.deb
sudo apt install -f
```

Then start Endura from the menu, or run `endura`.

The package installs the systemd user unit
`/usr/lib/systemd/user/endura-daemon.service`. If the daemon is running during
an update, restart it to load the new version:

```sh
systemctl --user restart endura-daemon.service
```

Endura also restarts the daemon alone at the next start if its version does
not match.

## Run from source

Download the source archive (`endura-*.zip`) or clone the repository, then:

```sh
python3 endura.py
```

For debugging, the daemon can be started alone:

```sh
python3 endura-daemon.py
```

## Background daemon

Endura records the battery every 60 s, on a monotonic schedule (no drift).
The daemon runs as a systemd user service (`endura-daemon.service`, unit
shipped in `/usr/lib/systemd/user/`), outside the application: closing Endura
does not stop it, and systemd restarts it if it stops. A user unit in
`~/.config/systemd/user/` is only written when the package unit is missing.
Endura enables the service from Settings (switch "Start automatically with
the session") or from the welcome assistant. An old autostart file
`~/.config/autostart/endura-daemon.desktop` is migrated automatically. Without
systemd, Endura falls back to that autostart file.

The daemon writes its version in `~/.config/endura/daemon.version`. The daemon
log is rotated (512 KB, 2 backups).

Useful commands:

```sh
systemctl --user status endura-daemon.service
systemctl --user restart endura-daemon.service
journalctl --user -u endura-daemon.service
```

## Files

| Path | Content |
| --- | --- |
| `~/.config/endura/config.json` | Settings (theme, language, interval, retention) |
| `~/.config/endura/endura.log` | Application log (512 KB, 2 backups) |
| `~/.local/share/endura/history.db` | Battery history (SQLite) |
| `~/.cache/endura/daemon.log` | Daemon log (512 KB, 2 backups) |
| `~/.config/endura/daemon.pid` | Daemon PID |
| `~/.config/endura/daemon.version` | Version of the running daemon |
| `/usr/lib/systemd/user/endura-daemon.service` | User service that starts the daemon with the session |

## Project layout

- `endura.py` — main window, settings, timers, notifications.
- `endura-daemon.py` — background recorder and charge-limit notifications.
- `modules/` — hardware reading, history, calibration, themes, i18n, Qt widgets.
- `assets/` — sidebar SVG icons shipped with the application.
- `icons/` — application icons.
- `modules/pages/` — one file per page.
- `modules/locales/` — translation dictionaries (JSON).
- `debian/`, `policy/`, `*.sh` — packaging and polkit files.
- `tests/` — unit and daemon integration tests, no display needed.

## Tests

```sh
python3 -m pytest tests -q
python3 check_i18n.py
```

## Charge limit and polkit

Writing charge thresholds needs root. When you click Apply, Endura calls
`pkexec` with `endura-set-thresholds.sh`. The script accepts only a battery name
(`BAT0`, `BAT1`, ...) and values from 0 to 100. It rebuilds the sysfs path
itself, so no other file can be written. It also saves the values in
`/etc/endura/thresholds.conf`.

At startup, Endura never calls `pkexec`. A root helper
(`/opt/endura/endura-apply-thresholds`), started by a udev rule and the
`endura-thresholds.service` systemd service, applies the saved thresholds again
when the firmware resets them.

If the firmware ignores the threshold, the hardware does not support this
control. Endura then reports the value it wrote, not a value the battery
applied.

## Links

- Issues: https://github.com/coatimundiapps/Endura/issues
- Releases: https://github.com/coatimundiapps/Endura/releases
- Website: https://coatimundi.app/

## Credits

© 2026 CoatiMundi — David Tavares
