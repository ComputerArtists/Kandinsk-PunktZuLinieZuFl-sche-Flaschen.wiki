# eckige-polygone.pde – Kurze Einführung
Dieses Skript erzeugt auf Knopfdruck (bzw. Mausklick) ein frisches, abstraktes Bild aus 30–50 überlagernden, unregelmäßigen Polygonen – also bewusst eckigen, nicht runden Formen.

## Was du siehst

Jede Form hat zufällig 3 bis 12 Ecken (Dreiecke, Fünfecke, Achtecke …).
Die Ecken sind leicht verschoben → keine perfekten regelmäßigen Vielecke, sondern lebendig „verbeulte“ Gebilde.
Transparente, bunte Füllfarben (Alpha 120–220) sorgen dafür, dass sich die Formen schön durchscheinen und neue Mischfarben entstehen, wo sie sich überlappen.
Zufällige Positionen, Größen (30–150 px Radius), Drehungen und leichte Farbverläufe erzeugen Tiefe und Bewegung.

## Stimmung
Mal wirkt es wie buntes Glas in Bleifassung, mal wie zerbrochene Fliesen, mal wie ein futuristisches Mosaik. Sehr geeignet für Poster, Album-Cover oder einfach als schnelle generative Freude.

## Bedienung

Start → sofort ein Bild
Mausklick → komplett neue Komposition
Taste s → speichert das aktuelle Bild als PNG

## Schnell experimentieren

anzahlFormen erhöhen → dichter, wilder
Transparenz in fill(…, random(50,150)) reduzieren → pastelliger, weicher Look
noFill(); stroke(…) aktivieren → nur bunte Umrisse
blendMode(ADD) in setup() → Neon-Glow-Effekt auf dunklem Hintergrund

Ein Klick, ein Kunstwerk – fertig. Viel Spaß!