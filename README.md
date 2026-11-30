# CaptainsMate

[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=flat&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/peanutismint)

**Edit your MIDI Captain from your browser, press Send, and keep playing.**

![The CaptainsMate editor showing a looper page, a counter key, and the pedal screen preview](docs/screenshot-stage.png)

**[See the project website](https://peanutismint.github.io/CaptainsMate/)** or **[try the test emulator in your browser](https://peanutismint.github.io/CaptainsMate/emulator/)**, no pedal or install needed. Build pages, press the keys on screen and watch the pedal's screen preview react. If you do have a pedal, the same page can connect to it over USB (Chrome or Edge).

The MIDI Captain 10 STD is a great little foot controller, but changing what a footswitch does usually means digging through a config file, ejecting the USB drive and rebooting the pedal. CaptainsMate is my attempt to make that painless: a point-and-click editor that runs in your browser, plus a small custom firmware that takes changes live over USB.

It's built for people who just want their pedal to do the right thing on stage, in the studio or at the practice space, without becoming MIDI programmers first.

> Unofficial community project. Not affiliated with or endorsed by Paint Audio or any other brand mentioned here. Use it at your own risk, and keep a backup of your original firmware.

## What you can do with it

- **Design your keys visually.** A 10-key grid, multiple pages, and a live preview of the pedal's screen.
- **Send and receive over USB.** Hit **Send** and the pedal updates instantly and saves. **Receive** pulls the pedal's current setup back into the editor. No ejecting, no rebooting.
- **Give every key a personality.** Momentary, toggle, counter, sequence and page keys, each with its own LED colors.
- **Get a second function for free.** Every key can do one thing on a tap and another on a long press.
- **See what's happening from across the stage.** A big pop-up on the pedal's screen shows the preset number, the counter value or a name like "Chorus" when you press a key.
- **Merge and share pages.** **Import pages** (or just drop a config file onto the editor) lets you tick the pages you want from another config and choose where they go. **Export** saves a single page as a small file to share. A size chip at the top shows how big the config is, and how much memory the pedal has left once connected.
- **Describe it and let an LLM build it.** The sparkle button next to **Examples** takes a plain request, from "a green key that toggles red and sends CC 23 on channel 2" to "a basic HX Stomp setup that scrolls presets and shows their names", and builds the keys into the editor for you to try. For bigger requests it asks a few quick questions first (how many presets, their names, which features), and an **Ask AI** button on each key sets up just that key without touching the rest. It works out the device's MIDI chart (or uses one you paste in), tells you which numbers came from its memory so you can check them, and remembers what it built when you ask for changes. Bring your own key for Gemini, Claude, OpenRouter, Groq or any OpenAI-compatible endpoint (kept in your browser, sent only to that provider), or skip the key and copy the prompt into any chatbot, then paste its reply back.
- **Keep a config for every device.** The config bar holds as many configs as you like in your browser, one per device or rig, with New, Duplicate, Copy, Paste, Load, Save and Delete, just like pages. Edits are kept automatically, the menu shows which config is on the pedal, and **Back up all** saves everything in one file.
- **Pick messages by name, not number.** **Devices** keeps a checked list of the MIDI messages each of your devices understands (the Peavey AT-200 and Boss Waza-Air come built in). Add more by hand, from the manual's MIDI chart, or by asking an LLM, then choose "Snapshot 2" or "Delay on" from the **+ from device** menu on any key. The LLM helper uses the same profiles, and checks every number it builds against them.
- **Copy, paste, duplicate and undo.** Build one good key or page, then clone it.
- **Templates and drag to reorder.** Pick a ready-made key (toggle, momentary, tap tempo, radio patch, counter, drum pad and more) from the Template menu, drag keys to swap them, and move whole pages left or right.
- **Test without guessing.** Every message has a play button that sends just that message, either from the pedal or straight to a MIDI port on your computer (handy for SysEx gear like the Waza-Air). Turn on the pedal monitor in Settings, Test & log, to see every message the pedal sends.
- **Light and dark themes,** hover tips on every field, and a built-in MIDI cheat sheet if you're new to all this.

## Quick start

1. Get your pedal running CircuitPython (see [Installing on the pedal](#installing-on-the-pedal)), then copy `firmware/code.py`, `firmware/boot.py` and `firmware/config.json` to its USB drive.
2. Open the editor at [peanutismint.github.io/CaptainsMate/emulator](https://peanutismint.github.io/CaptainsMate/emulator/) in Chrome or Edge, or open `emulator/index.html` from this repo. It's a single file, there's nothing to install.
3. Click **Connect pedal** and pick the pedal's serial port. The editor reads what's on it.
4. Change something, click **Send**, and step on the key.

Want to see what's possible first? Click **Examples** in the editor (the test emulator has it too) and pick one, then click the keys to watch the LEDs and screen react. The starter config is a three-page setup like a seasoned pedalboard player might build: a stage page (drive, delay, momentary reverb, FX loop, tap tempo with the tuner on a long press, SysEx master volume, presets), a radio patch bank where one key lights at a time with a one-tap Home macro, and a looper page with scene counters, an amp-channel sequence and a drum note. Change the CC numbers to match your own gear. There are also gear-specific files in `examples/`: `AT200-counters.json` for the Peavey AT-200 (named counters and a preset bank) and `waza-air-config.json`, which controls Boss Waza-Air headphones with SysEx (radio patches, effect toggles, amp and EQ controls, one-tap EQ presets), handy as a model for any device that uses SysEx.

## How keys work

Each key has a **type**. Each type can respond to a **tap** and to a **long press** (hold for about half a second, adjustable). Messages can go out when you press down or when you let go.

### Key types, and when to reach for them

| Type | What it does | Great for |
|---|---|---|
| **Momentary** | Sends one value while your foot is down and another when you lift | A reverb swell only while you hold it, a solo boost, a freeze or whammy effect, a sustain pedal |
| **Toggle** | Each tap flips ON and OFF, and the LED changes color | Drive, delay, the FX loop, a compressor, anything you set and forget |
| **Radio (exclusive)** | A pick-one group: pressing a key lights it and dims the others in the same group | Preset or patch banks (8 keys that each recall a patch, only the current one lit), amp or scene selectors |
| **Counter (up / down)** | Steps a value up or down, can wrap around, and can show names on screen | Scene or snapshot select (Verse, Chorus, Solo), amp channel, bank select, volume in steps |
| **Sequence** | Each tap goes to the next state, and each state sends its own messages and shows its own LED color | Clean, Crunch, Lead channel cycling, stepping through delay subdivisions, walking through the parts of a song |
| **Page up / down** | Jumps to the next or previous page of 10 keys | Separate pages for stage, looper and setlist, because ten keys is never enough |

### Taps, long presses and releases in real life

- **Tap** is your everyday action: toggle the effect, go to the next preset.
- **Long press** gives the same key a second job. Tap for tap tempo and hold for the tuner. Tap for the next scene and hold to jump back to scene 1. Tap for undo and hold to clear the loop. Tap to turn boost on and hold to force it off.
- **On press vs. on release** matters more than you'd think. Send on press for instant response, like tap tempo or drum pads. Send on release when you want to avoid accidental double-triggers. Use both together for momentary behavior (127 on press, 0 on release).
- **Many messages on one key** is allowed. One press can change the amp channel, bypass a pedal and recall a preset all at once.

### What a key can send

- **Control Change (CC):** the knobs and switches on most gear, like CC 64 for tap tempo or CC 11 for expression.
- **Program Change (PC)** and **preset up/down:** recall presets or songs.
- **Notes:** trigger drum pads, samplers and synths, with velocity.
- **SysEx:** raw hex messages for device-specific commands that a CC can't reach, like master volume or turning on one particular effect block.
- **Press (macro):** a message that taps, or long-presses, other keys for you. One footswitch can send a CC and also press keys 3 and 4, each moving to its next state as if you'd stepped on it. Handy for scenes that flip several things at once.
- **MIDI channel:** pick a global channel, or override it on any single message so one pedal can drive several devices.

### The rest of the toolbox

- **Pop-up display:** shows a big number or name on the pedal's screen. A zero point can be subtracted, so a counter centered on 64 can read as 0.
- **Encoder wheel:** scroll through pages, or send a CC as you turn it.
- **Expression inputs (EXP1 and EXP2):** send a CC that follows a pedal's position, like wah or volume. They start switched off, so you won't get stray signals.
- **LED feedback:** unlit keys glow dimly in their own color, so you can see at a glance what each key will do. Toggles light up brightly while they're ON and go back to dim when OFF (untick **dim** on any state to keep that key bright after it fires). The idle brightness is adjustable in settings.
- **Screen brightness:** set the pedal screen anywhere from 0 to 100%. For dark stages you can also have it fade down after a few seconds of no activity and snap back to full the moment you press a key or turn the wheel. (This drives the screen's backlight on GP8, taken from the stock firmware, so please report if yours behaves differently.)
- **Battery:** shows the level as voltage, percent or an icon, and can optionally charge rechargeable NiMH batteries (experimental, leave it off with alkaline batteries).
- **MIDI through:** an optional switch that passes anything arriving on the DIN input out of the DIN output and USB, so the pedal can sit in the middle of a chain (untested on hardware).
- **Wireless (blue and gold Pro models only):** an experimental Wireless tab with on/off, wireless ID and radio power for pairing with a PaintAudio MIDI Mate. It follows what the stock firmware does but is untested, and the black STD has no radio, so leave it off there.

## Installing on the pedal

CaptainsMate's firmware (`firmware/code.py`) runs on **CircuitPython 7.3.1** on the MIDI Captain 10 STD. I can't bundle CircuitPython here: the pedal needs a build made for its own hardware, and it relies on screen and LED drivers that live on the pedal's own drive.

**Where to get things**
- CircuitPython 7.3.1: [the release page](https://github.com/adafruit/circuitpython/releases/tag/7.3.1) and [circuitpython.org/downloads](https://circuitpython.org/downloads). New to CircuitPython? Adafruit's [Welcome to CircuitPython](https://learn.adafruit.com/welcome-to-circuitpython) is a friendly start.
- The [PySwitch project](https://github.com/Tunetown/PySwitch) (and its [fork](https://github.com/danmigdev/PySwitch)) documents how people set up a MIDI Captain, including holding **switch 1** while powering on to mount the USB drive. It's a separate GPL-licensed project, and CaptainsMate doesn't include any of its code.

**Before you change anything**
1. Power the pedal on while holding switch 1 and copy everything from its USB drive (it shows up as MIDICAPTAIN) to a safe folder. That's your backup.
2. Look at what's there. If you see a `code.py`, a `lib` folder and a CircuitPython `boot_out.txt`, your pedal already runs CircuitPython and just needs our three files. If not, your stock firmware may be compiled rather than CircuitPython-based, and you'd need to flash CircuitPython first. That's the advanced, riskier route, so make sure you have your backup and your original firmware file.
3. Copy `code.py`, `boot.py` and `config.json` from the `firmware` folder to the drive, then restart the pedal. `CONFIG-GUIDE.txt` in the same folder explains every setting in `config.json` in plain language. The pedal doesn't need it, but it's handy to keep on the drive if you ever edit the config by hand.

After that first install you rarely need the drive again, because the editor sends updates over USB.

## Tips

- Counters remember their value on the pedal, but the pedal can't read the gear it controls. If you turn a knob on the device itself, the numbers can drift apart. A long press that resets the counter is a handy fix.
- SysEx data is hex bytes, like `F0 7E 7F 06 01 F7`. The pedal adds the `F0` and `F7` for you if you leave them out.
- Web Serial needs Chrome or Edge, and a secure page (a local file or https).
- Offline and Android: open the editor once while online, then use Chrome's Install app (on Android, menu, then Install app or Add to Home screen). After that it opens without a connection, only Ask AI needs the internet. On Android, connect the pedal with a USB-C OTG cable. Chrome on Android gained Web Serial in version 148, and talking to the pedal from Android is still untested, so reports are welcome.
- Something not working? The editor's settings have a **Log** tab that asks the pedal what it's doing.

## Contributing

Bug reports, ideas and pull requests are all welcome. Example configs for specific gear and verified pin or battery details are especially useful. If you'd love to see USB keyboard or mouse keys (to start a DAW from a footswitch, say), open an issue and tell me, it's on the maybe list.

## Credits

Pin map cross-checked against the PySwitch project. 

## License

MIT, see [LICENSE](LICENSE).
