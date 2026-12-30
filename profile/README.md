<p align="center"><a href="https://etereai.com"><img src="https://raw.githubusercontent.com/etere-ai/.github/main/profile/banner.jpg" alt="Etere.AI: free tools and open code for people who listen and people who transmit"></a></p>

<p align="center">
<a href="https://etereai.com"><b>Website</b></a> ·
<a href="https://etereai.com/resources/"><b>Free resources</b></a> ·
<a href="https://etereai.com/modules/community/"><b>Community modules</b></a> ·
<a href="https://etereai.com/beta/"><b>Beta testing</b></a> ·
<a href="https://etereai.com/hardware-makers/"><b>Hardware makers</b></a> ·
<a href="https://apps.apple.com/app/id6829725463"><b>App Store</b></a> ·
<a href="https://play.google.com/store/apps/details?id=com.andreapiani.etere"><b>Google Play</b></a>
</p>

<p align="center">
<a href="https://apps.apple.com/app/id6829725463"><img src="https://raw.githubusercontent.com/etere-ai/.github/main/profile/logos/app-store.svg" width="144" alt="Download on the App Store"></a>
&nbsp;
<a href="https://play.google.com/store/apps/details?id=com.andreapiani.etere"><img src="https://raw.githubusercontent.com/etere-ai/.github/main/profile/logos/google-play.png" width="161" alt="Get it on Google Play"></a>
</p>

