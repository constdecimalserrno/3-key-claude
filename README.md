# Archived: Moved to OwO Helper (`OwO-Workshop/owo-hardware`)

`3-key-claude` has been absorbed into **The OwO Line** as **OwO Helper**:

- **New home:** https://github.com/OwO-Workshop/owo-hardware/tree/main/host/helper-macos
- **What changed:** Rebranded to `OwO Helper.app` (`dev.constdecimalserrno.owo-helper`), Apple Silicon (`arm64-apple-macos15`), **OwO Mux**-first Hop (`control.sock`) with iTerm2/Ghostty fallback, agent-agnostic macros (`examples/new-agent-session.sh`), keypad profiles (**OwO Pad 3-key**, **Wooting UwU 6-key**, **Custom Keypad**) with configurable global hotkeys (`~/.config/owo/hotkeys.json`), and automatic non-destructive migration from `~/.config/uwu/` to `~/.config/owo/`.
- **Upgrading:** Run `./host/helper-macos/install.sh` from `OwO-Workshop/owo-hardware`; it automatically retires legacy `3-key Claude.app` / `UwU Helper.app` installs and migrates your existing `~/.config/uwu/actions.json`.
