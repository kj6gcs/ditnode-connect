# ![DitNode Connect](docs/assets/headings/ditnode-connect.svg)

**Local Edition | A browser-based CW interface for DitNode**

*Experimental software · v0.3.0-alpha · Academy Phase 4 preview · Hardware Rev 0.1 + optional CTRL1*

![Build | Experiment | Transmit | Share](docs/assets/tagline.svg)

---

## ![About DitNode Connect](docs/assets/headings/about-ditnode-connect.svg)

DitNode Connect is a local browser-based interface for the DitNode modular CW communications and training platform. It connects a physical ESP32 DitNode to a computer over its existing USB serial connection, displays independent received (RX) and transmitted (TX) Morse text, and provides keyer controls. With compatible firmware, it reconstructs both audio streams using Web Audio. Two physical DitNodes can exchange CW over a local Ethernet network; the browser monitors the connected device over USB.

Developed by **Robby Wideman (KJ6GCS)**. This is an experimental v0.3.0-alpha Academy Phase 4 development snapshot, not a production release. No cloud account, internet relay, npm packages, or separate desktop executable is required for local operation.

## ![Related projects](docs/assets/headings/related-projects.svg)

| Resource | Purpose |
| --- | --- |
| [DitNode firmware](https://github.com/kj6gcs/ditnode-firmware) | ESP32 keyer, decoder and firmware development |
| [DitNode hardware](https://github.com/kj6gcs/ditnode-hardware) | Hardware Rev 0.1, assembly instructions, BOM and wiring diagrams |
| [DitNode website](https://kj6gcs.com/ditnode) | Project overview and development progress |
| [DitNode development playlist](https://www.youtube.com/playlist?list=PLRx7VALJ_Tkg) | Video demonstrations and development updates |

## ![Current capabilities](docs/assets/headings/current-capabilities.svg)

- USB serial at 115200 baud with browser port permission.
- Separate RX (blue) and TX (orange) decoded text, current Morse sequences and activity indicators.
- Received station speed reported independently of local keyer speed.
- Straight, Iambic A and Iambic B commands; configurable 5–40 WPM (firmware default 13 WPM).
- Independent computer RX and TX audio: adjustable 300–1,000 Hz tones (600 Hz defaults), separate volume controls (defaults 60% RX and 20% TX), and local test tones.
- Browser tone and volume preferences saved in localStorage when available.
- With Alpha Seven: USB adjustment and preview of physical headphone RX/TX tones, independent of computer audio.
- Hide decoded text for copying practice, clear device text and save both displayed buffers to `ditnode-cw.txt`.
- Serial diagnostics and manual connection/disconnection.
- System diagnostics with on-demand ESP32 flash, sketch, heap, PSRAM and uptime readings.
- DitNode Academy: firmware-discovered sending, receiving and Echo exercises, prompts, hints, scoring and session controls.
- Firmware-generated receiving prompts played through Web Audio, replay and typed answers; physical-key sending and Echo answers remain evaluated on the ESP32.

**November 27, 2026 milestone:** The maintainer reports successful operation of the paired firmware v0.6.0-alpha and Connect v0.2.0-alpha on two Rev 0.1 prototypes, following earlier successful local decoding and Ethernet audio tests. **Alpha Seven update:** The maintainer reports all adjustable-tone release checks passed, including device and browser tone controls, persistence, OLED menu navigation and continued Ethernet operation. The browser retains a 20 ms initial scheduling offset and interactive audio latency preference; measured end-to-end latency and exhaustive reliability testing remain outstanding.

**Academy Phase 4 update:** Echo Trainer combines audible hidden prompts with physical-key answers. The maintainer reports 25 of 28 hardware checks passed, including all functional checks, endpoint speeds and browser reconnection. Two-node practice isolation, return-to-operate Ethernet recovery and repeated memory snapshots remain pending. Phase 2 two-node isolation was demonstrated previously. Local WPM and incoming RX WPM are independent indicators.

## ![Requirements](docs/assets/headings/requirements.svg)

- A working DitNode Hardware Rev 0.1 with USB data cable and compatible firmware.
- Desktop Google Chrome or Microsoft Edge with Web Serial support.
- Python 3 for the local HTTP server.
- Arduino IDE 2.x and the appropriate ESP32 board package/libraries only if flashing firmware (see the firmware repository).

Windows is the development environment used so far. Other desktop operating systems may work with compatible serial drivers and browsers, but have not been validated. No additional hardware or audio cable is needed for computer-generated sidetone.

## ![Firmware compatibility](docs/assets/headings/firmware-compatibility.svg)

| Feature | Diagnostic Rev 3 | Rev 3 Connect | v0.6.0-alpha | v0.7.0-alpha baseline |
| --- | --- | --- | --- | --- |
| Physical keyer, OLED and headphones | Yes | Yes | Yes | Yes |
| Browser TX text and keyer commands | Yes | Yes | Yes | Yes |
| Browser TX audio and live status | No | Yes | Yes | Yes |
| Browser RX text, status and audio | No | No | Yes | Yes |
| Separate RX/TX OLED decoding | No | No | Yes | Yes |
| Adjustable physical headphone tones over USB | No | No | No | Yes |
| Persistent device settings and CTRL1 menu | No | No | No | Yes (CTRL1 hardware required for menu) |

| Additional feature | Diagnostics preview | Academy Phase 2 | Academy Phase 3 | Academy Phase 4 |
| --- | --- | --- | --- | --- | --- |
| System diagnostics | Yes | Yes | Yes | Yes |
| Character sending | No | Yes | Yes | Yes |
| Character receiving and prompt playback | No | No | Yes | Yes |
| Echo Trainer | No | No | No | Yes |

**Recommended:** [DitNode firmware Academy Phase 4 preview](https://github.com/kj6gcs/ditnode-firmware), sketch `DitNode_Academy_Phase4/DitNode_Academy_Phase4.ino` with both headers. The firmware and Connect still identify as v0.7.0-alpha and v0.3.0-alpha respectively; the preview label distinguishes the newer builds. Earlier firmware does not advertise Academy exercises or diagnostics unless those features are included. Alpha Six and Seven share the `DITNODE2` LAN format; Rev 3 does not. Disable `CTRL1_ENABLED` on hardware without the external button pull-ups.

Disconnect the browser, open the sketch in Arduino IDE, select **ESP32 Dev Module** and the correct COM port, verify and upload. Close Serial Monitor before reconnecting. No GPIO changes are required. Preserve older working sketches for rollback.

## ![Getting started](docs/assets/headings/getting-started.svg)

Clone the repository or download and extract its ZIP from GitHub. Open a terminal in the folder containing `index.html`.

```bash
git clone https://github.com/kj6gcs/ditnode-connect.git
cd ditnode-connect
```

Start the local server:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

On Windows, if `python` is unavailable, try:

```bash
py -m http.server 8000 --bind 127.0.0.1
```

1. Open [http://localhost:8000](http://localhost:8000) in Chrome or Edge.
2. Close Arduino Serial Monitor and any other program using the ESP32 COM port.
3. Click **Connect DitNode**, select the device's serial port, and grant permission.
4. Send Morse with your paddles or straight key (select Straight mode for a straight key).
5. Set the desired WPM and mode, then click **Apply settings** with paddles released.
6. Click **Enable audio** with compatible telemetry-enabled firmware and start at low RX/TX volumes.
7. Adjust computer RX/TX frequencies and volumes independently; use the computer test tones to preview the pitch.
8. On Alpha Seven, adjust the device RX/TX frequencies, apply the settings and optionally preview them through the headphones. Device previews do not transmit CW.
9. For a two-node test, connect both compatible Alpha Six/Seven devices to the same DHCP-enabled LAN. Send from the other device and check RX text, computer audio and headphones.
10. Click **Disconnect** when finished. Press Ctrl+C in the server terminal to stop it.

The server listens only on the local computer. Keep it running while using the application. Use localhost rather than opening the HTML directly or accessing the server via an ordinary insecure LAN address.

### DitNode Academy and System diagnostics

The Academy section is above System diagnostics. Connect discovers exercises over USB; the ESP32 owns all prompts, session state and scoring. There is no browser exercise database.

1. Connect the Phase 4 firmware, set WPM and keyer mode, and enable computer audio if using browser playback.
2. Choose **Character sending**, **Character receiving** or **Echo trainer**, then **Start practice**.
3. Sending: use the physical key to send the displayed letter; completed characters are evaluated automatically. Use Show hint if needed.
4. Receiving: listen to the prompt, wait until answers are enabled, then enter a single A–Z letter and submit (or press Enter). Replay repeats the current prompt; Show hint reveals the Morse sequence.
5. Echo: listen to the hidden prompt, wait until ready, then send the character using your physical key. Replay restarts the current prompt and invalidates unfinished answers. Show hint reveals the Morse sequence. Typed answers are disabled in Echo.
6. Review the score after ten questions. Click **Return to operate** before starting another session or changing keyer settings. Practice remains local until exit.

Standalone training also works without Connect using the OLED, CTRL1, key and headphones. Computer and physical RX pitches are independently adjustable. If reconnecting during a prompt, use Replay after enabling audio. Scores are not saved across device restarts.

Under **System diagnostics**, click **Read device memory** for a firmware snapshot. Phase 3 measured 637,680 B of sketch flash and 265,888 B free heap (73.6%) at 631 seconds; these are maintainer readings, not guaranteed values for every device. Phase 4 memory measurements have not yet been reported.

## ![How it works](docs/assets/headings/how-it-works.svg)

```mermaid
flowchart LR
  K[Local CW key] --> F[Connected DitNode]
  R[Second DitNode] <-->|UDP 7373| F
  F --> D[OLED RX and TX]
  F --> A[DAC and headphones]
  F --> S[USB serial telemetry]
  S --> B[Browser Web Serial]
  B --> T[RX and TX text and status]
  B --> W[Independent Web Audio tones]
  B -->|Keyer, tone and practice commands| F
  F --> P[Academy exercise engine and playback]
  P --> S
```

The ESP32 performs keying and decoding. The devices exchange keying states, timestamps and configured sending speed over Ethernet. Connect displays the firmware's decoded buffers and reconstructs audio from timestamped USB transitions; it does not capture analog audio or independently decode audio. The browser sends ASCII configuration and practice commands, including typed RX answers, not live CW keying. Academy playback is scheduled from firmware sample durations on a separate browser oscillator.

| Serial message example | Meaning |
| --- | --- |
| `[CW] CQ DE KJ6GCS` | Rolling TX text |
| `[EDGE] 12345 1` / `[EDGE] 12437 0` | TX key down/up, milliseconds |
| `[STATE] 13 2 0 _` | Local WPM, mode (0 straight, 1 A, 2 B), key state, Morse |
| `[RXCW] GM` | Rolling RX text |
| `[RXEDGE] 12345 1` / `[RXEDGE] 12437 0` | RX key down/up, milliseconds |
| `[RXSTATE] 8 0 _` | Sender WPM, RX key state, Morse |
| `[TONES] 700 500` | Device TX and RX headphone frequencies in Hz (Alpha Seven) |

Additional preview telemetry:

| Message | Purpose |
| --- | --- |
| `[SYSINFO]` | Ten numeric fields: flash, sketch, update estimate, total/free/minimum/largest heap, total/free PSRAM, uptime in milliseconds |
| `[ACADEMY] EXERCISE id\|name` / `[ACADEMY] LIST_END` | Firmware exercise catalog |
| `[ACADEMY] STATE` | Session status, question, score and hint/answer information |
| `[ACADEMY] PLAY` | Sample rate and sample-duration playback plan |
| `[ACADEMY] RXREADY` | Whether an audible-exercise answer can be accepted |
| `[ACADEMY] AUDIO_STOP` | Cancel browser prompt playback |

Academy commands: `practice list`, `practice start char_tx`, `practice start char_rx`, `practice start char_echo`, `practice status`, `practice hint`, `practice repeat`, `practice answer 1 K`, `practice stop`. Numbered typed answers are RX-only and must match the current question and follow playback. `system info` requests diagnostics. Hidden prompts are a UI convenience, not a secure examination mechanism.

`_` means an empty Morse sequence. Commands: `a`, `b`, `straight`, `wpm 13`, `clear` (newline-terminated). Alpha Seven adds `txtone 700`, `rxtone 500`, and `testtone 550` (300–1,000 Hz). Device controls are enabled upon receipt of `[TONES]` telemetry. The browser schedules RX and TX independently with an initial 20 ms offset; actual latency depends on serial, network, browser and audio hardware.

## ![Troubleshooting](docs/assets/headings/troubleshooting.svg)

| Symptom | What to check |
| --- | --- |
| Web Serial unavailable | Use desktop Chrome/Edge and localhost; verify browser permissions. |
| Port busy or cannot open | Close Arduino Serial Monitor and other serial applications. Disconnect and reconnect. |
| ESP32 resets on connection | Some USB serial adapters toggle reset lines when opening the port. Allow startup to finish. |
| Text works but computer audio does not | Confirm telemetry-enabled firmware, click Enable audio, check browser/Windows audio output and the appropriate volume slider. |
| Audible delay | Use the low-latency `index.html`, hard refresh (Ctrl+Shift+R), use wired speakers/headphones if possible. Local DAC sidetone remains the preferred timing reference. |
| No remote RX | Use compatible v0.6.0-alpha or v0.7.0-alpha firmware on both nodes, verify same LAN, DHCP, UDP port 7373 and RX volume; test remote headphones first. |
| No live status | Original Rev 3 does not emit STATE/EDGE telemetry. Check firmware and diagnostics. |
| Device tone controls unavailable | Confirm Alpha Seven firmware and `[TONES]` telemetry; Alpha Six supports computer tone adjustment only. |
| Settings do not persist | Alpha Seven saves device settings after about 1.5 seconds without changes while idle; older firmware does not. Computer preferences depend on browser localStorage. |
| Academy or diagnostics missing | Replace `index.html` with the Phase 4 build, hard refresh Ctrl+Shift+R, reconnect and verify matching firmware. |
| Receiving or Echo prompt silent | Enable computer audio before starting, check RX volume and DAC initialization, then Replay. |
| Cannot submit RX answer | Wait for playback to finish; submit one A–Z letter for the current question. |
| No live CW during practice | Expected; click Return to operate. |
| Port 8000 already in use | Start Python on 8001 instead and open http://localhost:8001. |

## ![Limitations and roadmap](docs/assets/headings/limitations-and-roadmap.svg)

Each RX/TX text area mirrors a rolling 63-character firmware buffer; exported text is not a complete session transcript. Computer audio has a two-second safety cutoff for a single sustained mark. Serial delivery and audio scheduling can introduce latency or jitter. LAN transport is experimental UDP, supports one peer, and may lose elements. RX decoding uses the sender's configured speed, not adaptive straight-key speed estimation. Alpha Seven stores device settings locally; older firmware does not. Browser audio preferences are local to the browser and origin.

Academy currently supports fixed ten-question A–Z sessions; scores remain in RAM. Echo Trainer is implemented; expanded standalone controls are next, followed by a dedicated Practice tab, configurable pools/session lengths, persistent progress and adaptive learning. Farnsworth spacing is available in the firmware playback engine but not exposed as a setting yet. Two-node direct cable addressing is planned. Planned development also includes full session transcripts, browser CW keying, Wi-Fi setup and automatic Ethernet/Wi-Fi selection, adaptive RX timing, packet recovery, selectable prosign decoding and shared virtual CW channels. Public internet communication will require a separate relay and security design. Connect is currently a local USB companion, not an internet relay.

## ![Licensing and contributions](docs/assets/headings/licensing-and-contributions.svg)

Original DitNode firmware is designated GPL-3.0-only; see the [firmware license](https://github.com/kj6gcs/ditnode-firmware/blob/main/LICENSE). Original hardware design materials are separately governed by DCHL v1.0; see the [hardware license](https://github.com/kj6gcs/ditnode-hardware/blob/main/LICENSE). Neither license automatically determines the terms for the separate Connect browser application.

The original browser application (`index.html`) and accompanying original Connect documentation and heading artwork are released under the [MIT License](LICENSE). You may use, study, modify, redistribute and sell copies subject to preservation of the copyright and permission notices as required by MIT. This does not grant rights to project trademarks or separately licensed hardware. If the historical `DitNode_Diagnostic_Rev3_Connect/` sketch remains in this repository, it is GPL-3.0-only under [LICENSE-FIRMWARE](LICENSE-FIRMWARE). Current firmware is maintained in the separate firmware repository. Third-party components remain subject to their own terms.

Feedback, issue reports and suggestions are welcome. Contact: [KJ6GCS.com](https://kj6gcs.com) or kj6gcs@gmail.com.

**Development credits:** Robby Wideman (KJ6GCS) — project creator, maintainer, hardware assembly and testing; N0VA (ChatGPT by OpenAI) — AI-assisted software development and documentation.

Copyright © 2026 Robby Wideman (KJ6GCS).

---

**73 de KJ6GCS**


> ##### Last updated December 4, 2026
