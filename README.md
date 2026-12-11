# reMarkable Paper Pro Move — Engineering Blueprints

A collection of **human-readable architecture notes and AI-agent-ready engineering blueprints** verified on **reMarkable Paper Pro Move** (`chiappa`, `aarch64`, firmware `3.30.x`).

> **Why blueprints instead of one-click plugins?**
> Device-side XOVI/QML patches and local companion bridges depend on your hardware model, firmware version, OS, LAN IPs, and SSH setup. Each blueprint here documents the verified architecture, real-world gotchas, and sanitized reference snippets so you—or your AI coding agent (Claude Code, Codex, Cursor, Antigravity)—can adapt and build a clean version for your own machine.

---

## Verified Hardware & Software Baseline

- **Device:** reMarkable Paper Pro Move (`imx93-chiappa` / `aarch64`)
- **Firmware:** `3.30.0.108` – `3.30.0.117` (`AutoUpdate=false`)
- **Device Mod Stack:** Developer Mode + Vellum + XOVI + `qt-resource-rebuilder` + firmware-matched `hashtab`
- **Host OS:** macOS (Apple Silicon); Linux/Windows adaptation notes included where applicable

---

## Blueprints

| Blueprint | Status | Summary |
|---|---|---|
| [Bidirectional Clipboard (`Mac ↔ Move`)](./bidirectional-clipboard/README.md) | Ready (verified on `3.30.0.117`) | Send lassoed sketches from Move straight to your computer clipboard (`⌘V` into AI chat), and paste images or plain text from your computer directly into a native Move Notebook—zero cloud round-trip. |

*(Future candidates as they mature: Standalone Move AI text lookup, Wireless 80mm Receipt Printing.)*

---

## Disclaimer

- All blueprints are shared as **engineering documentation and reference architectures**, not supported end-user software.
- Enabling Developer Mode wipes the tablet on first activation; disabling auto-updates and modifying `xochitl` via XOVI are your own responsibility. Always back up important notebooks first.