[Etere.AI](https://etereai.com) is a radio receiver for Mac, iPhone, iPad and
<img src="https://raw.githubusercontent.com/etere-ai/.github/main/profile/logos/android.svg" height="16" alt=""> Android that looks and works like a transceiver on a desk. The app is a commercial product and its source is not here. **What we build around it for everybody is**: free, open,
and useful with or without the app.

## Projects

| | What it does | Licence |
|---|---|---|
| 📻 **[etere-cli](https://github.com/etere-ai/etere-cli)** | Tune a real shortwave radio from the terminal, or let your AI assistant do it. Command line and MCP server, no dependencies, receive only. <img src="https://raw.githubusercontent.com/etere-ai/.github/main/profile/logos/npm.svg" height="16" alt="npm"> [On npm](https://www.npmjs.com/package/etere-cli). | MIT |
| 🔌 **[hardware](https://github.com/etere-ai/hardware)** | Which receivers and radios work, which are being built, and what is needed to add one. Ask for yours, or tell us how a test went. | CC0 |
| 🌉 **[etere-bridge](https://github.com/etere-ai/etere-bridge)**, beta | A small Mac app that puts a USB receiver on your home network, with no Terminal. [Download it](https://github.com/etere-ai/etere-bridge/releases) and tell us how it went: it has not met a real receiver yet. | GPL |
| 🧪 **[Etere Hardware Simulator](https://github.com/etere-ai/etere-diy#etere-hardware-simulator)** | <img src="https://raw.githubusercontent.com/etere-ai/.github/main/profile/logos/espressif.svg" height="16" alt="Espressif"> ESP32 boards with their real firmware, and radios for your programs to connect to: `rigctld`, Kenwood CAT, `rtl_tcp`. With a logic analyser, a command line and an MCP server for your AI. [Try it in the browser](https://etereai.com/esp32-simulator/), or `npx --allow-remote=root https://etereai.com/simulator.tgz`. | MIT |
| 🎛️ **[etere-diy](https://github.com/etere-ai/etere-diy)**, simulated | <img src="https://raw.githubusercontent.com/etere-ai/.github/main/profile/logos/espressif.svg" height="16" alt="Espressif"> A tuning knob, a dial with a display and a shortwave SDR, made with an ESP32: schematics, circuit boards, printed cases. On a LILYGO T-Embed or an Elecrow CrowPanel Rotary there is nothing to build: [write the firmware from the page](https://etereai.com/hardware/diy/#write). Nobody has tried them on real boards yet.<br><img src="https://raw.githubusercontent.com/etere-ai/.github/main/profile/logos/lilygo.png" height="27" alt="LILYGO"> <img src="https://raw.githubusercontent.com/etere-ai/.github/main/profile/logos/elecrow.png" height="27" alt="Elecrow"> | MIT, CERN-OHL-P |
| 🧩 **[modules](https://github.com/etere-ai/modules)**, beta | Make a module for the radio with one file, no programming, and [send it](https://etereai.com/modules/community/submit/). The ones we accept join the [community modules](https://etereai.com/modules/community/), free for everybody. | MIT |

### Build it yourself

<p align="center">
<a href="https://github.com/etere-ai/etere-diy/tree/main/hardware/knob"><img src="https://raw.githubusercontent.com/etere-ai/etere-diy/main/hardware/knob/photo.jpg" width="32%" alt="Etere Knob: a graphite front with a turned aluminium knob and two keys"></a>
<a href="https://github.com/etere-ai/etere-diy/tree/main/hardware/dial"><img src="https://raw.githubusercontent.com/etere-ai/etere-diy/main/hardware/dial/photo.jpg" width="32%" alt="Etere Dial: a graphite front with an amber display, four keys and an aluminium knob"></a>
<a href="https://github.com/etere-ai/etere-diy/tree/main/hardware/rotary"><img src="https://raw.githubusercontent.com/etere-ai/etere-diy/main/hardware/rotary/photo.jpg" width="32%" alt="CrowPanel Rotary: a metal knob with the frequency on its round display"></a>
</p>

<p align="center"><sub>Renders, made from the files of <a href="https://github.com/etere-ai/etere-diy">etere-diy</a>.</sub></p>

## We are looking for contributors

You do not have to be a programmer. Pick what sounds like you:

- **You know a corner of the bands.** Put your stations in a [module](https://github.com/etere-ai/modules) and share it. [These are wanted now](https://github.com/etere-ai/modules/issues?q=is%3Aissue+is%3Aopen+label%3A%22module+wanted%22): nets, weather fax, aviation weather, stations in your language, amateur bands. Not sure? [Ask here](https://github.com/etere-ai/modules/discussions).
- **You write JavaScript.** Start from a [good first issue](https://github.com/etere-ai/etere-cli/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22). The tests need neither the app nor a radio.
- **You own a receiver or a radio.** We do not have them all. [Tell us how a test went](https://github.com/etere-ai/hardware/issues/new/choose): it is the most useful thing you can do.
- **You know a protocol.** CAT, CI-V, TCI, OpenHPSDR, a USB receiver nobody has documented: [add what you know](https://github.com/etere-ai/hardware/blob/main/docs/adding-a-device.md).
- **You build hardware.** [Write to us](https://etereai.com/hardware-makers/), and we will say honestly whether we can support it.
- **You speak a language we get wrong.** The website is in 34 of them. [Tell us which sentence sounds odd](https://github.com/etere-ai/hardware/issues/new?template=language.yml).

First time on GitHub? Read [how to contribute](https://github.com/etere-ai/.github/blob/main/CONTRIBUTING.md): it takes two minutes.

## How we work

- **Free means free.** No account, no adverts, no data collected by the programs you find here.
- **We say what is not ready.** Until something has worked on a real receiver, the page says so.
- **Credit where it is due.** We name the work we start from, and we respect its licence.
- **Receive only.** Nothing here keys a transmitter.

<sub>By Andrea Piani, La Palma, Canary Islands · <a href="mailto:info@etereai.com">info@etereai.com</a></sub>

<sub>Apple, the Apple logo and App Store are trademarks of Apple Inc. Google Play and the Google Play logo are trademarks of Google LLC. The Android robot is
reproduced or modified from work created and shared by Google and used according to terms described in the Creative Commons 3.0 Attribution License.
The other names and logos belong to their owners.</sub>
