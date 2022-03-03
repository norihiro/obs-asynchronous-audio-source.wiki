## How to use this plugin

Add a source `Asynchronous Test Audio` to your scene.

## Injecting variation of the clock
### Slow clock
To simulate slower clock, set negative value to `Skew`.
![glitch-442Hz-slow](https://user-images.githubusercontent.com/780600/156584790-6f030cc9-35cb-497a-bfc1-dddb34167d0f.png)

### Faster clock
To simulate faster clock, set positive value to `Skew`.

### How many glitches are expected.
Roughly 15 glitches within a minutes if you set `Skew` to `-4500 ppm`.

## Limitations
- If you change `Sampling frequency`, you need to restart to see proper log messages.
