# Syed POS — Official Releases & Checksums

Official desktop installer distribution hub, release changelog, and cryptographic **SHA-256** verification files for **Syed POS** by [Syed Stack](https://syedstack.com).

> **Note:** This public repository distributes verified desktop installers and release notes only. Syed POS is commercial proprietary software; application source code is maintained privately.

---

## Official Links

- **Website:** https://pos.syedstack.com
- **Direct Download Page (Windows & Linux):** https://pos.syedstack.com/en/download
- **30-Day Free Trial (No Credit Card Required):** https://pos.syedstack.com/en/signup
- **Pricing & Regional Plans (PKR · SAR · AED · USD):** https://pos.syedstack.com/en/pricing
- **All Public Releases & Changelog:** https://github.com/zuhairahmadd64/syed-pos-releases/releases

---

## Release Artifacts

Every official release publishes universal installers for Windows and Linux alongside a `SHA256SUMS.txt` checksum manifest:

| Platform                 | File                                       | Direct Always-Latest Link                                                    |
| ------------------------ | ------------------------------------------ | ---------------------------------------------------------------------------- |
| Windows 10 / 11 (64-bit) | `syed-pos-universal-setup.exe`             | https://pos.syedstack.com/downloads/syed-pos-universal-setup.exe             |
| Linux Universal AppImage | `syed-pos-universal-linux-x86_64.AppImage` | https://pos.syedstack.com/downloads/syed-pos-universal-linux-x86_64.AppImage |
| Ubuntu / Debian Package  | `syed-pos-universal-linux-amd64.deb`       | https://pos.syedstack.com/downloads/syed-pos-universal-linux-amd64.deb       |
| SHA-256 Checksums        | `SHA256SUMS.txt`                           | https://pos.syedstack.com/downloads/SHA256SUMS.txt                           |

---

## Verify Installer Integrity (SHA-256)

### Windows (PowerShell)

```powershell
Get-FileHash .\syed-pos-universal-setup.exe -Algorithm SHA256
```

Compare the output hash with the corresponding line in `SHA256SUMS.txt`.

### Linux (Terminal)

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

## Support & Commercial Contact

- **Email:** support@syedstack.com
- **WhatsApp Support:** +92 337 9690313 (https://wa.me/923379690313)
- **Contact Page:** https://pos.syedstack.com/en/contact
- **Publisher:** Syed Stack — Toba Tek Singh, Punjab, Pakistan
