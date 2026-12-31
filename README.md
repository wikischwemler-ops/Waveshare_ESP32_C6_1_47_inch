# Waveshare ESP32-C6 1.47"

Enthält **Flitz hüpft**, ein kleines Jump'n'Run für das Waveshare ESP32-C6-LCD-1.47 (172 × 320, RGB-LED). Flitz läuft von allein durch eine zufällige Welt, gesprungen wird mit der BOOT-Taste. Der Rekord bleibt nach dem Ausschalten erhalten.

## Spielen

- **Kurz tippen:** kleiner Sprung, **halten:** hoher Sprung
- Münze 10 Punkte, Stachelkugel von oben 25 Punkte, jeder Meter 1 Punkt
- LED: gelb = Münze, grün = Treffer, rot = Game Over

## Bauen und Flashen

Mit PlatformIO (pioarduino, Arduino-ESP32 3.3):

```
pio run -t upload
```

Startet der Upload nicht: BOOT gedrückt halten, kurz RESET drücken, BOOT loslassen.

| Funktion | GPIO |
|---|---|
| LCD MOSI / SCLK | 6 / 7 |
| LCD CS / DC / RST | 14 / 15 / 21 |
| Hintergrundlicht | 22 |
| RGB-LED | 8 |
| BOOT-Taste | 9 |

Branch-Namen zweistufig, z. B. `feat/flitz-huepft`; Prüfung einmal je Klon mit `tools\git_hooks_einrichten.bat` einschalten.
