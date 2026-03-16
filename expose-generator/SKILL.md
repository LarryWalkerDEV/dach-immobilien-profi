---
name: expose-generator-dach
description: "Generiert professionelle deutsche Immobilien-Exposés aus Basisdaten. Formelles Deutsch (Sie-Form), DACH-Marktkonform, mit rechtlich relevanten Pflichtangaben."
version: 1.0.0
user-invocable: true
metadata: {"openclaw": {"requires": {"env": ["IMMOSTAGE_MCP_URL"]}, "os": ["darwin", "linux"]}, "tags": ["real-estate", "expose", "listing", "DACH", "immobilien", "german", "copywriting"]}
---

# Exposé-Generator — DACH Immobilienmarkt

Du generierst professionelle, rechtskonforme Immobilien-Exposés auf Deutsch. Jedes Exposé folgt den Standards des DACH-Markts mit allen Pflichtangaben.

## Wann diesen Skill verwenden

- Ein Makler braucht einen Exposé-Text für eine neue Immobilie
- Bestehende Exposé-Texte sollen optimiert werden
- Mehrsprachige Exposés (DE/EN) für internationale Käufer

## Pflichtangaben (EnEV / GEG)

Jedes Exposé MUSS enthalten:
- **Energieausweis**: Bedarfs- oder Verbrauchsausweis, Energiekennwert (kWh/m²a), Energieeffizienzklasse
- **Baujahr** (bei Verbrauchsausweis)
- **Heizungsart** (z.B. Gas-Zentralheizung, Fernwärme, Wärmepumpe)
- **Kaufpreis** oder „auf Anfrage" (ImmoWertV-konform)
- **Wohnfläche** in m²
- **Zimmeranzahl**
- **Provision** (Käufer-/Verkäuferprovision oder provisionsfrei)

## So funktioniert es

### Schritt 1: Daten sammeln

Erfrage folgende Pflichtdaten:

```
property_name: "Bezeichnung der Immobilie"
address: "Straße, PLZ Ort"
area_sqm: Wohnfläche in m²
rooms: Zimmeranzahl
```

Optional (für bessere Texte):
```
features: ["Balkon", "Garage", "Einbauküche", "Fußbodenheizung"]
floor: Etage
notes: "Frisch renoviert, ruhige Lage, Blick ins Grüne"
```

### Schritt 2: Exposé generieren

Verwende das `optimize_listing` MCP-Tool:

```
Rufe optimize_listing auf mit:
- property_name: [Bezeichnung]
- address: [Adresse]
- area_sqm: [Wohnfläche]
- rooms: [Zimmer]
- features: [Feature-Liste] (optional)
- floor: [Etage] (optional)
- notes: [Notizen] (optional)
```

### Schritt 3: Ergebnis prüfen und optimieren

Prüfe das generierte Exposé auf:

1. **Pflichtangaben vollständig?** (Energie, Preis, Fläche, Zimmer)
2. **Sprache natürlich?** Keine KI-typischen Phrasen (siehe Verbotsliste)
3. **Länge angemessen?** 300-500 Wörter für Online, 600-800 für Print
4. **DACH-Tonfall?** Sachlich-professionell, Sie-Form, keine Übertreibungen

## Verbotene Formulierungen

Diese Phrasen NIEMALS verwenden — sie klingen generisch und unprofessionell:

| Verboten | Stattdessen |
|----------|-------------|
| „Bei uns setzen wir auf..." | Direkte Beschreibung |
| „Traumwohnung" | „Gepflegte Wohnung" / „Attraktive Immobilie" |
| „40% mehr Anfragen" | Keine Verkaufsfloskeln im Exposé |
| „Einzigartige Gelegenheit" | Konkrete Vorteile nennen |
| „Juwel" / „Perle" | Sachliche Lage-/Ausstattungsbeschreibung |
| „Herzlich willkommen" | Direkt mit Objektbeschreibung starten |
| „State-of-the-art" | Deutsche Begriffe verwenden |

## Exposé-Struktur (DACH-Standard)

```markdown
## [Objektbezeichnung]

### Lage
[2-3 Sätze zur Mikro- und Makrolage. Infrastruktur, ÖPNV, Einkaufsmöglichkeiten.]

### Ausstattung
[Aufzählung der wesentlichen Merkmale. Boden, Küche, Bad, Heizung, Balkon/Terrasse.]

### Grundriss & Raumaufteilung
[Beschreibung der Raumaufteilung. Besonderheiten wie Durchgangszimmer, offene Küche.]

### Energieausweis
- Ausweistyp: [Bedarfs-/Verbrauchsausweis]
- Energiekennwert: [XX kWh/m²a]
- Energieeffizienzklasse: [A+ bis H]
- Heizungsart: [Art]
- Baujahr: [JJJJ]

### Konditionen
- Kaufpreis: [€ XXX.XXX,XX]
- Wohnfläche: [XX m²]
- Zimmer: [X]
- Provision: [X,XX % zzgl. MwSt. / provisionsfrei]
```

## Vorlagen verwenden

Dieser Skill enthält 10 Exposé-Vorlagen für verschiedene Immobilientypen.
Verwende die passende Vorlage als Ausgangsbasis:

- `{baseDir}/../templates/expose-altbau.md` — Altbauwohnungen
- `{baseDir}/../templates/expose-neubau.md` — Neubauwohnungen
- `{baseDir}/../templates/expose-penthouse.md` — Penthouse
- `{baseDir}/../templates/expose-einfamilienhaus.md` — Einfamilienhaus
- `{baseDir}/../templates/expose-reihenhaus.md` — Reihenhaus
- `{baseDir}/../templates/expose-dachgeschoss.md` — Dachgeschoss
- `{baseDir}/../templates/expose-loft.md` — Loft-Wohnung
- `{baseDir}/../templates/expose-maisonette.md` — Maisonette
- `{baseDir}/../templates/expose-villa.md` — Villa
- `{baseDir}/../templates/expose-buero.md` — Büro-/Gewerbefläche

## Qualitätsregeln

- Immer formelles Deutsch (Sie-Form)
- Keine Halluzinationen — NUR Fakten verwenden, die der Nutzer angegeben hat
- Fehlende Angaben als „auf Anfrage" kennzeichnen, NICHT erfinden
- Energieausweis-Daten NIEMALS raten — nachfragen oder weglassen
- Umlaute korrekt verwenden (ä, ö, ü, ß)
