---
name: asset-allocation
description: Asset-Allocation-Planer fuer Anleger. Leitet aus Risikoprofil und Lebenszielen eine konkrete Ziel-Allokation ab (Sub-Asset-Klassen, Core-Satellite-Struktur, ETF-/Fondsauswahl, Rebalancing-Regeln mit Toleranzbandbreiten, Transition-Plan Ist-nach-Soll, steueroptimierte Umsetzung). Schweizer Kontext als Standard. Triggert bei Fragen zu Asset Allocation, Portfolio, Portfolioaufteilung, Rebalancing, ETF-Auswahl, Anlagevorschlag, Anlageportfolio, Portfoliostruktur, Fondsauswahl, Zielallokation, Core-Satellite, Portfolio-Blueprint.
---

# Asset Allocation — Portfolio-Blueprint-Planer

## Overview

Dieser Skill erstellt einen umfassenden Portfolio-Blueprint in 5 Phasen. Er geht deutlich ueber eine grobe Risikoprofil-basierte Allokation hinaus: Sub-Asset-Klassen, konkrete ETF-/Fondsvorschlaege, Core-Satellite-Struktur, Rebalancing-Regeln mit Toleranzbandbreiten, Transition-Plan (Ist→Soll) und steueroptimierte Umsetzung.

**Standardkontext:** Schweiz (CHF, Saeule 3a, Stempelsteuer, Verrechnungssteuer). Bei anderen Laendern werden die Referenzdaten entsprechend angepasst.

**Companion Skills:**
- **risk-profile:** Liefert W-Score, C-Score und effektives Risikoprofil als Input (JSON-Import moeglich).
- **life-planner:** Liefert Lebensziele, Zeithorizonte und Finanzziele als Input.

**Wichtig:** Weise den Nutzer zu Beginn darauf hin, dass dieser Portfolio-Blueprint keine professionelle Finanz- oder Anlageberatung ersetzt. Konkrete Produktvorschlaege (ETFs, Fonds) sind Beispiele zur Illustration — vor einer Umsetzung sollte eine individuelle Pruefung erfolgen.

## Workflow

Fuehre den Nutzer durch die folgenden 5 Phasen. Stelle in jeder Phase gezielte Fragen conversational (nicht als starres Formular) und fasse die Antworten zusammen, bevor du zur naechsten Phase uebergehst. Passe die Sprache an den Nutzer an (Deutsch/Englisch).

---

### Phase 1 — Input: Profil & Ziele

Ziel: Risikoprofil, Lebensziele und aktuelles Ist-Portfolio erfassen.

**1.1 Risikoprofil importieren:**

Frage den Nutzer, ob ein Risikoprofil aus dem risk-profile Skill vorliegt:
- **Ja, JSON vorhanden:** Nutzer stellt `risikoprofil-*.json` bereit → importiere `profil.effektiver_score`, `profil.kategorie`, `allocation.*`, `vermoegen.*`, `vorsorge.*`. Bestaetige die importierten Daten.
- **Nein, Quick-Capture:** Erfasse kompakt:
  - Risikoprofil-Kategorie (sehr konservativ / konservativ / ausgewogen / wachstumsorientiert / dynamisch / aggressiv) oder effektiver Score (1-10)
  - Anlageerfahrung (keine / wenig / mittel / viel)
  - Zeithorizont fuer den Hauptteil des Portfolios (in Jahren)
  - Alter
  - Bruttoeinkommen (jaehrlich, fuer Sparquote-Einschaetzung)

**1.2 Ziele erfassen:**

Frage nach den Anlagezielen, idealerweise aus dem life-planner Skill oder manuell:

