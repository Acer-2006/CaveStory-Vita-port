# CaveStory-Vita-port by Acer-2006
A fan port of CaveStory+ 
Cavestory + Steam support is planned in the future after the GOG version is ported
## Installation

After you copy the GOG PC files, the folder structure should look like this:

```
ux0:
└── data
    └── CSPLUSVITA
        ├── data            ← the GOG "data" folder, copied as is
        │   ├── base
        │   ├── Christmas
        │   ├── CurlyStory
        │   └── ...         (everything else that was in it)
        └── profile.dat     ← only if you brought your PC save
```

The most common mistake is getting the folder depth wrong. The game looks for the `base` folder at exactly `ux0:data/CSPLUSVITA/data/base`. If you copy only what's inside `data` (so `base` lands directly in `CSPLUSVITA`), or end up with `data/data/data`, the game will close as soon as you start it. If that happens, open `ux0:data/CSPLUSVITA/log.txt` in VitaShell. The first line shows where the game looked for its data.

The most common mistake is getting the folder depth wrong. The game looks for the base folder at exactly ux0:data/CSPLUSVITA/data/base. If you copy only what's inside data (so base lands directly in CSPLUSVITA), or end up with data/data/data, the game will close as soon as you start it. If that happens, open ux0:data/CSPLUSVITA/log.txt in VitaShell. The first line shows where the game looked for its data.
