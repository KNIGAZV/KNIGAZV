Hi, I'm Denis.

I like networks, servers and routers. AI is my coding tool — I decide what to
build, and test and debug everything on real hardware and real users.

## TripleX

https://triplexit.ru/

Network service I co-founded with [@Kwaliteit](https://github.com/Kwaliteit).
Managed through a Telegram bot, has real paying users. Payments in the bot,
servers in several countries with automatic failover, monitoring with alerts.
I set it up and keep it running, including dealing with incidents and user support.

## OpenWrt on TP-Link EX220 v1 (NAND)

Ported OpenWrt to the EX220 that MTS (Russian ISP) gives to customers.
It looks like the normal EX220 but has 128 MB parallel NAND instead of SPI
flash, so the existing images don't boot on it. I connected to it over UART,
dumped the flash, flashed a lot of test builds and went through review with
the OpenWrt maintainers. The hardest part was the Wi-Fi calibration: it was a
compressed file inside a JFFS2 partition. Without it the signal was -82 dBm,
with it -44.

Merged in October 2026: https://github.com/openwrt/openwrt/pull/24831

Full story in Russian: https://habr.com/ru/articles/1087394/

If you have this router (Ver:1.30 on the label), forum thread:
https://forum.openwrt.org/t/tp-link-ex220-v1-mts-128-mb-parallel-nand-testers-wanted/253586

## quorum-edge-sensors

https://github.com/KNIGAZV/quorum-edge-sensors

Distributed quorum network monitoring built to avoid false alarms from a single
ISP glitch or carrier throttling. It combines a zero-dependency Python hub with
SQLite storage and a Prometheus `/metrics` endpoint, a non-root multi-arch
Docker agent for wired ISPs, and a rooted Android cellular sensor pinned to
mobile data via Linux UID policy routing.

## Other upstream contributions

- [XTLS/Xray-core#7775](https://github.com/XTLS/Xray-core/pull/7775) — fixed a panic on SOCKS5 `UDP ASSOCIATE` when `settings.ip` is `""`, merged December 2026.

## VoyagerRDP

https://github.com/KNIGAZV/VoyagerRDP

Enhanced KRdp fork for KDE Plasma 6 Wayland adding multi-monitor NVENC
encoding, a phone virtual display, PipeWire RDPSND audio, and native
`/dev/uinput` input handling.

## Contact

Open to work — IT support, networks/infrastructure, or AI-assisted automation.
Telegram: [@Telega47](https://t.me/Telega47) · Email: denistyt0102@gmail.com