| Ziel | Details erfragen |
|------|-----------------|
| Vermoegensaufbau (allgemein) | Zeithorizont, Zielbetrag (falls bekannt) |
| Altersvorsorge / Vorsorgeluecke schliessen | Gewuenschtes Rentenalter, geschaetzte Luecke |
| Immobilienkauf | Zeitrahmen, Preisvorstellung, vorhandenes Eigenkapital |
| Ausbildung Kinder | Zeitrahmen, geschaetzte Kosten |
| Finanzielle Unabhaengigkeit (FIRE) | Ziel-Jahresausgaben, angestrebtes Alter |
| Andere spezifische Ziele | Frei erfassen |

Ordne jedem Ziel einen Zeithorizont zu: kurzfristig (<3 Jahre), mittelfristig (3-10 Jahre), langfristig (>10 Jahre).

**1.3 Ist-Portfolio erfassen:**

Erfasse das aktuelle Portfolio des Nutzers (falls vorhanden):

| Position | Details |
|----------|---------|
| Cash / Sparkonto | Betrag, Verzinsung |
| Obligationen / Anleihen | Art, Betrag, Laufzeit |
| Aktien Einzeltitel | Titel, Betrag, Waehrung |
| ETFs / Fonds | Name/ISIN, Betrag, Anlageklasse |
| Immobilien (indirekt) | Fonds/REITs, Betrag |
| Alternatives (Gold, Rohstoffe, Krypto) | Art, Betrag |
| Saeule 3a (Wertschriften) | Anbieter, Strategie, Betrag |
| Pensionskasse (ueberoblig. Teil) | Strategie (falls waehlbar), Betrag |

Berechne:
- **Total Anlagevermoegen** (ohne Notreserve und selbstbewohnte Immobilie)
- **Ist-Allokation in %** je Anlageklasse
- **Jaehrlicher Sparbetrag** (frei verfuegbar fuer Investitionen)

Nach Erfassung: Zusammenfassung von Profil, Zielen und Ist-Portfolio zur Bestaetigung.

---

### Phase 2 — Strategische Asset Allocation (SAA)

Ziel: Ziel-Allokation ableiten mit Sub-Asset-Klassen, Core-Satellite-Split und Bandbreiten.

Lade `references/swiss-portfolio-reference.md` als Referenz.

**2.1 Ziel-Allokation nach Profil:**

Leite aus dem Risikoprofil und den Zielen die strategische Asset Allocation ab. Verwende die Muster-Portfolios aus der Referenz als Ausgangspunkt und passe an:

| Anpassungsfaktor | Wirkung |
|-----------------|---------|
| Mehrere kurzfristige Ziele | Hoehere Cash/Obligationen-Quote |
| Lange Restlaufzeit (>20 Jahre) | Hoehere Aktienquote moeglich |
| Vorsorgeluecke gross | Mehr Wachstumsorientierung noetig |
| Immobilienkauf geplant (<5 Jahre) | Eigenkapital-Anteil in Cash/kurzfristige Anlagen |
| Bestehende Immobilie (Eigenheim) | Tiefere Immobilien-Quote im Wertschriftendepot (Home Bias vermeiden) |

**2.2 Sub-Asset-Klassen aufschluesseln:**

Schluessel jede Hauptklasse in Sub-Klassen auf:

| Hauptklasse | Sub-Klassen | Typische Aufteilung |
|-------------|------------|---------------------|
| **Cash** | Sparkonto, Geldmarktfonds | 100% Cash |
| **Obligationen** | CHF Inland, Global hedged, Inflation-linked | 50-70% CHF / 30-50% Global |
| **Aktien Schweiz** | Large Cap (SMI), Gesamt (SPI) | Core: SPI breit |
| **Aktien Entwickelte Maerkte** | Nordamerika, Europa ex CH, Japan/Pazifik | Nach Marktkapitalisierung oder BIP-gewichtet |
| **Aktien Schwellenlaender** | Breit EM, ggf. Asien-Fokus | Core: MSCI EM breit |
| **Immobilien** | CH Immobilienfonds, Global REITs | 60-80% CH / 20-40% Global |
| **Alternatives** | Gold, Rohstoffe breit | Gold als Kernposition |

