# Octant examples

Ready-made examples for [Octant](https://github.com/Octant-dev/Octant), a learning
project: a desktop application that displays telemetry. Each example is a
recording with a 3D scene and a workspace that spreads its data over several pages.

Everything here is simulated. Nothing was measured on a real vehicle.

![The orbital mission just after launch](pictures/mission-launch.png)

## Open an example

1. Download a zip file from the [Releases](../../releases) page and unpack it.
2. Start Octant and drop the `.octant` file on its window.
3. Press **Play**, or the space bar. The arrows at the top right turn the pages.

Keep the files of an example in one folder: the workspace finds the others there.

## What there is

| File | Example | Length | Pages |
|---|---|---|---|
| `octant-mission.zip` | **Orbital mission**: a rocket launches a spaceplane, which returns and lands on a runway | 65 min | 12 |
| `octant-small-examples.zip` | **Kestrel flight**: a rocket climbs to 80 km and lands on another pad | 6 min | 4 |
| `octant-small-examples.zip` | **Petrel flight**: an uncrewed aircraft flies a round of 700 km | 36 min | 4 |
| `octant-small-examples.zip` | **Magpie drive**: a rover goes round a yard and backs into its dock | 75 s | 3 |

Unpacked, the mission takes about 430 MB and the small examples about 36 MB. The
mission has three recordings: the rocket's computer, the spaceplane's computer, and
what the simulator knows to be true.

![The spaceplane's control surfaces, commanded and measured](pictures/mission-surfaces.png)

| Kestrel | Petrel | Magpie |
|---|---|---|
| ![The rocket Kestrel in flight](pictures/kestrel.png) | ![The aircraft Petrel in flight](pictures/petrel.png) | ![The rover Magpie in its yard](pictures/magpie.png) |

## Where the data comes from

The simulators, flight computers and scenes are part of Octant, in its
[`flight`](https://github.com/Octant-dev/Octant/tree/develop/flight) folder, which
says what was simulated and how. The script `tools/samples/scenes.sh` there makes
these files.

The shape of the spaceplane follows NASA's published drawings of the HL-20. Many
other values are estimates. NASA does not endorse this project.

The spaceplane is modelled on Dream Chaser from published data. Dream Chaser is a
trademark of Sierra Space. This project is not affiliated with or endorsed by
Sierra Space.

## License

Copyright (c) 2026 Arturo de los Rios. Licensed under either the
[MIT license](LICENSE-MIT) or the [Apache License, Version 2.0](LICENSE-APACHE),
at your option.
