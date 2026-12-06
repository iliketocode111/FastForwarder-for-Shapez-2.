# FastForwarder

Version 1.1.0. This mod sets the global Shapez 2 simulation speed and runs
bounded sequential simulation substeps for accelerated throughput.

## Requirements

- Shapez 2.
- Shapez Shifter `^1.3.0` (manifest dependency `steam:3542611357`).
- Shapez Shifter dependencies: MonoMod.RuntimeDetour `^25.2.3` and
  AssimpNet `4.*.*`. Install these separately; they are not included here.

No separate FastForwarder configuration file is required.

## Installation

1. Download `FastForwarder.zip`.
2. Open your Shapez 2 mods folder:

   `%USERPROFILE%\AppData\LocalLow\tobspr Games\shapez 2\mods`

3. Extract the ZIP into the `mods` folder.
4. If Windows creates two `FastForwarder` folders, delete the **outer folder layer** so that only one `FastForwarder` folder remains.
5. Make sure the final structure looks like this:

```text
mods/
└── FastForwarder/
    ├── FastForwarder.dll
    └── manifest.json
```

6. Install the required dependencies.
7. Launch Shapez 2!

## Controls

Open the in-game debug console and enter:

```text
fastforwarder <multiplier>x
```

The multiplier must be a positive finite number from 1 to 1000; decimal values
use a period and the `x` suffix is case-insensitive. Examples:

```text
fastforwarder 1x
fastforwarder 2x
fastforwarder 10x
fastforwarder 30x
fastforwarder 1000x
```

The selected speed is applied on the next game tick. Processing is limited to
8 simulation steps per rendered frame and a 10-second backlog; when the backlog
limit is reached, new accelerated time is rejected with a warning. CPU
performance and game modes such as pause, single-step, or AlwaysLowUPS can limit
throughput.
