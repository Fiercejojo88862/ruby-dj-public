# Dependencies

Nothing is downloaded automatically. Install system packages yourself, then run
setup for the parts you want.

## Ruby DJ Qt app

### Runtime

- Qt 6 base and Qt 6 Declarative (Qt Quick, Qt Quick Controls, Qt Quick Layouts)
- A running `dj-cara.service`, or another DJ Ruby daemon listening on loopback
  `127.0.0.1:8765`
- A desktop icon theme and `update-desktop-database` / `gtk-update-icon-cache`
  only if you want launcher caches refreshed (optional)

### Build

- C++17 compiler
- `qmake6`
- `make`
- Qt 6 development headers

On Arch Linux:

```sh
sudo pacman -S base-devel qt6-base qt6-declarative
cd ruby-dj-app
bin/install-local       # user-local app + launcher
# or: bin/install       # Arch package via makepkg -fsi
```

The `ruby-dj-app/pkgbuild/PKGBUILD` package currently packages **only the Qt
app**, not the `dj-cara` daemon. Its package dependencies are `qt6-base` and
`qt6-declarative`; its build dependencies are `base-devel`, `qt6-base`, and
`qt6-declarative`.

## Full DJ Ruby daemon

The repository `setup.sh` checks for, but never installs, system packages.

### Required for the core daemon

- Python 3 with `venv`
- `playerctl`
- `ffmpeg` and `ffprobe`
- `pactl`
- `pw-play`
- PipeWire + WirePlumber, with `pw-record` needed for Automix
- `libpulse` tools (`pactl`) and PipeWire Pulse sockets
- A working Piper CLI
- A Piper voice `.onnx` model and matching `.onnx.json`, for example in
  `~/.local/share/piper/`, or `PIPER_MODEL` in `.env`
- An MPRIS-capable player. The supplied userscript + Firefox + Apple Music
  bridge is the tested browser path. Apple Music itself and browser permissions
  are external requirements; DRM streams cannot be recorded or mixed.

Python packages in `requirements.txt` are installed into `.venv` by `setup.sh`:

```text
aiohttp>=3.9,<4
python-dotenv>=1.0,<2
```

### Required only for named features

- `cava` — live spectrum visualizer
- `easyeffects` — transition presets / default preset restoration
- `notify-send` — desktop notifications
- `nmcli` — network-connected status
- `omarchy-weather-status` — weather details; local time still works without it
- Ollama + a pulled chat model — optional LLM-written lines; pre-written fallback
  lines work without it. No model or voice is downloaded automatically.
- `pipx` or another Piper installer — only if you need to install Piper yourself

On Arch Linux, typical package names include `python`, `playerctl`, `ffmpeg`,
`pipewire`, `pipewire-pulse`, `wireplumber`, `libpulse`, `cava`, `easyeffects`,
and `libnotify`. Piper and its voice model must be installed/provided separately;
Ollama and Apple Music/Firefox are separate optional requirements.

## Sanitized release artifacts

No personal data, account names, machine-specific checkout paths, API keys,
tokens, `.env` files, playback history, generated audio, or user-provided media
are required. Configure per-machine values in a local `.env`, `controls.json`, or
systemd user overrides; do not commit those files.
