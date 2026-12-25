# Firmshift

Windows desktop utility for GameSir G7 Pro and GameSir T7 Pro (Tri-Mode) controllers. Manages official GameSir firmware editions, wireless Xbox compatibility, Xbox 360 dongle mode, Controller Studio, and 2.4G re-pairing (`G7Pair`).

This repository hosts official compiled releases and checksums. Source code is maintained privately.

## Download

Latest release: [GitHub Releases (latest)](https://github.com/FirmshiftLabs/Firmshift/releases/latest)

| File | Size | SHA-256 |
| --- | ---: | --- |
| `Firmshift_2.3.0.zip` | 66,408,570 bytes | `99DDBAAAA766F7250382C11A184D757D0587D6022260B9D08777C78F4860018A` |
| `Firmshift_T7Pro_1.1.0.zip` | 53,983,158 bytes | `073D60C1696AF8280EB48CB57B78B214A9CD4BA671C8EE77D700A8668AB3C761` |
| `G7Pair-v0.4.6-Free.zip` | 47,416 bytes | `71BB479AD73696D57359A7752F5EAA942DBB6CEE52CA4F911A1807B374F4BDF8` |

## Payment Status

Card checkout is temporarily offline while we migrate to a new payment provider. All free downloads and free features remain available here.

If you need a paid license right now, USDT payments are accepted through Discord (`karlliyon`). Existing license keys and free PC transfers continue to work normally.

## Included Free ($0)

### Firmshift 2.3.0 (GameSir G7 Pro)
- Official GameSir firmware editions for Wuchang and ZZZ with wireless Xbox support (adapted for newer factory dongle batches)
- Wireless Xbox 360 dongle mode (`v6.19` / `v6.20`) with 48 kHz 3.5mm audio and mic
- Anti-Pause Tournament Lock (`M + R3`)
- 7-minute hardware mod demo (Dock Rainbow RGB, Home Ring battery indicator, LT/RT recoil mix, 50% sniper shift)
- Visual Controller Studio preview (front and back diagram, live 250 Hz tester) and 1 custom 24-bit Dock RGB color
- Bundled `G7Pair 0.4.6 Free` for 2.4G receiver re-pairing on Windows 10/11

### Firmshift T7 Pro 1.1.0 (Tri-Mode)
- Free hardware compatibility check before purchase (blocks wired-only T7 / T7 Pro Floral / T7 Pro W models automatically)
- Free original stock recovery (`V1.24` / `V1.11`)

## Optional Paid Tiers

- **G7 Pro Basic / Plus / Everything:** Full Controller Studio across all buttons including back/extra buttons, multi-button combos, `0m` mic no-sleep, Dock Rainbow RGB, Home Ring battery indicator, shell themes (`1` / `4` / `18`), stock restore (`Plus` and above), live 1% mod sliders, and `.g7pack` backup packs.
- **T7 Pro Tri-Mode Lifetime License:** Unlocks wireless Xbox Series X|S and Xbox One support using the stock 2.4G receiver, optional RetroGreen or White Sugar identity, and 1-click stock restore.

## Quick Setup

1. Use Windows 10 or Windows 11 (64-bit).
2. Extract the entire `.zip` archive to a normal folder such as `C:\Firmshift` (do not run from inside the ZIP).
3. Enable Windows Developer Mode in Windows Settings.
4. Close GameSir Nexus completely before starting `Firmshift.exe` (or `Firmshift_T7Pro.exe`).

Note: GameSir Nexus updates only target factory-shipped special-edition dongles. Firmshift flashes official GameSir firmware with compatibility for standard newer dongle batches.

## SmartScreen and Antivirus Note

Firmshift is an unsigned Windows utility that communicates with local USB and controller driver interfaces, so some heuristic scanners may show false warnings. Release builds are checked with Microsoft Defender before upload. Always verify the `SHA-256` checksum of your downloaded archive against the table above.

## Support

- YouTube: https://www.youtube.com/@Karlliyon1
- Discord: `karlliyon`
