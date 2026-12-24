# Kesselkick

3D-Autofußball für den Browser. Das ganze Spiel steckt in `index.html`: eigene Starrkörperphysik mit 120 Hz, Three.js per CDN, sonst keine Dateien.

## Starten

`index.html` im Browser öffnen. Getestet ist nur Chromium (Basis von Chrome und Edge); Firefox und Safari sind ungetestet. Beim Start wird eine Internetverbindung zu `cdn.jsdelivr.net` gebraucht.

## Steuerung (alles frei belegbar)

| Aktion | Tastatur/Maus | Gamepad |
|---|---|---|
| Gas / Rückwärts | W / S | RT / LT |
| Lenken, Gieren | A / D | linker Stick |
| Nase runter / hoch (Luft) | W / S | linker Stick |
| Springen, Doppelsprung, Flip | Leertaste oder rechte Maustaste | A |
| Boost | linke Maustaste oder K | B |
| Powerslide, in der Luft Rollen | Shift links oder L | X |
| Rolle links / rechts | Q / E | LB / RB |
| Ballkamera | F | Y |
| Blick zurück | C | R3 |
| Tabelle | Tab | Zurück |
| Pause | Esc | Start |
| Training: Ball holen / Zeitlupe | R / T | Steuerkreuz hoch / runter |
| Debug-Overlay | F3 | – |

## Aufbau

Zwei Skriptblöcke in `index.html`:

- **Kern** (`<script id="core">`), ohne DOM und Three.js: `CONFIG`, Mathe, Arena, Körper, Auto, Kollision, Welt, Bots, Regeln
- **App**: Einstellungen, Input, Audio, Grafik, Kamera, Spielschleife, HUD, Menüs

Alle Physikwerte stehen in `CONFIG` am Anfang des Kerns.

## Tests

```
node tests/abnahme.mjs            # alle Abnahmetests
node tests/abnahme.mjs waende     # eine Gruppe: fahren, waende, springen, ball, grenzen, regeln, gleich
```

Die Tests laden den Kern direkt aus `index.html`.
