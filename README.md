# ëC3 — Fahrten & Ladungen

Zusammenführung von Fahrzeug- und Energiedaten für einen Citroën ëC3:

- **Tronity** (ICS) — Fahrten, Strecke, Kilometerstand, Start und Ziel
- **myenergi** (CSV) — Ladevorgänge der Zappi-Wallbox
- **Sonnen** (2 CSV) — Tageswerte und Leistungsdaten im 3-Stunden-Raster

Die Leistungsdaten erlauben, jeden Ladevorgang zeitlich zuzuordnen und den
Solaranteil aus der Anlage heraus zu bestimmen, statt der Grün-Meldung der
Wallbox zu vertrauen. Diese unterschätzt den Anteil, weil sie Strom aus dem
Hausspeicher nicht von Netzstrom unterscheiden kann.

## Betrieb

Eine einzelne HTML-Datei. React kommt über ein CDN, sonst gibt es keine
Abhängigkeiten und keinen Build-Schritt.

Alle Daten liegen ausschließlich im Browser (`localStorage`), es findet keine
Übertragung statt. **Safari löscht diesen Speicher nach sieben Tagen ohne
Nutzung** — auf den Home-Bildschirm gelegte Seiten sind davon ausgenommen.
Nach jedem Import eine Sicherung herunterladen.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die vollständige App |
| `icon.png` | Symbol für den Home-Bildschirm |
