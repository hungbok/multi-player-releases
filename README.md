# MultiPlayer

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/icon.png" width="112" alt="MultiPlayer"></p>

[Download](https://github.com/hungbok/multi-player-releases/releases/latest) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

Shows two to eight videos at once, all of them on **exactly the same frame**. For Windows. Made for comparing an encode with its source, and for finding out where and how two versions of a video differ. By **HungBok**.

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/main-en.png" width="820" alt="The MultiPlayer window"></p>

## What it does

- **Never apart**: all videos are drawn in one go. When one of them is not ready, all of them wait: playing may get slower, but the videos do not drift. They are matched by **time** or by **frame number**, also with different or variable frame rates.
- **Drag and drop**: dropped on a video, a file replaces it; dropped at an edge of the window or between two videos, it gets a new place there (up to eight). Left, right, above or below: that is how you arrange them, and the place is shown before you let go. Drag a name to move a video, drag the lines between them to change their sizes.
- **Three views**: side by side; two videos in one picture, divided by a line; or one at full size, switched with the number keys. Zooming and moving apply to all videos alike.
- **Difference**: only what differs from the reference lights up, amplified 1 to 32 times, in its colours or as a heat map.
- **Scenes**: compares two videos from beginning to end the way two versions of a text are compared: which part is **the same** as which, what was **added**, **removed**, put in **another place** or **changed**. A list shows the times and small pictures of every part, and a map below joins the same scenes of both videos with ribbons. Click a part or press `N` to go there. Small changes, such as one word of a subtitle, are told apart from mere loss of quality.
- **The same scenes side by side**: versions with scenes missing or moved still play scene by scene. Where one video lacks a scene, it stays empty and waits.
- Comparing happens in the background. It goes on while you play, move and open other videos, and the results are kept for the next time.
- **In numbers**: PSNR and SSIM of every frame (brightness, measured the way FFmpeg does), frame type (I/P/B) and size, bit rate.
- **Alone and together**: every video has a bar of its own that takes it alone to another scene. The distance that comes about is kept when the bar for **all** moves everything. Hold `Shift` while dragging, or use the wheel, to go by single frames; **Line up all** takes it back.
- **Hide the controls**: `H` leaves nothing but the videos, and pictures saved then show nothing else either. `Ctrl+Shift+S` saves without controls at any time.
- **Keys of your own**: every key can be changed or added to under **Keys** in the settings.
- Repeat a part, 0.1× to 4× speed, choose which video and audio track to hear, save the view or a frame as PNG, full screen.
- MP4, MKV, MOV, AVI, WebM, TS and whatever else FFmpeg reads; H.264, HEVC, AV1, VP9, ProRes and more. Decoded by the graphics card, or by the processor where the card cannot. HDR is adapted to normal screens.
- **Goes on where you left**: the videos and their position, size and place of the window, sizes of the videos and every setting are the same the next time.
- English, Korean, Japanese, Simplified and Traditional Chinese.

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/scenes-en.png" width="820" alt=""></p>

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/split-en.png" width="820" alt=""></p>

## Installing

1. Windows 10 (1809) or 11, 64-bit.
2. Get `MultiPlayer-Setup-x.y.z.exe` from [Releases](https://github.com/hungbok/multi-player-releases/releases/latest) and run it. It installs for the current user and needs no administrator.
3. It is not code-signed, so SmartScreen may ask: **More info → Run anyway**. Only use files from this page.

## Updates

At the start and every four hours the program looks for a new version and fetches it from this page ahead of time (can be turned off). Click **Restart to update** at the top of the window, or just go on: it is installed quietly when you close the program. Downloads are checked with SHA-256.

## Keys

As they come with the program. **Settings → Keys** changes them.

| Key | Does |
| --- | --- |
| `Space` | Play / pause |
| `← →` | 1 frame (Shift 10 frames, Ctrl 5 seconds) |
| `1 … 8, Tab` | Choose a video |
| `Q / W / E` | Side by side / split / one |
| `D` | Difference from the reference |
| `A, N, Shift+N` | Compare the scenes, next difference, previous one |
| `S` | Play the same scenes side by side |
| `R` | Chosen video becomes the reference |
| `, .` | Move only the chosen video by a frame |
| `T` | Match by time / by frame |
| `B` | A bar for every video, on / off |
| `Wheel, Z, 0` | Zoom, actual size, fit |
| `[ ] \` | Start and end of a part, none |
| `I` | Video information |
| `Ctrl+G` | Go to a time or a frame |
| `Ctrl+S` | Save a picture (`Ctrl+Shift+S`: without controls) |
| `H` | Hide the controls (`Esc` brings them back) |
| `F11` | Full screen |

## Privacy

Videos never leave your PC. The only connection to the internet is the check for updates, which reads one small file from GitHub; as with any download, GitHub can see your IP address. Settings are kept in `%APPDATA%\MultiPlayer`. The results of comparing scenes are kept in `%LOCALAPPDATA%\MultiPlayer` and can be deleted in the settings.

## Good to know

- Several 4K videos take a lot of graphics memory. While the graphics card is busy with something else, turning off hardware decoding or choosing another card in the settings can be faster.
- Scenes are compared by their brightness. A change of colour alone can be missed, and versions cropped differently, such as without their black bars, may not be recognised as the same.
- Videos of another size are compared at the size of the reference.
- Dolby Vision data is not used, so videos in profile 5 show wrong colours.
- The licences of the open source software inside are in `THIRD-PARTY-NOTICES.txt` in the program folder.
