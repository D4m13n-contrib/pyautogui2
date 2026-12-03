# PyAutoGUI2 Documentation

Welcome to the official documentation for **PyAutoGUI2** — a modern, cross-platform desktop automation library for Python.

> 📦 New here? Start with the [Installation Guide](get-started/installation.md) or jump straight to the [Quickstart](get-started/quickstart.md).

---

## Get Started

| Document | Description |
|---|---|
| [Installation](get-started/installation.md) | Install PyAutoGUI2 on Windows, MacOS, or Linux |
| [Quickstart](get-started/quickstart.md) | Your first automation script in minutes |
| [Migration from v1](get-started/migration-v1-v2.md) | Upgrading from the original PyAutoGUI, including the flat compatibility API |

---

## Guides

Practical, copy-paste examples for common automation tasks.

| Document | Description |
|---|---|
| [Pointer](guides/pointer.md) | Mouse movement, clicks, drag & drop |
| [Keyboard](guides/keyboard.md) | Typing, hotkeys, key combinations |
| [Screen](guides/screen.md) | Screenshots, image search, pixel reading |
| [Dialogs](guides/dialogs.md) | Alert boxes, prompts, confirmations |
| [Settings](guides/settings.md) | Global configuration (`PAUSE`, `FAILSAFE`, …) |
| [Types](guides/types.md) | `Point`, `Size`, `Box`, `ButtonName` |
| [Tweening](guides/tweening.md) | Easing functions for animated movement |

---

## Internals Reference

Full technical reference for contributors and advanced users. The public API is
documented in the Guides above and in the source docstrings.

| Document | Description |
|---|---|
| [OSAL Internals](internals/osal.md) | OSAL pattern, decorator injection, adding a platform backend |
| [Linux Internals](internals/linux.md) | Dynamic composition of Linux Parts |
| [Keyboard Mapping Internals](internals/keyboard.md) | Layout tables and character-to-key resolution |

---

## Platform Guides

Platform-specific installation details, known limitations, and troubleshooting.

| Document | Description |
|---|---|
| [Platform Support](platforms/index.md) | Feature matrix and platform comparison |
| [Linux](platforms/linux/installation.md) | Linux setup — X11 and Wayland |
| [Windows](platforms/windows/installation.md) | Windows setup |
| [MacOS](platforms/macos/installation.md) | MacOS setup and permissions |

---

## Contributing

Contributions are welcome! Here's how to get started:

| Topic | Description |
|---|---|
| [Contributing Guide](support/contributing.md) | Reporting issues, dev setup, code style, pull requests |
| [OSAL Internals](internals/osal.md) | Architecture overview and adding a new platform backend |
| [Linux Internals](internals/linux.md) | Extending Linux desktop/compositor support |
| [Test Suite](tests/index.md) | Test structure, fixtures, mocks, coverage |

### Quick start

```bash
# Clone and install in dev mode
git clone https://github.com/D4m13n-contrib/pyautogui2.git
cd pyautogui2
pip install -e ".[dev]"

# Local functional run on a real desktop (includes real-system tests)
python3 -m pytest

# CI-equivalent coverage run (excludes real-system tests)
python3 -m pytest -m "not real" --cov --cov-branch

# Lint and type-check
ruff check src/ tests/
mypy src/
```

### Guidelines

- **Tests**: Every new feature or fix must include tests. The CI coverage job runs with `-m "not real"` and enforces 100% branch coverage on the measured source, with the exclusions configured in `pyproject.toml`.
- **Type hints**: All public functions must have type annotations. `mypy src/` must pass; the configuration enables several strict checks but is not `strict = true`.
- **Docstrings**: Follow Google style. Public API methods require complete documentation.
- **Backward compatibility**: The legacy flat API (`pyautogui2.click()`, etc.) must continue to work.
- **Platform-specific code**: Never hardcode platform logic in controllers — use the OSAL abstraction layer.

---

*For bug reports, feature requests, and questions, open an issue on [GitHub](https://github.com/D4m13n-contrib/pyautogui2/issues).*
