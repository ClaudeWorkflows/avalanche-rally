# Avalanche rally

Drive down a snowy mountain with an avalanche behind you, and reach the tunnel before it reaches you. It runs in a normal browser, with nothing to install, and it has its own level editor inside. Built with Claude and Three.js.

![A red jeep on a snowy mountain road](picture.jpg)

## Play

**[Play it here](https://claudeworkflows.github.io/avalanche-rally/)**

Best on a computer with a keyboard. The first start takes a moment, because the mountain is built on your device.

| Key | What it does |
| --- | --- |
| W A S D or arrows | Drive |
| Space | Handbrake |
| B | Look back |
| C | Change camera |
| R | Back to the road |
| P | Pause |
| M | Sound on or off |

You can pick a jeep, a heavy truck, a motorbike or a snowmobile.

## The workshop

Choose "Open the workshop" to look around the scene freely, move, copy and delete objects, change the snow, the light, the car and the avalanche with sliders, try it with "Test drive", and use it in the race with "Put in game".

## Run it on your own computer

Download the files, open a terminal in the folder and run:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`. You need to be online, because Three.js and the fonts are loaded from the web.

## Credits

**Snow, rocks, clouds and fir branches**
- Photos and scans from [Poly Haven](https://polyhaven.com), CC0.

**Sounds**
- Recordings from [BigSoundBank](https://bigsoundbank.com) by Joseph Sardin and others, and from [Freesound](https://freesound.org), all CC0. The full list with links is in the game's menu under "Sound credits".
- Music played with notes from [VSCO 2 Community Edition](https://github.com/sgossner/VSCO-2-CE) by Versilian Studios.

**Code and fonts**
- [Three.js](https://threejs.org), MIT licence.
- Saira and Saira Extra Condensed, SIL Open Font License.
