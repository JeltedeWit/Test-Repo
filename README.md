# Boron–Lithium Aqueous Equilibrium and pH Model

A Python command-line model that estimates the equilibrium composition and pH of a boron–lithium aqueous solution from boron concentration, lithium concentration, temperature and pressure.

## Features
- Computes water density, ionization constant (`Kw`/`pKw`) and dielectric constant using the `iapws` package.
- Calculates temperature- and density-dependent equilibrium constants for borate and lithium-containing species.
- Solves boron mass balance and electroneutrality with `scipy.optimize.fsolve`.
- Applies a limiting-law Debye–Hückel activity correction to the hydrogen-ion concentration to report an activity-based pH.

## Project files
- `main.py`: command-line inputs, calculation sequence and printed results.
- `berekeningen.py`: unit conversions, water properties and equilibrium-constant correlations.
- `model.py`: equilibrium equations, numerical solver and activity correction.

> The supplied files were named `main (7).py`, `berekeningen (6).py` and `model (6).py`. Rename them as shown above before running, because the imports expect `berekeningen` and `model`.

## Requirements
Python 3 with `numpy`, `scipy` and `iapws` installed.

```bash
pip install numpy scipy iapws
python main.py
```

## Inputs
| Prompt | Unit | Interpretation |
| --- | --- | --- |
| Boor | mg/L | Boron input used by the concentration conversion |
| Lithium | mg/L | Lithium input used by the concentration conversion |
| Temperatuur | °C | Converted internally to kelvin |
| Druk | bar | Converted internally to MPa for IAPWS97 |

**Important:** The concentration conversions divide by fixed values of `61.83` and `23.95`, respectively. Confirm that these divisors correspond to the chemical basis and analytical reporting convention of your inputs before interpreting results.

## Calculation workflow
1. Read the four inputs and convert pressure from bar to MPa.
2. Use IAPWS97 to obtain water density; evaluate `pKw`, `Kw` and relative permittivity with IAPWS package functions.
3. Convert input concentrations using the implemented formulas and water density.
4. Calculate `Kb11`, `Kb21`, `Kb31`, `KLiB` and `KLiOH` from temperature and density correlations.
5. Solve for hydroxide and boric-acid concentrations using boron balance and charge balance; derive other species from equilibrium relations.
6. Calculate ionic strength and a single Debye–Hückel coefficient, then report `pH = -log10(H × γ)` and the uncorrected `-log10(H)`.

## Outputs
The console prints water properties, five equilibrium constants, the activity coefficient (`γ`), the Debye–Hückel parameter (`A`), ionic strength (`I`), hydroxide and boric-acid concentrations, and corrected and uncorrected pH.

## Assumptions and limitations
- The equilibrium model includes `H+`, `OH-`, free lithium, boric acid, monoborate, diborate, triborate and lithium complexes in its equations. Lithium hydroxide complexation enters the lithium balance; its concentration is not separately printed.
- The activity correction uses the Debye–Hückel limiting-law form with one common coefficient and no iterative activity-based re-solution of the equilibrium balances. This approximation may be inadequate at higher ionic strengths.
- `fsolve` uses a fixed initial guess and the code does not check solver convergence or reject negative/unphysical concentrations.
- The validity ranges and original literature sources for the equilibrium-constant correlations are not documented in these three files and should be established before quantitative use.
- No Excel-file loading appears in the three supplied scripts. If a spreadsheet is used upstream for fitting or selecting coefficients, document that separately once provided.

## Reproducibility
Record the Python/package versions, the four inputs, the source and validity range of the fitted equilibrium correlations, and any external spreadsheet used to obtain coefficients.
