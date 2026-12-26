# Scoop Bucket for TabGecko

Official Scoop bucket for **[TabGecko](https://tabgecko.com/go/github-scoop)** on Windows (x64).

## Install

```powershell
scoop bucket add tabgecko https://github.com/Sucukdeluxe/scoop-tabgecko
scoop install tabgecko
```

## Update

```powershell
scoop update tabgecko
```

## Uninstall

```powershell
scoop uninstall tabgecko
```

## Notes

- Extracts the official `TabGecko-Setup-<version>.exe` payload from [Sucukdeluxe/tabgecko-releases](https://github.com/Sucukdeluxe/tabgecko-releases) and verifies the SHA-256 hash against the release checksum.
- Browser kernels (Chromium and Firefox) are downloaded and verified inside TabGecko after launch. In TabGecko v0.7.36 on Windows x64 and macOS (Apple Silicon), Chromium 160.0.8195.45-r1 (Stable) is the default for new Chromium profiles alongside Chromium 161.0.8219.4-r1 (Beta), selectable older builds (159, 158, 156, 146), and Firefox 153.9.0-r22 (ESR). Includes a permanent Free plan (10 profiles, 452 MCP tools with ?toolset=core, no credit card).
- Profile data is stored in `%LOCALAPPDATA%\TabGecko` and is preserved across Scoop updates.

## Links

- Website: https://tabgecko.com/go/github-scoop
- Documentation: https://tabgecko.com/go/github-scoop?to=docs
- Releases & SHA256SUMS: https://github.com/Sucukdeluxe/tabgecko-releases
- MCP Server & Bridge: https://github.com/Sucukdeluxe/tabgecko-mcp
- SDKs & OpenAPI: https://github.com/Sucukdeluxe/tabgecko-sdk
