<p align="center">
  <img src="screenshot/banner-readme.png" alt="Hours, a PineLoader mod" width="960">
</p>

<p align="center">
  <a href="https://github.com/EuroCent82/Hours">GitHub</a>
  &nbsp;·&nbsp;
  <a href="#hours">Hours</a>
  &nbsp;·&nbsp;
  <a href="#install">Install</a>
  &nbsp;·&nbsp;
  <a href="#author">Author</a>
</p>

<p align="center">
  A PineLoader mod for Pionero Capital.<br>
  Opening hours and the linked staff times can follow the game, a custom span, or stay open.<br>
  Day cycle and sleep stay as the game set them.
</p>

<p align="center">
  <a href="https://github.com/EuroCent82/Hours"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-EuroCent82%2FHours-245C48?style=flat-square"></a>
  <a href="LICENSE"><img alt="Apache License 2.0" src="https://img.shields.io/badge/license-Apache%202.0-D5B41A?style=flat-square"></a>
  <a href="https://github.com/EuroCent82/PineLoader/releases/latest"><img alt="PineLoader 1.1.0-alpha" src="https://img.shields.io/badge/PineLoader-1.1.0a-04221a?style=flat-square"></a>
  <img alt="Version 1.0.0" src="https://img.shields.io/badge/version-1.0.0-245C48?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/EuroCent82/Hours/releases/latest"><img alt="Download 1.0.0" src="https://img.shields.io/badge/download-1.0.0-D5B41A?style=flat-square"></a>
</p>

The loader is [PineLoader 1.1.0-alpha](https://github.com/EuroCent82/PineLoader/releases/latest). The same guide is on [PineLoader.dev](https://pineloader.dev). This repository holds the Hours release.

## Hours

`Config\Hours.ini` has three modes. `Standard` leaves the game’s own hours. `Custom` uses `Start` and `End` as `HH:mm`. `End` is exclusive. `AlwaysOpen` keeps customers able to enter. Hours across midnight are allowed, for example `Start=20:00` and `End=06:00`. Staff stay while the building is open and leave when it closes.

```ini
[Settings]
Enabled=true
Running=true
Mode=Standard
Start=08:00
End=18:00
Allow=Log,JavaAgent
```

## Install

Install PineLoader first, then Hours. The same steps are in [instructions.txt](instructions.txt).

### PineLoader

1. Download [PineLoader 1.1.0-alpha](https://github.com/EuroCent82/PineLoader/releases/latest). The file is `PineLoader-1.1.0-alpha-win-x64.zip`.
2. Unpack it into a folder named `PineLoader` next to the game, so the program is `Pionero Capital\PineLoader\PineLoader.exe`.
3. Close the game and start `PineLoader.exe` once. The loader saves the official file as `PioneroCapital-Win64-Game.exe` and points `PioneroCapital-Win64-Shipping.exe` at itself.
4. Leave the Steam launch options empty. **Play** in Steam starts PineLoader first.

### Hours

1. Download [Hours 1.0.0](https://github.com/EuroCent82/Hours/releases/latest). The file is `Hours-1.0.0.zip`.
2. Copy the `Hours` folder from that zip into `PineLoader\Mods`. The files are `Hours.dll` and `hours-agent.jar`.
3. Start the game through PineLoader. The loader writes `Config\Hours.ini` when that file is missing.

## Author

EuroCent82. The site is [PineLoader.dev](https://pineloader.dev). PineLoader is [release 1.1.0-alpha](https://github.com/EuroCent82/PineLoader/releases/latest).

## License

Apache License 2.0. The full text is in [LICENSE](LICENSE).
