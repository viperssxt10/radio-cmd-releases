# Radio CMD

Radio CMD is a desktop app for running an amateur radio station from an Apple silicon Mac. The project started as a way to share readings from an Ambient Weather WS-2000 over APRS and grew into a station console for packets, weather, radio audio, and SDR receivers.

[Latest Mac release](https://github.com/viperssxt10/radio-cmd-releases/releases/latest) · [Illustrated user manual (8.6.2)](https://viperssxt10.github.io/radio-cmd-releases/manual.html) · [Homebrew tap](https://github.com/viperssxt10/homebrew-tap) · [Support](https://viperssxt10.github.io/radio-cmd-releases/)

## What you can do

| Area | Features |
| --- | --- |
| **APRS** | Receive and send packets, view stations and messages, and see which iGate reported hearing a transmission. The callsign watchlist supports local RF and APRS-IS, with online, proximity, and movement alerts. |
| **Weather** | View observations and trends from an Ambient Weather station, schedule APRS weather reports, and compare nearby APRS weather stations on the dashboard. |
| **Radio and audio** | Use bundled Dire Wolf with DigiRig, a compatible KISS TNC, or external Dire Wolf for APRS. Monitor receive audio, decode CW and SSTV, and transcribe voice locally. Hamlib supports CAT tuning on compatible radios. |
| **SDR and tracking** | Tune and scan with a compatible SDR, save presets, and view spectrum activity. Supported receivers can also decode ADS-B, ACARS, or AIS, or receive selected weather satellite passes. |
| **Remote dashboard** | View and control the station through its authenticated web dashboard on your LAN or VPN. Radio CMD Mobile can pair with the station on iPhone and iPad. |

## Get started

1. Download the signed Mac ZIP from the [latest release](https://github.com/viperssxt10/radio-cmd-releases/releases/latest), unzip it, and move **Radio CMD.app** to Applications. Homebrew users can install it with `brew install --cask viperssxt10/tap/radio-cmd`.
2. For local APRS reception, connect your radio and interface, choose the connection in **Radio → Connection**, and start **Listen Only**.
3. For internet-based tracking, open **APRS → Watchlist**, add a callsign and SSID, and select **APRS-IS**. Local RF tracking requires a connected receiver.
4. Open **User Manual** in the app for weather station setup, audio and PTT settings, remote access, and receiver configuration.

Hardware needs vary by feature. A DigiRig with a compatible radio or a KISS TNC can handle APRS, and an RTL-SDR can receive supported signals. Some tools have additional macOS or hardware requirements listed in the release notes.

## Mac desktop screenshots

These screenshots show the Mac dashboard from **Radio CMD 8.6.2 (build 898)** with sample station and receiver data.

### Station overview

![Radio CMD for Mac showing incoming APRS packets, local weather, and transmission confirmations](docs/screenshots/mac-overview.jpg)

### APRS watchlist and alert history

Track individual callsigns and SSIDs over local RF, APRS-IS, or both. Set a proximity radius, movement threshold, and cooldown for alerts.

![APRS watchlist with three tracked stations and a history of proximity, movement, and online alerts](docs/screenshots/mac-watchlist.jpg)

### ADS-B aircraft tracking

![ADS-B receiver selection and six sample aircraft over the Chicago area](docs/screenshots/mac-ads-b.jpg)

### AIS vessel tracking

![AIS vessel positions on Lake Michigan with the selected vessel’s course and speed](docs/screenshots/mac-ais.jpg)

### Satellite tracking

![ISS ground track, horizon footprint, polar sky view, elevation, range, and Doppler shift](docs/screenshots/mac-satellites.jpg)

### DigiRig and Dire Wolf setup

![Radio CMD for Mac showing radio profiles, DigiRig connection, audio input and output, and PTT settings](docs/screenshots/mac-digirig.jpg)

### Receive audio and voice

![Radio CMD receive audio monitor with processing profile, noise reduction, and monitor gain](docs/screenshots/mac-audio.jpg)

### Web SDR receiver

![Radio CMD Web SDR view with frequency display and tabs for the receiver, scanner, analyzer, and recordings](docs/screenshots/mac-web-sdr.jpg)

### Digital and HF tools

![Radio CMD HF Tools view with CW and SSTV tabs and controls for WSJT-X, JS8Call, FLdigi, and FLmsg](docs/screenshots/mac-digital.jpg)

## Support and licensing

Use [GitHub Issues](https://github.com/viperssxt10/radio-cmd-releases/issues) for support and feature requests. For a sensitive security issue, [report it privately](https://github.com/viperssxt10/radio-cmd-releases/security/advisories/new).

Radio CMD is free to download and use under the terms attached to each release. Bundled third-party components retain their own licenses. See the release notes for corresponding source, build materials, and acknowledgments.
