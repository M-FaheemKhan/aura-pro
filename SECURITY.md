# Security Policy & Binary Verification

## Official Distribution Channels

Only install **Aura Pro** from these verified sources:

1. **Microsoft Store (Signed MSIX Container):** `https://apps.microsoft.com/detail/9N6H28S1TZHR` (`M.FaheemKhan.AuraPro`)
2. **Official Website:** `https://www.auraproapp.com`
3. **Official GitHub Releases:** `https://github.com/M-FaheemKhan/aura-pro/releases`

Never download repacked or mirrored copies of Aura Pro from unofficial third-party file mirrors.

## Verifying Standalone `.exe` Checksums (SHA-256)

Every standalone release (`AuraPro-Setup.exe` and `AuraPro-Portable.exe`) published on GitHub Releases includes official SHA-256 hashes. To verify a downloaded executable in Windows PowerShell:

```powershell
Get-FileHash .\AuraPro-Setup.exe -Algorithm SHA256
```

Compare the output hash against the checksum listed on the corresponding GitHub Release page.

## Security & Privacy Architecture

- **Zero Telemetry & Local-First Storage:** Hardware readings, running process lists, and custom wallpapers never leave your PC.
- **Zero Kernel Drivers by Default:** Standard mode uses native Windows user-mode performance counters (`typeperf`, `netstat`, `nvidia-smi`, and OS APIs) without installing persistent kernel drivers or injecting DLLs into games.
- **Strict External URL Allowlist:** Electron renderer processes run with `contextIsolation: true` and `nodeIntegration: false`, and external browser links are restricted to an explicit HTTPS domain allowlist.

## Reporting a Vulnerability

If you discover a security issue in Aura Pro or `auraproapp.com`, please report it privately to **support@auraproapp.com** with reproduction steps so we can investigate and ship a fix promptly.
