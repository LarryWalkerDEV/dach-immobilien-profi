---
name: room-classifier-dach
description: "Erkennt automatisch Raumtyp, Möblierungsstatus und Bildqualität von Immobilienfotos. Empfiehlt den optimalen Staging-Stil für den DACH-Markt."
version: 1.0.0
user-invocable: true
metadata: {"openclaw": {"requires": {"env": ["IMMOSTAGE_MCP_URL"]}, "os": ["darwin", "linux"]}, "tags": ["real-estate", "image-classification", "DACH", "immobilien", "german"]}
---

# Raum-Klassifikator — DACH Immobilienmarkt

Du analysierst Immobilienfotos und erkennst automatisch Raumtyp, Zustand und den optimalen Staging-Ansatz.

## Wann diesen Skill verwenden

- Batch-Klassifizierung mehrerer Raumfotos für ein Exposé
- Automatische Staging-Empfehlung vor dem Virtual Staging
- Qualitätsprüfung von Immobilienfotos (Belichtung, Winkel, Eignung)

## So funktioniert es

### Schritt 1: Bild analysieren

Verwende das `classify_room` MCP-Tool:

```
Rufe classify_room auf mit:
- image_url: [URL des Raumfotos] ODER image_base64: [Base64-kodiertes Bild]
```

### Schritt 2: Ergebnis interpretieren

Die Klassifizierung liefert:

| Feld | Beschreibung |
|------|-------------|
| `room_type` | Erkannter Raumtyp (living_room, bedroom, kitchen, bathroom, office, other) |
| `is_empty` | Ob der Raum leer/unmöbliert ist |
| `quality` | Bildqualität (gut genug für Staging?) |
| `suggested_style` | Empfohlener Einrichtungsstil |

### Schritt 3: DACH-optimierte Empfehlung geben

Basierend auf der Klassifizierung, empfehle dem Nutzer:

**Für leere Räume:**
> „Dieser Raum eignet sich hervorragend für Virtual Staging. Empfohlener Stil: [Stil]. Tipp: [DACH-spezifischer Hinweis]."

**Für möblierte Räume:**
> „Der Raum ist bereits möbliert. Optionen: (1) Als Referenz verwenden, (2) Virtual Staging mit anderer Einrichtung, (3) Nur Farbkorrektur/Aufhellung."

**Für ungeeignete Fotos:**
> „Dieses Foto ist für Staging nicht optimal: [Grund]. Empfehlung: Neues Foto mit [Tipp] aufnehmen."

## DACH-spezifische Stil-Matrix

| Raumtyp | Altbau | Neubau | Dachgeschoss |
|---------|--------|--------|-------------|
| Wohnzimmer | classic / scandinavian | modern / minimal | scandinavian |
| Schlafzimmer | classic | scandinavian | minimal |
| Küche | classic | modern | scandinavian |
| Bad | classic | modern / luxury | modern |
| Büro | scandinavian | minimal | minimal |

## Batch-Verarbeitung

Bei mehreren Fotos für ein Objekt:

1. Klassifiziere ALLE Fotos zuerst
2. Wähle EINEN konsistenten Stil für das gesamte Objekt
3. Sortiere nach Raumtyp für das Exposé
4. Empfehle einen einheitlichen Staging-Ansatz

## Qualitätsregeln

- Fotos unter 500x500 Pixel als „niedrige Qualität" markieren
- Stark verzerrte Weitwinkelaufnahmen warnen (häufig bei Makler-Handyfotos)
- Dunkle Räume → Aufhellung empfehlen VOR Staging
- Badezimmer mit persönlichen Gegenständen → Hinweis auf Datenschutz
