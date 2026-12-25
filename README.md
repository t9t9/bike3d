# Bike3D

A first-person downhill bike run through a hillside kampung: 610 metres of stairs, alleys, storm drains, tin roofs, a half-built house and a flooded canal, chasing the rider in front. It runs in your browser. Everything is drawn in real time with WebGPU and WGSL shaders, with no game engine underneath. The town, the bikes and the riders were built in Blender.

**[Play it in your browser](https://t9t9.github.io/bike3d/)** · [Watch the 30-second film](https://t9t9.github.io/bike3d/media/bike3d.mp4) · [Screenshots](#screenshots)

[![The ride from the stairs to the canal](media/preview.webp)](https://t9t9.github.io/bike3d/media/bike3d.mp4)

## Play

**On a computer:** open [t9t9.github.io/bike3d](https://t9t9.github.io/bike3d/) in a recent version of Chrome or Edge, on a machine with a graphics card. The first visit downloads about 115 MB. The game picks a graphics level by itself, and you can change it in **Settings**.

**On a phone or tablet:** open the same address. A lighter version with touch controls starts by itself and downloads about 45 MB, so use Wi-Fi. It needs Chrome on Android 12 or newer, or Safari on iOS 26 or newer.

**Sound:** browsers block sound until you touch the page. Click, tap or press any key once and the music begins.

**What has been tested:** Chrome on Windows with an RTX 5090. The phone version has been tested only on that computer, with a phone's screen size, a phone's WebGPU limits and a slowed-down processor. It has not been tested on a real phone, so its speed there is unknown. When it runs slowly, it lowers the resolution and detail by itself. Add `?mobile=1` or `?mobile=0` to the address to force either version.

## Controls

### Keyboard and gamepad

| | Keyboard | Gamepad |
| --- | --- | --- |
| Pedal | W or ↑ | RT |
| Brake | S or ↓ | LT |
| Steer | A D or ← → | Left stick |
| Hop | Hold Space, then let go | A |
| Flip in the air | W S | Left stick |
| Whip in the air | A D | Left stick |
| One hand off | Q E | LB RB |
| Back on the track | R | Y |
| Pause | Esc or P | Start |
| Hide display, language, mute | H, L, M | |

### Touch

| | |
| --- | --- |
| Steer | Drag anywhere on the left |
| Pedal | Automatic. You can turn this off in Settings |
| Hop | Hold **Hop**, then let go |
| Brake | Hold **Brake** |
| Flip in the air | Pull the stick down or push it up |
| Whip in the air | Push the stick sideways |
| One hand off | Press the hop button again in the air |
| Pause | The two bars at the top right |

## The film

[`media/bike3d.mp4`](https://t9t9.github.io/bike3d/media/bike3d.mp4) is 30 seconds long, 1920 × 1080 at 60 fps, with sound. The game rendered every frame itself. Every shot comes from the same run, steered by the game's demo rider with the tricks set in advance. The phone shot shows the phone version, and all others use the Extreme graphics level.

| Time | Feature |
| --- | --- |
| 0:00 | Title screen |
| 0:03 | Countdown and Hillside Stairs |
| 0:06 | Warung Street |
| 0:09 | Storm Drains |
| 0:12 | Whip and one hand off over the first roof gap |
| 0:15 | Backflip between roofs |
| 0:18 | The Ruin |
| 0:21 | Backflip into the canal |
| 0:24 | Touch controls on a phone |
| 0:27 | Finish and results |

## Screenshots

All captured from the game at 1920 × 1080, or 1080 × 1920 for an upright phone. Select an image to open it at full size.

### The course

| | |
| --- | --- |
| [<img src="media/screenshots/01-stairs.jpg" alt="Hillside Stairs" width="480">](media/screenshots/01-stairs.jpg) | [<img src="media/screenshots/02-street.jpg" alt="Warung Street" width="480">](media/screenshots/02-street.jpg) |
| **Hillside Stairs.** The run starts at the top of a long flight of concrete steps between brick and plaster walls. The bike rattles down every step, and the city waits at the bottom. | **Warung Street.** A wet alley of small shops, laundry and peeling paint. Neighbours stand by and watch you pass. |
| [<img src="media/screenshots/03-storm-drain.jpg" alt="Storm Drains" width="480">](media/screenshots/03-storm-drain.jpg) | [<img src="media/screenshots/04-into-the-light.jpg" alt="Out of the dark" width="480">](media/screenshots/04-into-the-light.jpg) |
| **Storm Drains.** Four concrete pipes with water running down the middle. The bike throws up spray, and every sound echoes off the walls. | **Out of the dark.** The view adjusts to light the way a camera does. Coming out of a pipe, the daylight burns white for a moment and then settles. |
| [<img src="media/screenshots/05-rooftops.jpg" alt="Rooftop Line" width="480">](media/screenshots/05-rooftops.jpg) | [<img src="media/screenshots/06-ruin.jpg" alt="The Ruin" width="480">](media/screenshots/06-ruin.jpg) |
| **Rooftop Line.** Corrugated roofs with gaps between them and the skyline behind. Speed decides whether you reach the next one. | **The Ruin.** A pipe drops you into a half-built house of bare columns, rubble and broken stairs. |
| [<img src="media/screenshots/07-canal.jpg" alt="Canal Run" width="480">](media/screenshots/07-canal.jpg) | |
| **Canal Run.** The last stretch drops into a flooded canal between steep concrete banks. Water sprays off both bikes. | |

### Tricks and scoring

| | |
| --- | --- |
| [<img src="media/screenshots/08-one-hand.jpg" alt="Whip and one hand" width="480">](media/screenshots/08-one-hand.jpg) | [<img src="media/screenshots/09-backflip.jpg" alt="Backflip" width="480">](media/screenshots/09-backflip.jpg) |
| **Whip and one hand.** Turn the bike sideways in the air and take a hand off the bar. Straighten up before you land, or the landing gets sketchy. | **Backflip.** Hold the flip on a big jump and the whole town turns over. Backflips and front flips score the most. |
| [<img src="media/screenshots/10-combo.jpg" alt="Combos" width="480">](media/screenshots/10-combo.jpg) | [<img src="media/screenshots/11-results.jpg" alt="Results" width="480">](media/screenshots/11-results.jpg) |
| **Combos.** Tricks, air time and staying close behind the front rider all score. Chain them within a few seconds and each one is worth more. | **Results.** At the bottom, your time, tricks and a clean run add up to a bronze, silver or gold medal. |

### Screens and settings

| | |
| --- | --- |
| [<img src="media/screenshots/12-title.jpg" alt="Title screen" width="480">](media/screenshots/12-title.jpg) | [<img src="media/screenshots/13-settings.jpg" alt="Settings" width="480">](media/screenshots/13-settings.jpg) |
| **Title screen.** The front rider looks back and waits for you. Start a ride, or watch a demo ride first. | **Settings.** Choose the graphics level, set the music and effects volume, and turn the riding assist and camera shake on or off. |
| [<img src="media/screenshots/14-korean.jpg" alt="English and Korean" width="480">](media/screenshots/14-korean.jpg) | |
| **English and Korean.** Switch between English and Korean at any time with the buttons at the top right. | |

### On a phone

| | |
| --- | --- |
| [<img src="media/screenshots/15-phone.jpg" alt="Touch controls" width="480">](media/screenshots/15-phone.jpg) | [<img src="media/screenshots/16-phone-upright.jpg" alt="Upright" width="270">](media/screenshots/16-phone-upright.jpg) |
| **Touch controls.** Drag on the left to steer, and hop and brake on the right. The buttons change in the air: Hop becomes One hand. | **Upright.** The layout also fits a phone held upright, so you can play with two thumbs. |

## Credits

Music: "Ride That Train" by &lt; e s c p &gt; (https://escpmusic.itch.io/urbanarium), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Changes: cut, rearranged, looped and mixed with an added gamelan part. If you share a recording in which the music can be heard, include this credit.

Shoes made from "TERREX FAST X GTX" and "TERREX FAST R", Google Scanned Objects. Copyright 2020 Google LLC. Licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Changes: simplified, brand marks removed, textures baked again and recoloured.

The front rider's face and the onlookers come from the [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox) (MIT). Sounds from [Freesound](https://freesound.org) and surfaces, plants and objects from [Poly Haven](https://polyhaven.com) and [ambientCG](https://ambientcg.com) are CC0. The typeface is a renamed subset of [Pretendard](https://github.com/orioncactus/pretendard) (SIL OFL 1.1). Models are unpacked with [meshoptimizer](https://github.com/zeux/meshoptimizer) (MIT).

The full notices are in [licenses.txt](licenses.txt). This repository holds the built game, not its source code.
