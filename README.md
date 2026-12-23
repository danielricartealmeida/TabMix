<p align="left">
  <a href="README.md"><img src="assets/english-badge.png" alt="English"></a>
  <a href="README.pt-BR.md"><img src="assets/portuguese-badge.png" alt="Português"></a>
</p>

# TabMix — music + voice

Stable version 1.0.0.

TabMix is a Manifest V3 extension that captures **only the tab you choose**, mixes it with your microphone and plays the result through a virtual audio device. It requires no server, npm dependencies or additional TabMix application. It includes light, dark and automatic themes, with the preference saved locally. To update without losing settings, see [the update guide](ATUALIZAR.md).

## What's included

- Captures the tab selected through the extension icon, including when it is in the background.
- Selectable microphone, mixed output and monitoring headphones.
- Independent microphone, sent music, monitoring and master output volumes.
- Mutes voice or music sent to the call. Muting music does not mute your personal monitoring.
- Optional ducking: lowers music by approximately 12 dB while you speak.
- Peak meters, an output compressor and locally saved settings.
- Capture continues after closing the panel; the Stop button ends all tracks and outputs.
- Closing the captured tab or losing a track ends the session.

## 1. Install the Discord audio bridge

TabMix mixes the audio, but it does not install or create a microphone driver in Windows. For Discord Desktop to receive the mix, install a compatible virtual cable such as [VB-CABLE from the manufacturer](https://vb-audio.com/Cable/). Download it from the manufacturer, extract the ZIP, run the installer appropriate for your Windows version as administrator and restart as instructed.

The driver is not included in this project. If you already use another virtual device, select it instead of VB-CABLE.

| Where | Device |
| --- | --- |
| TabMix → Microphone | Your physical microphone |
| TabMix → Send mix to | CABLE Input (VB-Audio Virtual Cable) |
| TabMix → Listen to music on | Your physical headphones |
| Discord → Input device | CABLE Output (VB-Audio Virtual Cable) |
| Discord → Output device | Your physical headphones |

The Input/Output names belong to the cable: the mixer sends audio to its input and Discord receives it from its output. **Do not choose CABLE Output as TabMix's own microphone**, because that creates feedback. Do not route Discord's output back to the cable or make the cable the default Windows output, or call audio could return to the call.

## 2. Load the extension in Edge

1. Extract this project to a permanent folder.
2. Open `edge://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked** and select the **extension** folder containing `manifest.json`.
5. Pin TabMix to the extensions bar.
6. Open the panel and click **Authorize microphone and configure**.
7. On the opened page, click **Authorize microphone** and allow Edge to access it.
8. Choose your microphone, **CABLE Input** for the mix and your headphones for monitoring. Choices are saved automatically.

You need a current Edge version with `tabCapture`, `offscreen` and output-device selection. The project uses the stream-capture model available in Chromium 116+. Actual compatibility must be confirmed in the installed Edge version.

## 3. Put music in the call

1. Open YouTube Music, choose a playlist and press play.
2. **In that same tab**, click the TabMix icon and then **Capture this tab + voice**.
3. Check the **LIVE** indicator, tab name and meters.
4. In Discord, choose **CABLE Output** as the input.
5. Test with another person and start with the music low. Initial values are voice 70%, music 15%, monitoring 50% and output 80%.
6. Close the panel normally. Capture continues until you click **Stop**, close the tab or close the browser.

To change tabs or devices, stop and start again. Reloading the extension at `edge://extensions` ends the capture and it must be started again. Reopening the browser does not start recording automatically.

Edge stops normal playback from a captured tab, so TabMix provides its own music monitoring. Keep monitoring enabled to continue listening; without it, only the mix is sent to the selected output. Monitoring volume is independent from the music volume sent to Discord.

## Settings and troubleshooting

- **Discord cuts out the music:** disable noise suppression/Krisp, set the input profile to “Studio”, disable automatic gain control and echo cancellation for this input, and adjust manual sensitivity. Use headphones.
- **No headphone audio:** confirm Monitoring is enabled and explicitly select the physical headphones. Stop before changing the destination.
- **Microphone is missing:** use the setup page to authorize it, check Windows/Edge microphone permissions and click Refresh devices.
- **CABLE Input is missing:** confirm the driver installation and restart Edge/Windows as instructed by the manufacturer.
- **Repeated voice or echo:** check the routing table. Do not use Windows Listen to this device on the cable and do not capture a tab containing the call itself.
- **Distorted sound:** lower the channels and master output. The compressor reduces peaks but is not a brickwall limiter.
- **Discord mute silences everything:** expected, because music and voice arrive as one input. To mute only your voice, use TabMix's microphone mute.
- **USB/Bluetooth device disconnected:** stop, refresh devices, select it again and start. Bluetooth profile changes can reduce quality or invalidate the previous selection.
- **Music disappeared after closing the tab:** expected; capture belongs to that tab. Open another tab and start again.

## Privacy and limitations

TabMix has no analytics, remote service, external scripts or audio upload. The extension sends audio only to the devices you choose; Discord transmits what it receives when you join a call. Permissions are `tabCapture`, `offscreen`, `storage` and `activeTab`. The microphone becomes active in the mix only after you click Start, or briefly while authorizing it in setup. Devices and volumes are stored locally in the extension.

The project does not create its own virtual microphone, include a driver, isolate participants or change Discord settings automatically. Protected content may not allow capture. Final quality also depends on Discord processing, the network and the microphone. Ducking uses a fixed energy threshold, so noise or a quiet microphone may require future calibration.

## Development and validation

There is no build step. Edit the files and click Reload on the extensions page.

```powershell
node --test tests/engine.test.cjs
```

Tests run the engine with simulated devices/Web Audio. They cover routing without voice monitoring, track stopping/release, permission failures, invalid output and captured-tab closure. They do not replace a physical audio test or measure latency and sound quality.

Acceptance checklist:

- [ ] YouTube Music and microphone reach Discord's test input together.
- [ ] Audio from a second tab and Discord output do not enter the mix.
- [ ] Volume, mute and ducking work without interrupting the music.
- [ ] Monitoring reaches the headphones without voice and with independent volume.
- [ ] Closing the panel keeps capture running.
- [ ] Stopping, closing the tab and disconnecting the microphone release the session.
- [ ] No service-worker/offscreen-document errors appear in `edge://extensions`.

Files: `background.js` coordinates capture; `offscreen.js` keeps the audio graph; `popup.*` implements controls and setup; `style.css` contains the presentation.

## Official references

- [Microsoft Edge supported APIs](https://learn.microsoft.com/microsoft-edge/extensions/developer-guide/api-support)
- [tabCapture and preserving local playback](https://developer.chrome.com/docs/extensions/reference/api/tabCapture)
- [Offscreen documents](https://developer.chrome.com/docs/extensions/reference/api/offscreen)
- [VB-CABLE](https://vb-audio.com/Cable/)

Custom icon applied to the browser toolbar, extensions list and header. Version 0.2.1; audio and permissions remain unchanged.