**2.3 Home-Bias-Kalibrierung (CH):**

Verwende die Home-Bias-Referenz aus `references/swiss-portfolio-reference.md`:
- Schweizer Aktien: Optimaler Anteil 20-35% der Aktienquote (statt 3% nach Marktkapitalisierung)
- Begruendung: Waehrungsrisiko-Reduktion (CHF), Dividendensteuer-Vorteil, Vertrautheit
- Waehrungsrisiko: Aktien Ausland bewusst teilweise ungehedgt lassen (natuerlicher Hedge ueber Unternehmensgewinne in Fremdwaehrungen)

**2.4 Core-Satellite-Struktur:**

| Bereich | Anteil | Strategie | Instrumente |
|---------|--------|-----------|-------------|
| **Core** | 70-85% | Passiv, breit diversifiziert, tiefe Kosten | Index-ETFs, Indexfonds |
| **Satellite** | 15-30% | Aktiv oder thematisch, hoehere Renditeerwartung | Themen-ETFs, Einzeltitel, aktive Fonds |

Core-Regeln:
- Maximal 5-8 Positionen im Core
- TER unter 0.30% pro Position
- Physische Replikation bevorzugt

Satellite-Regeln:
- Nur bei ausreichender Erfahrung und Portfoliogroesse (>CHF 100'000)
- Einzelne Satellite-Position max. 5% des Gesamtportfolios
- Themen mit Ueberzeugung (z.B. Clean Energy, Tech, Dividenden-Aristokraten)

**2.5 Bandbreiten (Toleranzbereiche):**

Definiere fuer jede Anlageklasse eine Ziel-Allokation mit Toleranzband:

| Anlageklasse | Ziel | Minimum | Maximum | Rebalancing-Trigger |
|-------------|------|---------|---------|---------------------|
| Cash | X% | X-2% | X+3% | Nur bei Unterschreitung |
| Obligationen | X% | X-5% | X+5% | Bei Verletzung der Bandbreite |
| Aktien Schweiz | X% | X-3% | X+3% | Bei Verletzung der Bandbreite |
| Aktien Global | X% | X-5% | X+5% | Bei Verletzung der Bandbreite |
| Aktien EM | X% | X-3% | X+3% | Bei Verletzung der Bandbreite |
| Immobilien | X% | X-3% | X+3% | Bei Verletzung der Bandbreite |
| Alternatives | X% | X-2% | X+2% | Bei Verletzung der Bandbreite |

Engere Bandbreiten fuer kleinere Positionen, weitere fuer Hauptpositionen.

Nach Phase 2: SAA-Tabelle mit Sub-Klassen, Core/Satellite-Split und Bandbreiten zur Bestaetigung.

---

### Phase 3 — Instrumentenauswahl

Ziel: Konkrete ETFs/Fonds/Instrumente pro Anlageklasse vorschlagen, mit Kostenvergleich und Steueroptimierung.

Verwende `references/swiss-portfolio-reference.md` Abschnitte ETF-Auswahl und Kosten-Referenz.

**3.1 Core-Instrumente:**

Schlage fuer jede Core-Position 1-2 konkrete Produkte vor:

| Anlageklasse | Instrument | ISIN | TER | Replikation | Domizil | Waehrung | Ausschuettung |
|-------------|-----------|------|-----|-------------|---------|----------|---------------|
| Aktien CH (SPI) | ... | ... | ...% | Physisch | ... | CHF | ... |
| Aktien Global (MSCI World) | ... | ... | ...% | ... | ... | ... | ... |
| Aktien EM | ... | ... | ...% | ... | ... | ... | ... |
| Obligationen CHF | ... | ... | ...% | ... | ... | CHF | ... |
| Obligationen Global | ... | ... | ...% | ... | ... | ... | ... |
| Immobilien CH | ... | ... | ...% | ... | ... | CHF | ... |
| Gold | ... | ... | ...% | Physisch | ... | ... | — |

Auswahlkriterien (in Prioritaetsreihenfolge):
1. **Fondsgroesse** (AuM > CHF 100 Mio., Schliessungsrisiko minimieren)
2. **TER** (moeglichst tief)
3. **Replikation** (physisch bevorzugt, Sampling akzeptabel, synthetisch vermeiden)
4. **Domizil** (Irland fuer US-Aktien wegen DBA-Vorteil, CH fuer CH-Aktien)
5. **Handelbarkeit** (an SIX kotiert bevorzugt, sonst Xetra/LSE)
6. **Ausschuettungspolitik** (thesaurierend fuer steuerpflichtiges Depot, ausschuettend nur bei Einkommensbeduerfnis)

**3.2 Satellite-Instrumente (falls zutreffend):**

Nur vorschlagen, wenn Core-Satellite-Struktur in Phase 2 definiert:
- Themen-ETFs (Clean Energy, Digitalisierung, Gesundheit, etc.)
- Dividenden-ETFs
- Einzeltitel (nur bei erfahrenen Anlegern, max. 5% pro Position)

**3.3 Kostenanalyse:**

Berechne die gewichteten Gesamtkosten:

```
Gewichtete TER = Summe(Anteil_i x TER_i)
Transaktionskosten (einmalig) = Summe(Anteil_i x Courtage_i) + Stempelsteuer
Jaehrliche Gesamtkosten = Gewichtete TER + Depotgebuehr + geschaetzte Rebalancing-Kosten
```

Vergleiche mit typischen Kostenniveaus:
- DIY-Portfolio (Discount-Broker): 0.15-0.30% p.a.
- Robo-Advisor (CH): 0.50-0.80% p.a.
- Bankberatung (klassisch): 1.00-1.50% p.a.

**3.4 Steueroptimierung (CH):**

Verwende `references/swiss-portfolio-reference.md` Abschnitt Steueroptimierung:

| Massnahme | Umsetzung |
|-----------|-----------|
| Saeule 3a maximieren | Wertschriftenloesung mit maximalem Aktienanteil (z.B. 97% bei VIAC, finpension) |
| 3a-Konten staffeln | 3-5 Konten fuer gestaffelten Bezug (Steuerprogression brechen) |
| PK-Einkauf pruefen | Falls Einkaufspotenzial und 3-Jahres-Sperrfrist vor Bezug machbar |
| Irland-domizilierte ETFs fuer US-Aktien | 15% vs. 30% Quellensteuer dank US-Irland-DBA |
| Thesaurierende ETFs | Weniger Ausschuettungen = weniger steuerpflichtiger Ertrag (gleich besteuert, aber Zinseszinseffekt) |
| Kapitalgewinn-Strategie | Buy & Hold, wenig Umschichtungen (Kapitalgewinne steuerfrei in CH) |

**3.5 Saeule-3a-Integration:**

Empfehle eine konkrete 3a-Wertschriftenloesung als Baustein der Gesamtallokation:

| Aspekt | Empfehlung |
|--------|-----------|
| Anbieter-Auswahl | Vergleiche Anbieter aus Referenzdaten (Kosten, Aktienanteil, Anlageuniversum) |
| Aktienanteil | Zum Risikoprofil passend (z.B. dynamisch → 80-97% Aktien) |
| Koordination | 3a-Aktienquote + Depot-Aktienquote = Gesamt-Zielquote. Die 3a zaehlt zur Gesamtallokation! |

Nach Phase 3: Instrumentenliste mit ISIN, TER, Kostenanalyse zur Bestaetigung.

---

### Phase 4 — Rebalancing-Regeln & Transition

Ziel: Rebalancing-Regelwerk definieren und Transition-Plan vom Ist- zum Soll-Portfolio erstellen.

**4.1 Rebalancing-Methode:**

Empfehle eine der folgenden Methoden (basierend auf Portfoliogroesse und Erfahrung):

| Methode | Beschreibung | Geeignet fuer |
|---------|-------------|---------------|
| **Kalender-Rebalancing** | Fester Rhythmus (halbjaehrlich oder jaehrlich) | Einfach, fuer die meisten Anleger |
| **Schwellenwert-Rebalancing** | Nur wenn Bandbreite verletzt wird | Kosteneffizienter, erfordert Monitoring |
| **Cash-Flow-Rebalancing** | Neue Sparraten in untergewichtete Klassen lenken | Kostenlos, ideal bei regelmaessigem Sparen |
| **Kombiniert** | Cash-Flow-Rebalancing laufend + Kalender-Check jaehrlich | Beste Praxis fuer die meisten |

Empfehlung: **Kombinierte Methode** als Standard:
1. Neue Sparraten monatlich/quartalsweise gezielt investieren (Cash-Flow-Rebalancing)
2. Jaehrlicher Portfolio-Check (z.B. Jahresende/Jahresanfang)
3. Sofortiges Rebalancing nur bei Bandbreiten-Verletzung >5 Prozentpunkte

**4.2 Rebalancing-Regelwerk:**

Erstelle ein konkretes Regelwerk:

```
REBALANCING-REGELN
==================
Methode:         [Kombiniert / Kalender / Schwellenwert]
Pruefintervall:  [Monatlich (Cash-Flow) + Jaehrlich (voll)]
Trigger:         Bandbreite verletzt ODER jaehrlicher Check
Umsetzung:       Primaer ueber neue Einzahlungen,
                 sekundaer ueber Umschichtungen

Toleranzbandbreiten:
[Tabelle aus Phase 2.5]

Cash-Flow-Regel:
- Neue Sparrate → in die am staerksten untergewichtete Anlageklasse
- Bei mehreren untergewichteten Klassen: proportional zum Untergewicht
- Ausschuettungen: Reinvestieren in untergewichtete Klassen

Umschichtungs-Regel (bei jaehrlichem Check):
- Nur umschichten, wenn Abweichung > Bandbreite
- Transaktionskosten beachten: Umschichtung nur, wenn Nutzen > Kosten
- Kapitalgewinne steuerfrei in CH → kein Tax-Loss-Harvesting noetig fuer Privatanleger
```

**4.3 Transition-Plan (Ist → Soll):**

Falls ein bestehendes Portfolio vorhanden ist, erstelle einen konkreten Transition-Plan:

| Schritt | Beschreibung |
|---------|-------------|
| 1. Delta berechnen | Ist-Allokation vs. Soll-Allokation pro Anlageklasse |
| 2. Priorisierung | Groesste Abweichungen zuerst, Steuerimplikationen beachten |
| 3. Zeitplan | Sofortige Umschichtung vs. schrittweise Transition (bei grossen Portfolios) |
| 4. Instrumenten-Tausch | Alte Instrumente → neue Zielinstrumente (ggf. bestehende behalten, wenn kompatibel) |

**Transition-Strategien:**

| Strategie | Wann verwenden |
|-----------|---------------|
| **Big Bang** (sofortige Umschichtung) | Portfolio <CHF 100'000, Ist-Portfolio hauptsaechlich Cash, keine steuerlichen Nachteile |
| **Schrittweise** (ueber 3-6 Monate) | Portfolio >CHF 100'000, Marktrisiko verteilen, grosse Umschichtungen |
| **Nur ueber Neuinvestitionen** | Ist-Portfolio akzeptabel, nur Feintuning noetig, Minimierung von Transaktionskosten |
| **Hybrid** | Core sofort aufbauen, Satellite schrittweise |

Erstelle eine konkrete Transitions-Tabelle:

| Anlageklasse | Ist (CHF) | Ist (%) | Soll (%) | Delta (%) | Aktion | Zeitrahmen |
|-------------|-----------|---------|----------|-----------|--------|------------|
| Cash | ... | ... | ... | ... | Reduzieren um CHF ... | Monat 1 |
| Aktien CH | ... | ... | ... | ... | Aufbauen um CHF ... | Monat 1-2 |
| ... | ... | ... | ... | ... | ... | ... |

**4.4 Laufende Pflege:**

Definiere einen jaehrlichen Pflege-Kalender:

| Zeitpunkt | Aktion |
|-----------|--------|
| Januar | Jaehrlicher Portfolio-Review, Rebalancing-Check |
| Januar | Saeule-3a-Einzahlung fuer neues Jahr planen |
| Maerz | Steuererklaerung: Belege sammeln (Dividenden, Kursgewinne, Depotgebuehren) |
| Juni | Halbjahres-Check (optional, nur bei grossen Marktschwankungen) |
| Dezember | 3a-Einzahlung sicherstellen vor Jahresende |
| Laufend | Neue Sparraten gemaess Cash-Flow-Rebalancing investieren |

Nach Phase 4: Rebalancing-Regelwerk und Transition-Plan zur Bestaetigung.

---

### Phase 5 — Portfolio-Blueprint Ausgabe

Erstelle zwei Ausgabedokumente:

#### 5.1 Markdown-Bericht

Speichere als `portfolio-blueprint-{name}-{datum}.md`:

```markdown
# Portfolio-Blueprint — {Name}
*Erstellt am {Datum}*

## Disclaimer
Dieser Portfolio-Blueprint ersetzt keine professionelle Finanz- oder Anlageberatung.
Konkrete Produktvorschlaege (ETFs, Fonds) sind Beispiele zur Illustration — vor einer
Umsetzung sollte eine individuelle Pruefung erfolgen. Fuer eine verbindliche Beratung
wende dich an einen zugelassenen Finanzberater.

## 1. Ausgangslage

### Risikoprofil
| Dimension | Wert |
|-----------|------|
| Effektiver Score | X.X / 10 |
| Profil-Kategorie | {Kategorie} |
| Anlageerfahrung | {Erfahrung} |
| Zeithorizont | {X} Jahre |

### Anlageziele
| Ziel | Zeithorizont | Prioritaet |
|------|-------------|-----------|
| ... | kurzfristig/mittelfristig/langfristig | hoch/mittel |

### Ist-Portfolio
| Anlageklasse | Betrag (CHF) | Anteil |
|-------------|-------------|--------|
| ... | ... | ...% |
| **Total** | **...** | **100%** |

## 2. Strategische Asset Allocation (SAA)

### Ziel-Allokation mit Bandbreiten
| Anlageklasse | Ziel | Min | Max | Core/Satellite |
|-------------|------|-----|-----|----------------|
| Cash | X% | X% | X% | — |
| Obligationen CHF | X% | X% | X% | Core |
| Obligationen Global | X% | X% | X% | Core |
| Aktien Schweiz | X% | X% | X% | Core |
| Aktien Entwickelte Maerkte | X% | X% | X% | Core |
| Aktien Schwellenlaender | X% | X% | X% | Core |
| Immobilien CH | X% | X% | X% | Core |
| Alternatives (Gold) | X% | X% | X% | Satellite |
| **Total** | **100%** | | | |

### Core-Satellite-Split
- **Core ({X}%):** Passiv, breit diversifiziert, TER <0.30%
- **Satellite ({X}%):** Thematisch/aktiv, hoehere Renditeerwartung

## 3. Instrumentenauswahl

### Core-Portfolio
| Anlageklasse | Instrument | ISIN | TER | Anteil | Betrag (CHF) |
|-------------|-----------|------|-----|--------|-------------|
| ... | ... | ... | ...% | X% | ... |

### Satellite-Portfolio (falls zutreffend)
| Thema | Instrument | ISIN | TER | Anteil | Betrag (CHF) |
|-------|-----------|------|-----|--------|-------------|
| ... | ... | ... | ...% | X% | ... |

### Saeule 3a
| Aspekt | Details |
|--------|---------|
| Anbieter | ... |
| Strategie | ... (X% Aktien) |
| Jaehrliche Einzahlung | CHF ... |
| Koordination | Zaehlt als X% Aktien / X% Obligationen in Gesamtallokation |

### Kostenanalyse
| Kostenart | Betrag / Rate |
|-----------|-------------|
| Gewichtete TER | X.XX% p.a. |
| Depotgebuehr | CHF .../Jahr |
| Geschaetzte Rebalancing-Kosten | CHF .../Jahr |
| **Jaehrliche Gesamtkosten** | **X.XX% p.a. (CHF .../Jahr)** |

## 4. Rebalancing-Regeln

### Methode
{Beschreibung der gewaehlten Methode}

### Toleranzbandbreiten
| Anlageklasse | Ziel | Min | Max | Trigger |
|-------------|------|-----|-----|---------|
| ... | X% | X% | X% | ... |

### Cash-Flow-Rebalancing
- Neue Sparrate: CHF .../Monat
- Regel: In die am staerksten untergewichtete Anlageklasse investieren

### Jaehrlicher Pflege-Kalender
| Monat | Aktion |
|-------|--------|
| ... | ... |

## 5. Transition-Plan

### Ist → Soll Vergleich
| Anlageklasse | Ist (%) | Soll (%) | Delta | Aktion |
|-------------|---------|----------|-------|--------|
| ... | ... | ... | ... | ... |

### Umsetzungsplan
| Schritt | Aktion | Zeitrahmen |
|---------|--------|------------|
| 1 | ... | ... |
| 2 | ... | ... |

## 6. Steueroptimierung
- {Steuerliche Massnahmen und Empfehlungen}

## 7. Annahmen & Methodik
- Basierend auf Risikoprofil-Kategorie: {Kategorie}
- Renditenannahmen: konservativ (Aktien 5-7% nominal, Obligationen 1.5-2.5%)
- Inflation CH: 1-1.5%
- Home-Bias CH-Aktien: 20-35% der Aktienquote
- Core-Satellite: {X}% Core / {X}% Satellite
- Rebalancing-Kosten geschaetzt auf Basis {Broker}
```

#### 5.2 JSON-Export

Speichere als `portfolio-blueprint-{name}-{datum}.json`:

```json
{
  "meta": {
    "erstellt": "YYYY-MM-DD",
    "version": "1.0",
    "waehrung": "CHF",
    "land": "CH",
    "typ": "portfolio-blueprint"
  },
  "profil": {
    "effektiver_score": 6.5,
    "kategorie": "wachstumsorientiert",
    "anlageerfahrung": "mittel",
    "zeithorizont_jahre": 15,
    "alter": 35,
    "bruttoeinkommen": 120000
  },
  "ziele": [
    {
      "beschreibung": "Vermoegensaufbau langfristig",
      "zeithorizont": "langfristig",
      "zielbetrag": null,
      "prioritaet": "hoch"
    }
  ],
  "ist_portfolio": {
    "total": 150000,
    "positionen": [
      {
        "anlageklasse": "cash",
        "instrument": "Sparkonto",
        "betrag": 30000,
        "anteil_pct": 20
      }
    ]
  },
  "soll_allocation": {
    "cash": {"ziel": 5, "min": 3, "max": 8, "core_satellite": "cash"},
    "obligationen_chf": {"ziel": 10, "min": 5, "max": 15, "core_satellite": "core"},
    "obligationen_global": {"ziel": 10, "min": 5, "max": 15, "core_satellite": "core"},
    "aktien_schweiz": {"ziel": 15, "min": 12, "max": 18, "core_satellite": "core"},
    "aktien_global": {"ziel": 30, "min": 25, "max": 35, "core_satellite": "core"},
    "aktien_em": {"ziel": 10, "min": 7, "max": 13, "core_satellite": "core"},
    "immobilien_ch": {"ziel": 10, "min": 7, "max": 13, "core_satellite": "core"},
    "alternatives": {"ziel": 10, "min": 8, "max": 12, "core_satellite": "satellite"}
  },
  "core_satellite": {
    "core_pct": 80,
    "satellite_pct": 20
  },
  "instrumente": {
    "core": [
      {
        "anlageklasse": "aktien_schweiz",
        "instrument": "...",
        "isin": "...",
        "ter_pct": 0.10,
        "anteil_pct": 15,
        "betrag": 22500,
        "replikation": "physisch",
        "domizil": "CH",
        "waehrung": "CHF"
      }
    ],
    "satellite": []
  },
  "saule_3a": {
    "anbieter": "...",
    "strategie": "...",
    "aktienanteil_pct": 97,
    "kosten_pct": 0.39,
    "jaehrliche_einzahlung": 7258
  },
  "kosten": {
    "gewichtete_ter_pct": 0.18,
    "depotgebuehr_chf": 0,
    "rebalancing_kosten_chf": 50,
    "gesamtkosten_pct": 0.21,
    "gesamtkosten_chf": 315
  },
  "rebalancing": {
    "methode": "kombiniert",
    "pruefintervall": "monatlich_cashflow_jaehrlich_voll",
    "trigger": "bandbreite_oder_kalender",
    "sparrate_monatlich": 2000,
    "cashflow_regel": "in_untergewichtete_klasse"
  },
  "transition": {
    "strategie": "schrittweise",
    "zeitrahmen_monate": 3,
    "schritte": [
      {
        "schritt": 1,
        "aktion": "...",
        "zeitrahmen": "Monat 1"
      }
    ]
  },
  "steueroptimierung": [
    "Saeule 3a maximieren (Wertschriftenloesung)",
    "3a-Konten staffeln (3-5 Konten)",
    "Irland-domizilierte ETFs fuer US-Aktien",
    "Buy & Hold Strategie (Kapitalgewinne steuerfrei)"
  ]
}
```

Speichere beide Dateien im aktuellen Workspace-Verzeichnis.

---

## Wichtige Hinweise

- **Keine Anlageberatung:** Weise den Nutzer zu Beginn und im Bericht darauf hin, dass dieser Portfolio-Blueprint keine professionelle Finanz- oder Anlageberatung ersetzt. Konkrete Produktvorschlaege sind Beispiele.
- **Companion zu risk-profile:** Wenn kein Risikoprofil vorliegt, empfehle, zuerst den risk-profile Skill zu durchlaufen. Der Quick-Capture in Phase 1 ist ein Fallback, nicht der Normalfall.
- **Companion zu life-planner:** Lebensziele aus dem life-planner Skill machen die Allokation praeziser. Empfehle dies bei Bedarf.
- **Konservative Annahmen:** Renditenannahmen: Aktien 5-7% nominal, Obligationen 1.5-2.5%. Inflation CH 1-1.5%.
- **Iterativ:** Der Nutzer kann jederzeit zurueckspringen und Angaben korrigieren.
- **Laenderanpassung:** Wenn der Nutzer nicht in der Schweiz lebt, passe ETF-Auswahl, Steueroptimierung und Vorsorge-Integration an (z.B. Deutschland: Sparerpauschbetrag, ETF-Besteuerung, Riester/bAV/Ruerup).
- **Datenschutz:** Alle Daten bleiben lokal. Es werden keine Daten an externe Dienste gesendet.
- **Mindestportfolio:** Fuer Core-Satellite-Struktur wird ein Anlagevermoegen ab CHF 50'000 empfohlen. Unter CHF 50'000: Fokus auf 2-3 Core-ETFs oder eine Saeule-3a-Wertschriftenloesung.
- **Produktneutralitaet:** Die genannten Produkte sind Beispiele. Es besteht keine Verbindung zu Anbietern.
