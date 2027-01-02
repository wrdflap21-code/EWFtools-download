<p align="center"><img src="assets/banner-ewf.svg" alt="EWFtools: Edit Work Flow tools for After Effects" width="860"></p>

<p align="center">
  <a href="https://github.com/wrdflap21-code/EWFtools-download/raw/main/EWFtools-Setup.exe"><img src="assets/download.svg" alt="Download the EWFtools installer for Windows" width="260"></a>
  &nbsp;
  <a href="https://ko-fi.com/s/af734327c8"><img src="assets/buy-key.svg" alt="Buy a Pro key on Ko-fi" width="170"></a>
</p>

<p align="center">
  <b>EWF</b> = <b>E</b>dit <b>W</b>ork <b>F</b>low &nbsp;·&nbsp; English, Português, Español &nbsp;·&nbsp; Windows &nbsp;·&nbsp; After Effects 2020+
</p>

> **Windows only.** EWFtools works on Windows 10 and 11 (64-bit). There is no macOS or Linux version.

EWFtools is an After Effects panel made for anime editors. It cleans up a clip, adds the frames it is missing, makes it sharper, relights it and cuts the character out, all without leaving After Effects. Dead Frames, Interpolate up to 4× and Relight in Light mode are free. The rest needs a Pro key.

## Tools

<p align="center"><img src="assets/tools.svg" alt="The EWFtools tools" width="860"></p>

| | What it does | Free | Pro |
|---|---|:---:|:---:|
| **Dead Frames** | removes repeated frames, measuring only the character. Frames where only the camera moves are removed too | ✔ | ✔ |
| **Interpolate** | creates in-between frames, up to 4×, keeping transparency | ✔ | ✔ |
| **Interpolate Max** | above 4×, up to 16×, with a mode made for anime, RIFE 4.26 for less ghosting, a mask that guides the character and an even pace for slow motion | | ✔ |
| **Upscale** | raises the resolution, up to 8× | | ✔ |
| **Relight Light** | puts new light in the scene, with over 100 shadow shapes. Runs on any PC, no graphics card needed | ✔ | ✔ |
| **Relight** | Normal mode, with finer volume from the graphics card, and a 3D camera that moves through the lit scene | | ✔ |
| **Parallax** | splits an image into layers and moves a 3D camera in After Effects, with keyframes | | ✔ |
| **3D Depth** (beta) | makes a stable depth map video of your clip and puts it on the timeline | | ✔ |
| **Smart Mask** (beta) | click the character and get a cutout matte for the whole clip, sent to After Effects as a new comp with a Luma Matte | | ✔ |

**Best order:** Dead Frames, Relight, Interpolate, then Upscale. Interpolate before you upscale: after the upscale the clip is too big to interpolate.

## The panel

<table align="center">
  <tr>
    <td align="center"><img src="assets/win-home.png" alt="The panel home with every tool (Pro)" width="270"><br><sub><b>Home</b>: every tool in one place (without a key, only the free ones show)</sub></td>
    <td align="center"><img src="assets/win-dead.png" alt="Dead Frames removing repeated frames" width="300"><br><sub><b>Dead Frames</b>: clip, range and detection</sub></td>
    <td align="center"><img src="assets/win-themes.png" alt="The panel home, switching between three of its themes" width="270"><br><sub><b>Themes</b>: pick your look</sub></td>
  </tr>
</table>

- **Themes:** pick the look in Settings, including one with your own background photo.
- **Tool search:** open the **+** menu and type the tool name. Main tools and Extras are grouped.
- **Prepare clip:** run several steps in one go with a preset, from the top of the home screen.
- **Pack your keys:** marked the Time Remap keys by hand? Dead Frames has a button that packs them one per frame, like its own result.
- **Library:** find the videos you made and clear the cache.
- **Diagnostics:** Settings has a check that tells you what is wrong, with a report you can copy for support.

## What's new

