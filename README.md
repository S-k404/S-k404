<!-- datasheet:banner -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <img src=".github/assets/banner-light.svg" alt="Hi, I'm SK: I build local-first tools: software, firmware and PCBs that run on your own machine and keep your data on your own disk." width="100%">
  </picture>
</p>
<!-- /datasheet:banner -->

# Hi, I'm SK

I build local-first tools: things that run on your own machine, keep your data on your own disk, and don't phone home unless you tell them to. Most of what's below started as "I wanted this and it didn't exist": a converter, an exporter, a visualizer, a library fixer, and a few boards.

## Index

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/diagram-dark.svg">
    <img src=".github/assets/diagram-light.svg" alt="Index of sheets: Local AI and audio, Files and data, Hardware, Apps and terminal" width="100%">
  </picture>
</p>

## Projects

Each repository is a numbered sheet (`U1`, `U2`, ...) of the same datasheet as my [personal site](https://portfolio-5nj.pages.dev/). Each sheet's page links to the previous and next one.

### Local AI and audio

| Sheet | Project | Status | What it does |
| --- | --- | --- | --- |
| `U1` | [**kokoro-audiobook-studio**](https://github.com/S-k404/kokoro-audiobook-studio) | Shipped | Turns textbooks and technical PDFs into chaptered `.m4b` audiobooks on your own computer, with no cloud and no per-character fees. Runs on macOS, Windows 11 and Linux. |
| `U6` | [**odysseus-notion-skill**](https://github.com/S-k404/odysseus-notion-skill) | Shipped | Lets a local AI model in Odysseus search and read my Notion as it needs to. Strictly read-only, and nothing from Notion is ever saved to disk. |
| `U7` | [**odysseus-speech-tools**](https://github.com/S-k404/odysseus-speech-tools) | Shipped | Gives my local AI workspace, Odysseus, a voice and ears: Kokoro speech and Faster-Whisper transcription in a local Docker engine, plus scripts that read documents aloud. |

### Files and data

| Sheet | Project | Status | What it does |
| --- | --- | --- | --- |
| `U2` | [**notion-better-export**](https://github.com/S-k404/notion-better-export) | Shipped | Moves a whole Notion workspace into Obsidian properly: real folders, relations turned into links, and Obsidian Bases that mirror your Notion database views. |
| `U3` | [**music-tools**](https://github.com/S-k404/music-tools) | Active | One command, `mt`, that cleans up a local music library: missing cover art, artist pictures, lyrics, wrong tags, duplicates and messy folders. Every tool previews first. |
| `U4` | [**better-vert**](https://github.com/S-k404/better-vert) | Shipped | A file converter that runs entirely on your own machine: 250+ formats through FFmpeg and ImageMagick, and anything to Markdown, in one Docker container. |
| `U9` | [**grab**](https://github.com/S-k404/grab) | Shipped | Paste a link and it downloads: videos, whole playlists, image galleries or plain files. A CLI, a browser GUI, a Mac app and a browser extension, for macOS and Windows 11. |
| `U21` | [**openfoam-mac-suite**](https://github.com/S-k404/openfoam-mac-suite) | Shipped | OpenFOAM fluid simulation that just works on a Mac or Windows 11: the solver runs in Docker, results open in native ParaView, and a browser dashboard shows the run converging. |

### Hardware

| Sheet | Project | Status | What it does |
| --- | --- | --- | --- |
| `U15` | [**esp32-sensor-probe**](https://github.com/S-k404/esp32-sensor-probe) | Prototype | Two small desk weather probes: an ESP32 with a BME280 and a colour screen, and an Arduino Uno with a DHT22 and an OLED that needs no libraries at all. |
| `U16` | [**heater-driver-v4**](https://github.com/S-k404/heater-driver-v4) | Prototype | A 12 V, 100 W heater driver board that can't cook itself: it shuts off within microseconds of a short or at about 84 °C, and stays off until you press reset. |
| `U17` | [**solder-reflow-pad**](https://github.com/S-k404/solder-reflow-pad) | Prototype | A circuit board that is its own hotplate: 12 V through a copper spiral heats it for reflowing small SMD boards, with an ATtiny1614 controller and my own silkscreen art. |
| `U18` | [**pi5-homelab-rack**](https://github.com/S-k404/pi5-homelab-rack) | Active | A 3D-printed 10-inch mini rack for my Raspberry Pi 5 homelab: router, PoE switch, touchscreen, Pi and UPS in one box small enough to pack in a carry-on. |
| `U23` | [**card-wallet**](https://github.com/S-k404/card-wallet) | Prototype | A slim card wallet made from two circuit boards: plain FR-4 plates the exact size of a bank card, held together with M2 screws or an elastic band. |

### Apps and terminal

| Sheet | Project | Status | What it does |
| --- | --- | --- | --- |
| `U5` | [**music-visualiser**](https://github.com/S-k404/music-visualiser) | Shipped | A music player that draws in the terminal, with album art, a live spectrum and karaoke lyrics, and an ESP32 that shows the same spectrum on a tiny OLED over Bluetooth. |
| `U11` | [**flight-live**](https://github.com/S-k404/flight-live) | Shipped | A flight tracker for iPhone that puts the countdown on your Lock Screen and the gate in your Dynamic Island, using free live data from adsb.lol and adsbdb.com. |
| `U12` | [**study-copilot**](https://github.com/S-k404/study-copilot) | Shipped | Select part of your screen or copy some text, and get a step-by-step explanation. Lives in the Mac menu bar, or in a small window on Windows 11 and Linux. |
| `U19` | [**mc-server-manager**](https://github.com/S-k404/mc-server-manager) | Active | One command and a terminal dashboard to create, run and back up Minecraft servers on your own machine, for friends to join. It never deletes a world. |
| — | [**splitnet**](https://github.com/S-k404/splitnet) | Active | Use Wi-Fi and your phone's data at the same time on a Mac, Windows PC or Linux machine, with rules that decide which connection each app and site takes. |
| `U13` | [**fetch3d**](https://github.com/S-k404/fetch3d) | Shipped | Your computer's specs beside a spinning 3D Apple logo drawn in ASCII. One C file with no dependencies, for macOS, Linux and Windows 11. |
| `U14` | [**ascii-dino**](https://github.com/S-k404/ascii-dino) | Shipped | The offline Chrome dinosaur game, redrawn for the terminal. Pure Python, runs on macOS, Linux and Windows 11 or in Docker, and can play itself. |

### Forks I contribute to

| Project | What it is |
| --- | --- |
| [**learnharness**](https://github.com/S-k404/learnharness) | A fork of [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness), an agent harness for learning difficult things. My fork adds Docker support, reading PowerPoint decks, a text-first fallback for PDFs, and chat compaction and connection retries for local models. |
| [**odysseus**](https://github.com/S-k404/odysseus) | A fork of [odysseus-dev/odysseus](https://github.com/odysseus-dev/odysseus), the self-hosted AI workspace that the Odysseus tools above plug into. |

## Notes

- Everything above is local-first by design: no required cloud dependency, no telemetry, data stays on disk unless the tool's whole point is to export it somewhere you chose.
- Each repo's README has full setup and usage instructions. The tables above are just a map.
