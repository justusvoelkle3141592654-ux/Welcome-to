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
| Springen, Doppelsprung, Flip | rechte Maustaste oder J | A |
| Boost | linke Maustaste oder K | B |
| Powerslide, in der Luft Rollen | Shift links oder L | X |
| Rolle links / rechts | Q / E | LB / RB |
| Ballkamera | Leertaste oder F | Y |
| Blick zurück | mittlere Maustaste oder C | R3 |
| Tabelle | Tab | Zurück |
| Pause | Esc | Start |
| Training: Ball holen / Zeitlupe | R / T | Steuerkreuz hoch / runter |
| Debug-Overlay | F3 | – |

In den Menüs: Steuerkreuz oder Stick zum Bewegen, A zum Auswählen, B zurück.

## Grafik

Vier Stufen (Niedrig, Mittel, Hoch, Ultra) und drei Lichtstimmungen (Abendsonne, Mittag, Flutlicht). Beim ersten Start wählt das Spiel die Stufe nach der Grafikkarte. Fällt die Bildrate, sinkt zuerst die Auflösung und dann die Stufe; das lässt sich in den Einstellungen abschalten.

## Bots

Drei Stufen mit derselben Physik wie der Spieler. Sie unterscheiden sich in Reaktionszeit, Genauigkeit und Mechaniken. Der Meister spielt die letzten Meter vor dem Ball zusätzlich in Gedanken durch und nimmt den besten Schuss.

## Aufbau

Zwei Skriptblöcke in `index.html`:

- **Kern** (`<script id="core">`), ohne DOM und Three.js: `CONFIG`, Mathe, Arena, Körper, Auto, Kollision, Welt, Bots, Regeln
- **App**: Einstellungen, Input, Audio, Bildkette (HDR, Bloom, Bewegungsunschärfe), Stadion, Autos, Effekte, Kamera, Spielschleife, HUD, Menüs

Alle Physikwerte stehen in `CONFIG` am Anfang des Kerns.

## Tests

```
node tests/abnahme.mjs            # alle Abnahmetests
node tests/abnahme.mjs waende     # eine Gruppe: fahren, waende, springen, ball, grenzen, regeln, gleich
```

Die Tests laden den Kern direkt aus `index.html`.
