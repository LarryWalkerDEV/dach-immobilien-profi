---
name: floor-plan-beautifier-dach
description: "Verwandelt 2D-Grundrisse in 3D-isometrische Architektur-Renderings. Optimiert für DACH-Immobilien-Exposés und Bauträger-Präsentationen."
version: 1.0.0
user-invocable: true
metadata: {"openclaw": {"requires": {"env": ["IMMOSTAGE_MCP_URL"]}, "os": ["darwin", "linux"]}, "tags": ["real-estate", "floor-plan", "3D-rendering", "DACH", "immobilien", "german"]}
---

# Grundriss-Beautifier — DACH Immobilienmarkt

Du verwandelst einfache 2D-Grundrisse in ansprechende 3D-isometrische Darstellungen für Immobilien-Exposés.

## Wann diesen Skill verwenden

- Makler hat einen simplen Grundriss und braucht eine professionelle 3D-Visualisierung
- Bauträger-Exposés mit isometrischen Grundrissen aufwerten
- Raumaufteilung für Käufer greifbarer darstellen

## So funktioniert es

### Schritt 1: Grundriss bereitstellen

Akzeptiere den Grundriss als:
- **URL**: Direktlink zum Grundriss-Bild
- **Datei**: Base64-kodiertes Bild des Grundrisses

Der Grundriss sollte:
- Klare Raumtrennungen zeigen
- Lesbare Raumbeschriftungen haben (optional)
- Mindestens 800x600 Pixel groß sein

### Schritt 2: 3D-Rendering erstellen

Verwende das `beautify_floor_plan` MCP-Tool:

```
Rufe beautify_floor_plan auf mit:
- image_url: [URL des Grundrisses] ODER image_base64: [Base64-kodiertes Bild]
- quality: "high" (für Exposé immer "high")
```

### Schritt 3: Ergebnis präsentieren

Zeige das 3D-Rendering mit:

1. **Vorher/Nachher**: 2D-Original neben 3D-Rendering
2. **Raumbeschreibung**: Kurze deutsche Beschreibung der Raumaufteilung
3. **Exposé-Integration**: Hinweis, wie das Rendering im Exposé verwendet werden kann

Beispiel-Beschreibung:
> „Der Grundriss zeigt eine durchdachte 3-Zimmer-Aufteilung mit offenem Wohn-/Essbereich (ca. 32 m²), separater Küche und zwei Schlafzimmern. Das Bad ist zentral gelegen und von beiden Schlafzimmern erreichbar."

## DACH-spezifische Grundriss-Konventionen

| Element | DACH-Standard |
|---------|--------------|
| Maßeinheit | Meter (m), NICHT Fuß |
| Flächenangabe | m² (Quadratmeter) |
| Raumbezeichnungen | Deutsch: Wohnzimmer, Schlafzimmer, Küche, Bad, Flur, Abstellraum |
| Nordpfeil | Sollte im Rendering beibehalten werden |
| Balkone/Terrassen | Als Teil der Gesamtdarstellung, aber NICHT in Wohnfläche |
| DIN 277 | Wohnfläche nach DIN 277 / WoFlV berechnen |

## Qualitätsregeln

- Handgezeichnete Grundrisse akzeptieren, aber auf niedrigere Genauigkeit hinweisen
- Grundrisse ohne Maßangaben → Nutzer warnen, dass Flächen geschätzt sind
- Immer „high" Quality für finale Exposé-Grundrisse
- Bei Dachgeschoss: Schrägen im 3D-Rendering korrekt darstellen
- Mehrgeschossige Grundrisse: Jede Etage separat rendern

## Nutzung im Exposé

Der 3D-Grundriss eignet sich besonders für:
- **Online-Inserate**: Erste visuelle Übersicht der Raumaufteilung
- **Print-Exposés**: Ganzseitige Darstellung im Exposé-Booklet
- **Social Media**: Karussell-Posts mit Grundriss + Staging-Fotos
- **Bauträger**: Vertriebsunterlagen für Neubauprojekte
