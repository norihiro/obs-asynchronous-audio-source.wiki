## How to use this plugin

Add a source `Asynchronous Test Audio` to your scene.

## Injecting variation of the clock
### Slower/faster clock
- To simulate slower clock, set negative value to `Skew`.
- To simulate faster clock, set positive value to `Skew`.

### How many glitches are expected.
Roughly 15 glitches within a minutes if you set `Skew` to `-4500 ppm`.
I suggest to set more than 1000 ppm for easier smooth debugging.

## Examples
### Slower clock
| Property | Settings |
| -- | -- |
| Frequency left | 442 Hz |
| Frequency right | 442 Hz |
| Skew | -4540 ppm |

It causes a silence for roughly 22 ms.
![glitch-442Hz-slow](https://user-images.githubusercontent.com/780600/156584790-6f030cc9-35cb-497a-bfc1-dddb34167d0f.png)

### Faster clock
| Property | Settings |
| -- | -- |
| Frequency left | 442 Hz |
| Frequency right | 442 Hz |
| Skew | -4540 ppm |

it causes a jump of the audio, maybe a log of frames are dropped.
![glitch-442Hz-440Hz-fast](https://user-images.githubusercontent.com/780600/156585684-055942c9-f66d-4eb3-b61f-ad865f53def1.png)

## Limitations
- If you change `Sampling frequency`, you need to restart to see proper log messages.
