<p align="center"><a href="README.md"><img src="assets/tabmix/lang-en-active.svg" alt="English"></a> <a href="README.pt-BR.md"><img src="assets/tabmix/lang-pt.svg" alt="Português"></a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/tabmix/header-dark.svg">
    <img src="assets/tabmix/header-light.svg" alt="TabMix — Browser audio · Manifest V3" width="100%">
  </picture>
</p>

<p align="center"><strong>Music and voice, in one audio stream.</strong></p>
<p align="center">An Edge extension that mixes music from your selected tab with your microphone and sends the result to a call through a virtual audio device.</p>

<p align="center"><a href="https://github.com/danielricartealmeida/TabMix/releases/latest"><img src="assets/tabmix/download-en.svg" alt="Download stable v1.0.0" width="275"></a></p>

<p align="center">Open Assets on the release page to download the extension ZIP. Manual Edge installation; separate virtual audio driver required.</p>

<p align="center"><img src="assets/tabmix/javascript.svg" alt="JavaScript" height="28"> <img src="assets/tabmix/html.svg" alt="HTML" height="28"> <img src="assets/tabmix/edge.svg" alt="Edge" height="28"> <img src="assets/tabmix/mv3.svg" alt="Manifest V3" height="28"> <img src="assets/tabmix/windows.svg" alt="Windows" height="28"></p>

## ✨ Features

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="middle"><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"><br><img src="assets/tabmix/feature-capture.svg" alt="" width="43"><br><strong>Selective capture</strong><br>Only the selected tab, even in the background. Capture continues after closing the panel.<br><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"></td>
    <td width="50%" align="center" valign="middle"><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"><br><img src="assets/tabmix/feature-mix.svg" alt="" width="43"><br><strong>Mix controls</strong><br>Independent voice, sent music, monitoring and master levels. Individual mutes and optional ~12 dB ducking.<br><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="middle"><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"><br><img src="assets/tabmix/feature-headphones.svg" alt="" width="43"><br><strong>Independent monitoring</strong><br>Listen to music on your headphones without voice monitoring. Muting sent music leaves your monitoring audible.<br><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"></td>
    <td width="50%" align="center" valign="middle"><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"><br><img src="assets/tabmix/feature-signal.svg" alt="" width="43"><br><strong>Interface and control</strong><br>Light, dark and automatic themes, peak meters, output compression and locally saved preferences.<br><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"></td>
  </tr>
</table>

<p align="center">No server, npm dependencies or additional TabMix application.</p>

## 🎧 How audio is routed

<p align="center"><img src="assets/tabmix/routing-en.svg" alt="Tab and microphone enter TabMix, music alone goes to headphones, and the mix reaches Discord through the virtual cable." width="100%"></p>

TabMix sends music and voice to the virtual cable. Discord receives the mix as one input, and personal music monitoring is separate. The driver is not bundled with the extension.

## 🚀 Installation and usage

<details>
<summary><strong>1. Install the virtual audio cable</strong></summary>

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

</details>
<details>
<summary><strong>2. Load the extension in Edge</strong></summary>

1. Download the published release ZIP or repository source. Extract it to a permanent folder.
2. Open `edge://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked** and select the folder directly containing `manifest.json` (the **extension** folder in the repository source).
5. Pin TabMix to the extensions bar.
6. Open the panel and click **Authorize microphone and configure**.
7. On the opened page, click **Authorize microphone** and allow Edge to access it.
8. Choose your microphone, **CABLE Input** for the mix and your headphones for monitoring. Choices are saved automatically.

You need a current Edge version with `tabCapture`, `offscreen` and output-device selection. The project uses the stream-capture model available in Chromium 116+. Actual compatibility must be confirmed in the installed Edge version.

</details>
<details>
<summary><strong>3. Put music in the call</strong></summary>

1. Open YouTube Music, choose a playlist and press play.
2. **In that same tab**, click the TabMix icon and then **Capture this tab + voice**.
3. Check the **LIVE** indicator, tab name and meters.
4. In Discord, choose **CABLE Output** as the input.
5. Test with another person and start with the music low. Initial values are voice 70%, music 15%, monitoring 50% and output 80%.
6. Close the panel normally. Capture continues until you click **Stop**, close the tab or close the browser.

To change tabs or devices, stop and start again. Reloading the extension at `edge://extensions` ends the capture and it must be started again. Reopening the browser does not start recording automatically.

Edge stops normal playback from a captured tab, so TabMix provides its own music monitoring. Keep monitoring enabled to continue listening; without it, only the mix is sent to the selected output. Monitoring volume is independent from the music volume sent to Discord.

Losing an audio track also ends the session.

</details>
**Already using TabMix?** See the [update guide](UPDATING.md) to preserve your settings.

## 📚 Additional information

<details>
<summary><strong>🛠️ Settings and troubleshooting</strong></summary>

- **Discord cuts out the music:** disable noise suppression/Krisp, set the input profile to “Studio”, disable automatic gain control and echo cancellation for this input, and adjust manual sensitivity. Use headphones.
- **No headphone audio:** confirm Monitoring is enabled and explicitly select the physical headphones. Stop before changing the destination.
- **Microphone is missing:** use the setup page to authorize it, check Windows/Edge microphone permissions and click Refresh devices.
- **CABLE Input is missing:** confirm the driver installation and restart Edge/Windows as instructed by the manufacturer.
- **Repeated voice or echo:** check the routing table. Do not use Windows Listen to this device on the cable and do not capture a tab containing the call itself.
- **Distorted sound:** lower the channels and master output. The compressor reduces peaks but is not a brickwall limiter.
- **Discord mute silences everything:** expected, because music and voice arrive as one input. To mute only your voice, use TabMix's microphone mute.
- **USB/Bluetooth device disconnected:** stop, refresh devices, select it again and start. Bluetooth profile changes can reduce quality or invalidate the previous selection.
- **Music disappeared after closing the tab:** expected; capture belongs to that tab. Open another tab and start again.

</details>
<details>
<summary><strong>🔒 Privacy and limitations</strong></summary>

TabMix has no analytics, remote service, external scripts or audio upload. The extension sends audio only to the devices you choose; Discord transmits what it receives when you join a call. Permissions are `tabCapture`, `offscreen`, `storage` and `activeTab`. The microphone becomes active in the mix only after you click Start, or briefly while authorizing it in setup. Devices and volumes are stored locally in the extension.

The project does not create its own virtual microphone, include a driver, isolate participants or change Discord settings automatically. Protected content may not allow capture. Final quality also depends on Discord processing, the network and the microphone. Ducking uses a fixed energy threshold, so noise or a quiet microphone may require future calibration.

</details>
<details>
<summary><strong>🧪 Development and validation</strong></summary>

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

</details>
<details>
<summary><strong>🔗 Official references</strong></summary>

- [Microsoft Edge supported APIs](https://learn.microsoft.com/microsoft-edge/extensions/developer-guide/api-support)
- [tabCapture and preserving local playback](https://developer.chrome.com/docs/extensions/reference/api/tabCapture)
- [Offscreen documents](https://developer.chrome.com/docs/extensions/reference/api/offscreen)
- [VB-CABLE](https://vb-audio.com/Cable/)

</details>

---

A personal project by [Daniel Ricarte Almeida](https://github.com/danielricartealmeida), built to bring music and voice together in calls.
