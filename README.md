# Boron–Lithium pH Calculator

Python-model voor de berekening van de pH van een waterige boorzuur-lithiumoplossing bij opgegeven temperatuur en druk.

> **Status:** onderzoeksmodel. Controleer de geldigheidsgebieden van de evenwichtsvergelijkingen en de activiteitscorrectie voordat resultaten voor operationele beslissingen worden gebruikt.

## Functionaliteit

- Berekent waterdichtheid, ionenproduct van water en diëlektrische constante met de `iapws`-bibliotheek.
- Berekent temperatuur- en dichtheidsafhankelijke evenwichtsconstanten voor boor- en lithiumsoorten.
- Lost boormassabalans en elektrische ladingsbalans numeriek op met `scipy.optimize.fsolve`.
- Berekent een initiële pH en een pH met Debye–Hückel-activiteitscorrectie.
- Bevat een apart script voor het fitten van evenwichtsparameters aan meetgegevens.

## Projectstructuur

```text
.
├── main.py           # Command-line invoer en pH-berekening
├── berekeningen.py   # Watereigenschappen en evenwichtsconstanten
├── model.py          # Chemische balansen, solver en activiteitscorrectie
├── fit.py            # Parameterfit aan meetgegevens
└── README.md         # Deze documentatie
```

**Let op:** de aangeleverde bestanden `main (7).py`, `model (6).py` en `berekeningen (6).py` moeten voor gebruik onder bovenstaande modulebestandsnamen worden opgeslagen. De imports in de code verwachten `main.py`, `model.py` en `berekeningen.py`.

## Vereisten

- Python 3
- `numpy`
- `scipy`
- `iapws`
- Aanvullende afhankelijkheden en gegevensbestanden voor `fit.py` volgens de imports en bestandspaden in dat script.

## Installatie

Maak optioneel een virtuele omgeving en installeer de benodigde bibliotheken:

```bash
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1
pip install numpy scipy iapws
```

## Gebruik

Start de interactieve berekening:

```bash
python main.py
```

Het programma vraagt achtereenvolgens om:

| Invoer | Eenheid | Beschrijving |
|---|---|---|
| Boor | mg/L | Totale boorconcentratie volgens de invoerdefinitie van het model |
| Lithium | mg/L | Totale lithiumconcentratie volgens de invoerdefinitie van het model |
| Temperatuur | °C | Watertemperatuur |
| Druk | bar | Absolute druk, aangenomen dat de invoer absolute druk betreft |

De druk wordt intern door 10 gedeeld om van bar naar MPa om te rekenen voor IAPWS97.

### Uitvoer

De command-line-uitvoer toont onder andere:

- Waterdichtheid (`g/cm³`), `pKw`, `Kw` en diëlektrische constante.
- `Kb11`, `Kb21`, `Kb31`, `KLiB` en `KLiOH`.
- Berekende hydroxide- en boorzuurconcentratie.
- Initiële pH en activiteitsgecorrigeerde pH.

## Rekenmethode

1. **Watereigenschappen:** bereken dichtheid, `Kw`, `pKw` en diëlektrische constante uit temperatuur en druk.
2. **Concentraties:** zet de opgegeven boor- en lithiumconcentraties om naar de concentratiebasis van het model.
3. **Evenwichten:** bereken `Kb11`, `Kb21`, `Kb31`, `KLiB` en `KLiOH` als functie van temperatuur en dichtheid.
4. **Chemische balans:** los gelijktijdig de boormassabalans en ladingsbalans op. De primaire onbekenden zijn `[OH⁻]` en `[B(OH)₃]`.
5. **pH:** bepaal `[H⁺] = Kw / [OH⁻]` en vervolgens de initiële pH.
6. **Activiteit:** bereken een Debye–Hückel-coëfficiënt `γ` en corrigeer de pH.

De pH-berekening is:

```text
pH_initieel = -log10([H+])
pH          = -log10(gamma * [H+])
```

## Modules en functies

### `berekeningen.py`

| Functie | Doel |
|---|---|
| `t_kelvin` | Zet °C om naar K |
| `water_eigenschappen` | Berekent dichtheid, `Kw`, `pKw` en diëlektrische constante |
| `c_boor`, `c_lithium` | Rekent invoerconcentraties om |
| `calc_Kb11`, `calc_Kb21`, `calc_Kb31` | Berekent boorevenwichtsconstanten |
| `calc_KLiB`, `calc_KLiOH` | Berekent lithiumgerelateerde evenwichtsconstanten |

### `model.py`

| Functie | Doel |
|---|---|
| `balans` | Berekent residuen van boormassabalans en ladingsbalans |
| `solver` | Lost de balansen op en retourneert soortconcentraties |
| `debye_huckel` | Berekent ionsterkte en activiteitscoëfficiënt |

### `main.py`

`main()` leest de invoer, roept de rekenfuncties aan en drukt de resultaten af.

### `fit.py`

Bevat de afzonderlijke workflow voor het vergelijken van berekende en gemeten pH en het aanpassen van modelparameters. Leg de gebruikte dataset, bestandslocaties, fitinstellingen en beoordelingscriteria vast voordat deze workflow reproduceerbaar kan worden uitgevoerd.

## Beperkingen en aandachtspunten

- De gebruikte Debye–Hückel-benadering is niet zonder meer geschikt voor iedere ionsterkte of temperatuur.
- Controleer of de evenwichtsconstanten op activiteiten of concentraties zijn gebaseerd; dit is essentieel voor thermodynamische consistentie.
- `fsolve` gebruikt vaste startwaarden en de huidige `solver` controleert niet expliciet de convergentiestatus of fysisch toegestane concentraties.
- Het model houdt alleen rekening met de soorten die expliciet in de vergelijkingen zijn opgenomen.
- De wetenschappelijke bronnen en geldigheidsgebieden van de empirische constanten moeten nog worden toegevoegd.

## Validatie

Aanbevolen controles voor een reproduceerbare validatie:

- Massabalans en ladingsbalans na convergentie.
- Positiviteit en eindigheid van alle berekende concentraties.
- Vergelijking met onafhankelijke pH-meetgegevens.
- Gevoeligheid voor temperatuur, druk, boor en lithium.
- Vergelijking van resultaten vóór en na parameterfit.

## Referenties

- IAPWS-IF97 en de IAPWS-formuleringen gebruikt via de Python-bibliotheek `iapws`.
- Oorspronkelijke literatuur voor `Kb11`, `Kb21`, `Kb31`, `KLiB` en `KLiOH`: **nog in te vullen**.
- Referentie voor de gebruikte Debye–Hückel-benadering: **nog in te vullen**.

## Licentie

Nog niet vastgesteld. Voeg een `LICENSE`-bestand toe voordat het project openbaar wordt gedeeld.
