# tui-meshcore

![TUI Meshcore](tui-meshcore-screenshot.png)

A terminal-based chat client for **meshcore** LoRa mesh networks, built with [Textual](https://textual.textualize.io/) and [pyMC_core](https://github.com/meshcore/pyMC_core).

## Features

- **Onboarding wizard** — first-run setup for node name, hardware, and region
- **Channel messaging** — public and private (PSK) channels
- **Direct messages** — encrypted DMs to specific nodes
- **Persistent history** — SQLite-backed message and contact storage
- **Hardware presets** — uConsole AIOv2, Waveshare HAT, Mock Radio
- **15 regional presets** — EU, US/CA, AU, NZ, and more

## Quick Start

```bash
# Install (UI only — uses the Mock Radio)
pip install -e .

# Install with real SX1262 radio support (pulls pymc_core[hardware]:
# python-periphery, spidev, pyserial)
pip install -e '.[radio]'

# Run
tui-meshcore

# or
python -m tui_meshcore.app

# sometimes you have to specify python3
python3 -m tui_meshcore.app
```

On first launch the onboarding wizard will guide you through setup. Configuration is stored in `~/.config/tui-meshcore/`.

## Keybindings

| Key | Action |
|---|---|
| `Ctrl+Q` | Quit |
| `Ctrl+J` | Join channel |
| `Ctrl+L` | Leave channel |
| `Ctrl+A` | Send advert |
| `Enter` | Send message |

## Configuration

Stored at `~/.config/tui-meshcore/config.yaml`. Example:

```yaml
node:
  name: my-node
hardware_preset: uConsole AIOv2
region_preset: EU/UK (Narrow)
radio:
  frequency: 869618000
  bandwidth: 62500
  spreading_factor: 8
  coding_rate: 8
  tx_power: 22
  preamble_length: 17
  sync_word: 13380
  crc_enabled: true
  implicit_header: false
sx1262:
  bus_id: 1
  cs_id: 0
  busy_pin: 24
  reset_pin: 25
  irq_pin: 26
  cs_pin: -1
  txen_pin: -1
  rxen_pin: -1
  use_dio3_tcxo: true
  use_dio2_rf: true
channels:
  - name: Public
```

## Troubleshooting

- **"python-periphery library is required for GPIO management"** — install the
  radio extras (`pip install -e '.[radio]'`). If you use a distro-packaged
  `python3-periphery`, make sure it is visible to the same Python/venv that
  runs `tui-meshcore`.
- Logs are written to `~/.config/tui-meshcore/tui-meshcore.log`.

## License

GPLv3
