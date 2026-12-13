# Scoop bucket for Lux

This bucket provides the Lux CLI for Lua and Luau. The package is named
`lux-cli`; its command is `lx`.

```powershell
scoop bucket add scoop-lux https://github.com/Hellfrosted/scoop-lux
scoop install scoop-lux/lux-cli
```

Refresh bucket manifests and update Lux with:

```powershell
scoop update
scoop update lux-cli
```

The GitHub Actions workflow checks the latest Lux release daily and updates the
manifest when a new Windows MSI is available. You can also run it from the
Actions tab.
