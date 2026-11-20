# VOID-WiFi USB Dongle — Build Plan

Target: ESP32-S3 N16R8 (16 MB flash, 8 MB PSRAM).

Base project: https://github.com/AntwerpDesignsIonity/Wifi_Dongle_ESP
Upstream branch: `Root-Main`.

## Goal
Build a USB network adapter firmware for the ESP32-S3 using TinyUSB CDC-ECM/RNDIS, Wi-Fi 2.4 GHz station mode, DHCP on the USB-side subnet, and lwIP NAPT between the USB and Wi-Fi interfaces.

## Important compatibility notes
- The upstream README documents Linux CDC-ECM (`cdc_ether`) and Windows RNDIS. It does not guarantee Android USB-host support on every device/kernel.
- Android RNDIS host support must be tested with the phone as USB host.
- The firmware is a USB Ethernet/NAT dongle, not a conventional USB Wi-Fi radio. Android will see a USB Ethernet interface, not a native Wi-Fi PHY; monitor mode and injection are not provided.
- The upstream project has a GitHub Actions workflow at `.github/workflows/build.yml` that builds firmware for `esp32s3` with ESP-IDF v5.2.2 and uploads `firmware/build/*.bin`, `*.elf`, and `flasher_args.json` as `firmware-bin` artifact.

## Upstream documented defaults
- USB-side ESP32 IP: `192.168.7.1`
- Host-side expected IP: `192.168.7.2`
- Setup AP SSID: `ESP32-WiFi-Dongle`
- Setup AP password: `configure123`
- USB data pins: GPIO19 D− and GPIO20 D+
- BOOT/download mode: GPIO0 low during reset/connection

## Initial test procedure
1. Build using the existing upstream GitHub Actions workflow.
2. Download the `firmware-bin` artifact from the successful Actions run.
3. Inspect `flasher_args.json` and flash the exact generated offsets with esptool; do not guess offsets or flash only an app image without its matching bootloader/partition table.
4. Connect ESP32-S3 to Android using its native USB-OTG port and a data-capable OTG cable.
5. Check Android `dmesg`, `ip link`, and `ip addr` for an enumerated USB Ethernet interface.
6. Verify DHCP, reachability to `192.168.7.1`, and NAT before changing NetProxy DNS settings.

## VOID-DNS integration (later phase)
Only after USB networking works, add a DNS forwarder/filter to the firmware and test UDP/TCP DNS on the USB interface. Then point NetProxy's DNS resolver to `192.168.7.1` only after confirming the phone can route to that address.

## Safety
The firmware changes network routing on the phone while connected. Keep a recovery path to disconnect OTG and restore the phone's normal network settings.