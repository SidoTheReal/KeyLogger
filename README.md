# Keylogger Lab (Defensive Research, Python)

A cross-platform **input capture lab** built for **defensive security education**.  
It demonstrates how user-space keylogging works, how window context can be correlated with keystrokes, and what telemetry defenders should expect when this behavior occurs.

> ⚠️ **Ethics & Legal**: This project is for **authorized security research and education only**.  
> Do not run it on systems you do not own or without explicit written permission.

---

## Why this exists

Keyloggers are a long-standing threat used in credential theft, corporate espionage, and incident response investigations.  
As a defender, you’ll make better decisions if you understand:

- where keystrokes can be intercepted (user-space hooks)
- what artifacts are produced (logs, window enumeration)
- what network patterns appear during remote delivery (batched HTTPS POSTs)

This project is designed to be **transparent and testable** rather than stealthy.

---

## What it does

- **Real-time keystroke capture** using event-driven callbacks
- **Active window tracking** (Windows / macOS / Linux), when supported
- **Timestamped event logging**
- **Log rotation** with a configurable size limit (default: 5 MB)
- **Toggle hotkey** (default: `F9`) to pause/resume logging at runtime
- **Optional remote delivery simulation** via configurable webhooks (batched)

---

## Key features

- Clean separation of concerns:
  - `WindowTracker` (platform-specific context)
  - `LogManager` (persistence + rotation)
  - `WebhookDelivery` (optional delivery)
  - `Keylogger` (controller / pipeline)
- Thread-safe file and buffer operations (locks)
- Portable design with platform detection + optional dependencies

---

## Tech stack

- Python (modern features: dataclasses, enums, type hints)
- `pynput` for keyboard event capture  
- `requests` for webhook delivery (optional)
- Platform-specific (optional):
  - Windows: `pywin32`, `psutil`
  - macOS: `pyobjc-framework-Cocoa`
  - Linux: `xdotool` (via subprocess)

---

## Project structure

```text
keylogger/
├── keylogger.py          # Main implementation
├── test_keylogger.py     # Component tests
├── pyproject.toml        # Dependencies / tooling config
├── justfile              # Dev commands (setup/test/lint)
├── .style.yapf           # Code formatting config
├── LICENSE
└── README.md
```
# Installation

## Requirements

- Python 3.x
- `uv` package manager (recommended)
- OS-specific extras if you want window tracking

---

## Setup (Recommended)

```bash
uv sync
```
if you use `just` for convenience:
```bash
just setup
```
## Usage 
Run locally (authorized environments only):
```bash
python keylogger.py
```

### Controls

- Press **F9** to toggle capture on/off
- Press **Ctrl+C** to stop

### Logs Location 
Logs are written to :
```bash
~/.keylogger_logs/
```

## Example Output 

Keylogger Started

```bash
Log Directory: /home/user/.keylogger_logs
Current Log: keylog_20250131_143022.txt
Toggle Key: F9
Webhook: Disabled

[*] Press F9 to start/stop logging
[*] Press CTRL+C to exit
```


### Example Log Lines
```bash
[2025-01-31 14:30:22] [Chrome - Gmail] p
[2025-01-31 14:30:22] [Chrome - Gmail] a
[2025-01-31 14:30:23] [Chrome - Gmail] [ENTER]
```

## Common Issues
ImportError: No module named `pynput`

Install dependencies via:
```bash
uv sync
```
(or `just setup` if using `just`)

### Linux window tracking returns `None`

Install `xdotool`:

```bash
sudo apt-get install xdotool
```

Keystroke capture still works without window tracking.

### Webhook delivery timeouts

Webhook delivery is optional. If enabled, ensure the endpoint is reachable and accepts POST requests. Local logging continues regardless.

* * * * *

Defensive learning notes
------------------------

This lab is useful for building intuition around:

-   **EDR detections** for keyboard hook behavior and window enumeration

-   **Host artifacts** (unexpected log directories/files)

-   **Network indicators** (periodic outbound HTTPS POSTs when delivery is enabled)

* * * * *

Future improvements
-------------------

-   Add support for comma-separated port / key filters (safe filtering use-cases)

-   Structured output formats (JSON/CSV) for defensive analysis

-   Better configuration loading (file-based config)

-   Expand test coverage for platform-specific behavior
