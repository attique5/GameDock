<p align="center"><img src="docs/banner.svg" alt="GameDock: all your games, one screen" width="100%"></p>

GameDock is a full-screen game launcher for Windows. It finds the games on your PC, fetches their artwork, and starts them from one place with a keyboard, mouse or controller.

<p align="center">
  <a href="https://github.com/attique5/GameDock/releases/latest"><b>Download for Windows</b></a> &nbsp;|&nbsp; <a href="#video">Watch the video</a> &nbsp;|&nbsp; <a href="#features">Features</a> &nbsp;|&nbsp; <a href="#screenshots">Screenshots</a>
</p>

![GameDock demo](docs/demo.gif)

## Features

- **Finds your games by itself:** Steam, Epic Games, EA, Ubisoft, Xbox, Rockstar, GOG, Battle.net, Riot, and offline games on every drive.
- **Add anything else:** pick an `.exe`, scan a whole folder, or search the Steam store.
- **Artwork included:** covers, 4K backgrounds, logos, screenshots and trailers from Steam. Games that are not on Steam get generated art, or you can use your own images.
- **Animated throughout:** WebGL artwork transitions, parallax, cover-to-page morphs and a launch screen. All of it can be turned off.
- **Play time and average FPS:** Steam play time is read from Steam, other games are timed by GameDock. FPS is recorded while [RTSS](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/) is running.
- **Save backups:** saves are copied after you play, the last 10 versions of each game are kept, and any of them can be restored.
- **Your screenshots:** pictures taken with Steam, NVIDIA, AMD or the Windows Game Bar appear on the game page.
- **Updates inside the app:** GameDock tells you when a new version is out and installs it when you click Update.
- **Controller support**, dark, light, black and game-coloured themes, accent colours, favourites, search, stats and power options.

## Install

1. Download **GameDock-Setup.exe** from the [latest release](https://github.com/attique5/GameDock/releases/latest).
2. Run it. The setup is not code signed, so Windows SmartScreen may show a warning. Choose **More info**, then **Run anyway**.
3. Click **Install**, then **Open GameDock**. Your installed games appear by themselves.

![Setup](docs/setup.gif)

You need Windows 10 or 11, 64-bit. No administrator rights are needed. To remove GameDock, go to Windows **Settings > Apps > Installed apps**.

## How to use it

- **Play:** choose a game with the arrow keys, press Enter to open its page, then Enter again to play.
- **Add an offline game:** press **+** at the top, choose **Offline or custom game**, and pick its `.exe`. To add many at once, choose **Folder of offline games**.
- **Fix artwork or a name:** open the game, press the **three dots**, then **Change artwork** or **Rename**.
- **Restore a save:** open the game, press the **three dots**, then **Save backups**. If no save folder was found, choose it there once.
- **Change the look:** open **Settings** for theme, accent colour, animations, trailers and sounds.

## Video

https://github.com/user-attachments/assets/6f356776-42b3-4ee6-83d5-a15d71edbb29

## Screenshots

| Home | Library |
| --- | --- |
| ![Home](docs/home.jpg) | ![Library](docs/library.jpg) |
| **Game page** | **Stats** |
| ![Game page](docs/game.jpg) | ![Stats](docs/stats.jpg) |
| **Launchers** | **Light theme** |
| ![Launchers](docs/launchers.jpg) | ![Light theme](docs/light.jpg) |

Play time and FPS in these images are sample data.

## Controls

| | Keyboard | Controller |
| --- | --- | --- |
| Move | Arrow keys | D-pad or left stick |
| Select | Enter | A |
| Back | Esc | B |
| Play | Enter on Play | X |
| Favourite | | Y |
| Switch tab | Ctrl+Tab | LB / RB |
| Search | Start typing | |
| Full screen | F11 | |
| Show or hide GameDock | Ctrl+Alt+G | |

## Privacy

Your library and settings are in `%APPDATA%\GameDock`. Save backups stay on your PC, in the folder shown in Settings. GameDock contacts only Steam's public store servers, to look up games and download artwork, and GitHub, to look for new versions.

Game names, logos and artwork belong to their owners. GameDock is not affiliated with Valve or any other store.