| Version | What changed |
|---|---|
| **1.9.12** | Fixes a false antivirus alarm that blocked the installer. |
| **1.9.11** | When an error appears in Relight, Parallax or Smart Mask, you can now send it to support with one button. |
| **1.9.10** | Relight repairs a missing library in more cases, and shows the reason if it cannot. |
| **1.9.9** | Interpolation is faster with the same quality. Relight now repairs itself if a library is missing on your PC. |
| **1.9.8** | Relight, 3D Camera, Parallax and Smart Mask now show a timer while they work, and how long it took when they finish. |
| **1.9.7** | Relight (Normal mode) on AMD Radeon cards is now much faster, with the same image quality. |
| **1.9.6** | If the chosen layer changed (a Pre-compose, for example), the panel now warns you before starting instead of only at the end. A rendered composition now keeps the same length as the original layer. |
| **1.9.5** | The Buy a key button in the panel and in the installer now opens the EWFtools page, right at the Free and Pro plans. |
| **1.9.4** | When an error shows up you can send it to support with one click (your Discord @ is required). Fixes the 'too few frames' interpolation error. Updated graphics card list in Settings, now with GTX 1650 and 1660. |
| **1.9.0** | **Relight** in Light mode is now free and runs on any PC. New Relight editor with a keyframe timeline, a speed graph, more light presets and over 100 shadow shapes, plus a 3D camera (Pro, uses the Parallax models). Normal mode is faster with the same quality. **Parallax** camera has keyframes. **Smart Mask** has a new window and is faster. **3D Depth** has a Video mode. Every result goes to a single folder that you choose, and a Windows notification tells you when a tool finishes. Without a key, only the free tools are shown. |
| **1.8.45** | The **installer** has a new look. Relight, Parallax and Smart Mask now install and are removed separately, so you download only what you use. A new After Effects tab shows the versions on your PC and lets you choose where the panel appears. What's new is grouped by tool, with pictures that open large when you click them. |
| **1.8.44** | **Interpolate** has a new 3-step tab. *Guide with the mask* moves the character apart from the background to reduce ghosting, and *Even pace* creates more frames where the motion is bigger, for smoother slow motion (both Pro). Scene changes cut straight in every model, and a notice tells you when the clip is too large for your graphics card. The **Dead Frames** result becomes the chosen clip in the other tabs. **Upscale** is simpler, without the single-frame preview. Choose the clip once and every tab uses it, in all themes. Fixes: the tutorial shows again in every tab, results keep the width of clips with non-square pixels, and the Smart Mask really stops when you cancel it. |
| **1.8.43** | Better Smart Mask in Anime mode: more covered gaps between hair and fingers open and stay open from frame to frame, fewer lost strands and leftovers from other frames. Generating the matte takes longer than before. |
| **1.8.42** | The installer has a short logo animation on start and blue icon backgrounds. |
| **1.8.41** | The installer is now blue. The Open editor button has no shadow. |
| **1.8.40** | New **EWF 2** theme: step-by-step home, one clip for the whole panel, a new Library with small cards and the cache on top. Blue is now the default color. Diagnostics checks appear one by one. |
| **1.8.39** | The + menu has a search box and groups (Main and Extras). Fixed an error when interpolating a clip whose composition frame rate was already very high. |
| **1.8.38** | Dead Frames now ignores camera moves, so frames where only the camera drifts are removed. New button to pack the Time Remap keys you marked by hand, one per frame. |
| **1.8.37** | Sound when a tool finishes (can be turned off in Settings). Clip thumbnail also in Upscale, Interpolate, Relight and 3D Depth. |
| **1.8.36** | New editor layout with tool descriptions and step-by-step Smart Mask. Smart Mask places the cutout on top of the clip, in the same composition. |
| **1.8.35** | Go back to the previous version from the Updates tab. Errors have a Copy report button for support. |

The full list is in the panel (**Updates**) and in the installer (**What's new**).

## Install

<p align="center"><img src="assets/win-installer.png" alt="The EWFtools installer" width="640"></p>

1. Download `EWFtools-Setup.exe` and run it. It is not code-signed, so Windows may show "Windows protected your PC": click **More info**, then **Run anyway**.
2. Choose what to install and click **Install**. Each tool can be installed on its own, and models are downloaded from their authors' own addresses.
   - More than one After Effects? Open the **After Effects** tab and choose where the panel appears. After Effects 2020 and 2021 get their own copy of the panel. 2019 and older are listed as not compatible.
3. Restart After Effects and open **Window > Extensions > EWFtools**.

To free disk space later, click **Remove models** in the installer or in the panel's Install tab. You can download them again at any time.

## Requirements

| | |
|---|---|
| System | Windows 10 or 11, 64-bit (Windows only, no macOS or Linux) |
| After Effects | 2020 or newer (built on 2027, also tested on 2020) |
| Disk | about 1 GB for the free setup, up to about 20 GB with every Pro model |
| Download per tool | Relight Light 60 MB, Smart Mask 1.1 GB, Parallax 2 GB, Relight 4.1 GB. The last three and Interpolate Max share an AI engine of 4.5 GB, downloaded once |
| Relight Light | any PC, no graphics card needed |
| Interpolate (standard RIFE) and Upscale | any graphics card with Vulkan, GTX included |
| Relight (Normal), Parallax and Smart Mask | NVIDIA RTX or GTX 16 series (GTX 10 and older are not supported), or AMD Radeon RX 7000 and 9000. Tested on the RX 7800 XT and RX 7600; the other AMD cards should work, but have not been tested yet. Relight runs much faster on AMD in Normal mode since 1.8.22 |
| Interpolate Max | NVIDIA, or AMD Radeon RX 9070 / 9060 XT / 7900 / 7800 XT / 7700 / 7650 / 7600 with an up-to-date driver (tested on the RX 7800 XT and RX 7600) |

## Getting Pro

1. Copy your **PC code** from the installer or from the panel (Settings > Key).
2. Buy a key at [ko-fi.com/s/af734327c8](https://ko-fi.com/s/af734327c8) and send the PC code with your purchase.
3. Paste the key you receive and click **Activate**.

The key is tied to your PC and keeps working after you reformat it. Keep it somewhere safe.

## Questions

<details>
<summary><b>Windows says "Windows protected your PC". Is it safe?</b></summary>

The installer is not code-signed, so Windows shows that warning for any new program. Click **More info**, then **Run anyway**.
</details>

<details>
<summary><b>I can't find the panel in After Effects.</b></summary>

Restart After Effects after installing, then open **Window > Extensions > EWFtools**.
</details>

<details>
<summary><b>Something doesn't work. What do I do?</b></summary>

Open **Settings > Diagnostics** in the panel. It checks the usual problems and lets you copy a report to send with your question.
</details>

<details>
<summary><b>Do I lose my key if I reformat my PC?</b></summary>

No. The key is tied to your PC and keeps working after you reformat it. Keep it somewhere safe.
</details>

<details>
<summary><b>How do I free disk space?</b></summary>

Click **Remove models** in the installer or in the panel's Install tab. You can download them again whenever you want.
</details>

## Updates

The panel tells you when a new version is out: click **Update** and restart After Effects if it asks. The installer updates itself too. If a new version gives you trouble, you can go back to the previous one from the **Updates** tab. Your models and key stay as they are.

## License

Free to use, not open source. See [LICENSE](LICENSE). Third-party components keep their own licenses, listed in [THIRD_PARTY.md](THIRD_PARTY.md).
