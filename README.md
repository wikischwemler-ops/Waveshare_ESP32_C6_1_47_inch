# Waveshare ESP32-C6 1.47"

Contains **Flitz hüpft** (Flitz hops), a small jump'n'run for the Waveshare ESP32-C6-LCD-1.47 (172 × 320, RGB LED). Flitz runs through a random world by itself, the BOOT button makes it jump. The high score is kept after switching off.

## Key points

- **Short press:** small jump, **hold:** high jump
- Coin 10 points, spiked ball from above 25 points, every metre 1 point
- LED: yellow = coin, green = hit, red = game over

## Build and flash

With PlatformIO (pioarduino, Arduino-ESP32 3.3):

```
pio run -t upload
```

If the upload does not start: hold BOOT, press RESET briefly, release BOOT.

| Function | GPIO |
|---|---|
| LCD MOSI / SCLK | 6 / 7 |
| LCD CS / DC / RST | 14 / 15 / 21 |
| Backlight | 22 |
| RGB LED | 8 |
| BOOT button | 9 |

Branch names have two levels, e.g. `feat/flitz-huepft`; switch on the check once per clone with `tools\git_hooks_einrichten.bat`.
