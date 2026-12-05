# gtty user manual

gtty is an amateur radio RTTY terminal for the Linux and macOS desktop. It decodes Baudot RTTY from a sound card with several demodulators running in parallel, shows the band on a waterfall and an XY tuning scope, transmits by AFSK audio or true FSK keying, does PSK31, PSK63, Olivia and Contestia besides, controls the transceiver through Hamlib, keeps a logbook, and talks to GridTracker and to loggers that know how to drive fldigi.

![gtty in dark mode decoding a 20 m RTTY band](https://raw.githubusercontent.com/gjyoung1974/GTTY/main/docs/screenshot.png)

## Where to start

| If you want to… | Read |
|---|---|
| Install a package or build from source | [Installation](Installation) |
| Get decoding and make a first QSO | [Quick start](Quick-start) |
| Know what every control does | [The main window](The-main-window) |
| Tune signals and understand AFC, ATC, Rev and Net | [Tuning](Tuning) |
| Understand the decoder engines and the Skimmer | [Decoders](Decoders) |
| Set up AFSK, FSK or CAT keying | [Transmitting](Transmitting) |
| Connect a rig | [Rig control](Rig-control) |
| Log QSOs, use Super Check Partial and callbooks | [Logging](Logging) |
| Edit the F-key messages | [Macros](Macros) |
| Keep separate setups for contests, rigs or portable | [Configurations](Configurations) |
| Use DX cluster spots | [DX cluster band map](DX-cluster-band-map) |
| Connect GridTracker, CQRLOG, TLF and friends | [Integrations](Integrations) |
| Contest with the TLF logger | [Using gtty with TLF](Integrations#using-gtty-with-tlf) |
| Decode recordings or test from a terminal | [gtty-cli](gtty-cli) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Look up a shortcut, a file path or a default | [Reference](Reference) |

## Why gtty exists

The Windows programs RTTY contesters reach for, MMTTY, 2Tone and Gritty, have no Linux equivalent, and fldigi's RTTY is one mode among dozens behind a GTK 2 interface. gtty does one mode on a current GTK4 and libadwaita desktop, with the ideas that make the Windows tools good: several decoders voting on each character, a Gritty-style character correlator, a skimmer that decodes the whole passband, true FSK keying through an ordinary USB serial adapter, and a contest layout with band buttons, macros and the log row always in view.

## Conventions used in this manual

- *Preferences → Rig* means the Rig page of the Preferences dialog, opened from the gear button in the header bar or with **Ctrl+,**.
- Menu items live under the ☰ button at the right of the header bar.
- Default values are quoted where they matter. The full list is in the [Reference](Reference).
