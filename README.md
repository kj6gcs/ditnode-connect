# ![DitNode Connect](docs/assets/headings/ditnode-connect.svg)

**Local Edition | A browser-based CW interface for DitNode**

*Experimental software · v0.1 · Hardware Rev 0.1*

![Build | Experiment | Transmit | Share](docs/assets/tagline.svg)

---

## ![About DitNode Connect](docs/assets/headings/about-ditnode-connect.svg)

DitNode Connect is a local browser-based interface for the DitNode modular CW communications and training platform. It connects a physical ESP32 DitNode to a computer over its existing USB serial connection, displays decoded Morse code, and provides keyer controls. With the telemetry-enabled firmware, it also reconstructs CW audio in the browser using Web Audio.

Developed by **Robby Wideman (KJ6GCS)**. This is an experimental v0.1 development snapshot, not a production release. No cloud account, internet relay, npm packages, or separate desktop executable is required for local operation.

## ![Related projects](docs/assets/headings/related-projects.svg)

| Resource | Purpose |
| --- | --- |
| [DitNode firmware](https://github.com/kj6gcs/ditnode-firmware) | ESP32 keyer, decoder and firmware development |
| [DitNode hardware](https://github.com/kj6gcs/ditnode-hardware) | Hardware Rev 0.1, assembly instructions, BOM and wiring diagrams |
| [DitNode website](https://kj6gcs.com/ditnode) | Project overview and development progress |
| [DitNode development playlist](https://www.youtube.com/playlist?list=PLRx7VALJ_Tkg) | Video demonstrations and development updates |

## ![Current capabilities](docs/assets/headings/current-capabilities.svg)

- USB serial connection at 115200 baud, with a browser port permission prompt.
- Live decoded Morse text from the physical device; optional hidden decoder for copying practice.
- Straight, Iambic A and Iambic B mode commands and 5–40 WPM settings.
- Clear device text and save the displayed text to `ditnode-cw.txt`.
- With Rev 3 Connect: device-reported WPM and mode, current Morse sequence, TX indicator and 600 Hz browser-generated sidetone with volume control.
- Serial diagnostics and manual connection/disconnection.

The initial prototype has successfully displayed decoded Morse in the browser. Browser audio has also been observed working with Rev 3 Connect, with noticeable latency before the low-latency adjustment. The current browser code reduces the initial scheduling buffer from 180 ms to 20 ms and requests interactive audio latency. End-to-end latency has not been measured.

## ![Requirements](docs/assets/headings/requirements.svg)

- A working DitNode Hardware Rev 0.1 with USB data cable and compatible firmware.
- Desktop Google Chrome or Microsoft Edge with Web Serial support.
- Python 3 for the local HTTP server.
- Arduino IDE 2.x and the appropriate ESP32 board package/libraries only if flashing firmware (see the firmware repository).

Windows is the development environment used so far. Other desktop operating systems may work with compatible serial drivers and browsers, but have not been validated. No additional hardware or audio cable is needed for computer-generated sidetone.

## ![Firmware compatibility](docs/assets/headings/firmware-compatibility.svg)

| Feature | Diagnostic Rev 3 | Diagnostic Rev 3 Connect |
| --- | --- | --- |
| Physical keyer, OLED and headphone sidetone | Yes | Yes |
| Browser decoded text | Yes | Yes |
| Browser keyer commands | Supported | Supported |
| Device-reported keyer status and current Morse | No | Yes |
| Computer-generated audio | No | Yes |

Start with your existing working Rev 3 firmware for a text-only test. For browser audio and live status, use the optional `DitNode_Diagnostic_Rev3_Connect.ino` sketch in this repository’s `DitNode_Diagnostic_Rev3_Connect/` folder, or obtain it from the firmware repository once it is published there. The firmware repository is intended to be the authoritative source. Preserve the original Rev 3 sketch separately.

To upload the Connect sketch, disconnect the browser, open the sketch in Arduino IDE, select **ESP32 Dev Module** and the correct COM port, then verify and upload. Close Serial Monitor before reconnecting the browser. No GPIO changes are required.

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
6. With Rev 3 Connect firmware, click **Enable audio** and start at low volume.
7. Click **Disconnect** when finished. Press Ctrl+C in the server terminal to stop it.

The server listens only on the local computer. Keep it running while using the application. Use localhost rather than opening the HTML directly or accessing the server via an ordinary insecure LAN address.

## ![How it works](docs/assets/headings/how-it-works.svg)

```mermaid
flowchart LR
  K[Physical CW key] --> F[ESP32 keyer]
  F --> D[OLED decoder]
  F --> A[DAC and headphones]
  F --> S[USB serial telemetry]
  S --> B[Browser Web Serial]
  B --> T[Decoded text and status]
  B --> W[Web Audio 600 Hz sidetone]
  B -->|Keyer commands| F
```

The ESP32 generates keying timing and the physical sidetone. The browser receives structured serial lines; it does not capture analog headphone audio or independently decode audio. Instead, it displays the firmware's decoded text and recreates keying audio from timestamped transitions. The browser sends ASCII commands back to configure the keyer.

| Serial message | Meaning |
| --- | --- |
| `[CW] CQ DE KJ6GCS` | Current rolling decoded text |
| `[EDGE] 12345 1` | Key down, device time in milliseconds |
| `[EDGE] 12437 0` | Key up |
| `[STATE] 13 2 0 _` | WPM, mode (0 straight, 1 A, 2 B), key state, current Morse (`_` means empty) |

Example commands: `a`, `b`, `straight`, `wpm 13`, `clear`. Commands are newline-terminated. EDGE and STATE are provided by Rev 3 Connect only. The audio scheduler uses device-relative timestamps and an initial 20 ms scheduling offset; this is not a guarantee of 20 ms total latency.

## ![Troubleshooting](docs/assets/headings/troubleshooting.svg)

| Symptom | What to check |
| --- | --- |
| Web Serial unavailable | Use desktop Chrome/Edge and localhost; verify browser permissions. |
| Port busy or cannot open | Close Arduino Serial Monitor and other serial applications. Disconnect and reconnect. |
| ESP32 resets on connection | Some USB serial adapters toggle reset lines when opening the port. Allow startup to finish. |
| Text works but computer audio does not | Confirm Rev 3 Connect firmware, click Enable audio, check browser/Windows audio output and volume. |
| Audible delay | Use the low-latency `index.html`, hard refresh (Ctrl+Shift+R), use wired speakers/headphones if possible. Local DAC sidetone remains the preferred timing reference. |
| No live status | Original Rev 3 does not emit STATE/EDGE telemetry. Check firmware and diagnostics. |
| Settings do not persist | Current firmware settings are not saved across power cycles. |
| Port 8000 already in use | Start Python on 8001 instead and open http://localhost:8001. |

## ![Limitations and roadmap](docs/assets/headings/limitations-and-roadmap.svg)

The displayed text mirrors the firmware's rolling 63-character buffer; saving it is not a full session transcript. Computer audio includes a two-second safety cutoff for a single sustained mark and is not intended for arbitrary long straight-key tones. Serial delivery, browser scheduling and audio hardware may introduce latency or jitter. There is no remote CW decoding, browser keying input, public channel system, or hardware-to-internet relay yet. Full mode behavior and longer-duration reliability remain to be tested.

Planned development includes bidirectional browser keying, persistent settings, richer transcript handling, improved timing telemetry, local Ethernet validation, and a shared protocol for future virtual CW channels. Public internet communication will require a separate relay and security design.

## ![Licensing and contributions](docs/assets/headings/licensing-and-contributions.svg)

Original DitNode firmware is designated GPL-3.0-only; see the [firmware license](https://github.com/kj6gcs/ditnode-firmware/blob/main/LICENSE). Original hardware design materials are separately governed by DCHL v1.0; see the [hardware license](https://github.com/kj6gcs/ditnode-hardware/blob/main/LICENSE). Neither license automatically determines the terms for the separate Connect browser application.

The original browser application (`index.html`) and accompanying original Connect documentation and heading artwork are released under the [MIT License](LICENSE). You may use, study, modify, redistribute and sell copies subject to preservation of the copyright and permission notices as required by MIT. This does not grant rights to project trademarks or separately licensed hardware. The bundled `DitNode_Diagnostic_Rev3_Connect/` sketch remains GPL-3.0-only; its full license is in [LICENSE-FIRMWARE](LICENSE-FIRMWARE). Third-party components remain subject to their own terms.

Feedback, issue reports and suggestions are welcome. Contact: [KJ6GCS.com](https://kj6gcs.com) or kj6gcs@gmail.com.

**Development credits:** Robby Wideman (KJ6GCS) — project creator, maintainer, hardware assembly and testing; N0VA (ChatGPT by OpenAI) — AI-assisted software development and documentation.

Copyright © 2026 Robby Wideman (KJ6GCS).

---

**73 de KJ6GCS**
