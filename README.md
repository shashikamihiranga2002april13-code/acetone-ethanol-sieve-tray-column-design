# Acetone–Ethanol Sieve Tray Distillation Column Design (CH2180)

Sieve tray distillation column design, hydraulic sizing, and Solid Edge 2024 CAD modeling for separating an **Acetone–Ethanol** mixture, completed by **Group 13** for **CH2180 (Separation Processes)** at the **Department of Chemical and Process Engineering, University of Moratuwa**[cite: 1, 2, 4, 64].

## Design Basis & Operating Configuration
* **System:** Acetone (more volatile component) and Ethanol (less volatile component)
* **Equipment Configuration:** Sieve tray distillation column with a partial condenser and partial reboiler
* **Feed & Product Scope:** Two-phase feed stream separated into an Acetone-rich distillate overhead product and an Ethanol-rich bottoms product under a target Acetone recovery constraint
* **Operating & Design Basis:** Sub-flooding sieve tray operation using equilibrium vapor–liquid data, McCabe–Thiele graphical stage analysis, and physical property data from **Aspen Plus**[cite: 4, 5, 8, 12, 15, 32, 35, 64]

## Design Methodology & Scope
* **Thermodynamics & Equilibrium:** Vapor pressure relationships, temperature–composition ($T$-$x$-$y$) curves, and vapor–liquid equilibrium ($x$-$y$) diagrams[cite: 6, 8, 10, 11]
* **Material Balance & Reflux Selection:** Overall and component balances with recovery sizing, $q$-line construction, minimum reflux ratio determination, and operating reflux ratio trade-off evaluation across multiple reflux factors[cite: 12, 13, 15, 16, 18, 19, 20]
* **Stage & Feed Tray Determination:** Column temperature profile, molar average liquid viscosity, relative volatility, O'Connell overall efficiency correlation, actual tray count, and Kirkbride feed location estimation[cite: 22, 25, 27, 28]
* **Column & Tray Hydraulics:** Flow parameter ($F_{LV}$) evaluation, flooding-based diameter sizing, tray spacing selection, single-pass cross-flow layout, active and downcomer areas, perforation and weir geometry, weeping and entrainment checks, plate pressure drop, downcomer backup, and downcomer residence time verification[cite: 32, 35, 36, 40, 41, 42, 43, 46, 49, 52, 56, 59]
* **CAD & General Arrangement:** Three-dimensional assembly modeling in **Solid Edge 2024** (`Column_G13_assembly.asm`) paired with a general arrangement drawing[cite: 64]

## Repository Contents
* `Column design- G13.pdf` — Complete CH2180 design report covering VLE data, McCabe–Thiele analysis, efficiency, column and tray sizing, and hydraulic checks[cite: 1, 2, 64]
* `Column_G13_GA_drawing.pdf` — General arrangement drawing of the designed column[cite: 64]
* `Column_G13_assembly.asm` — Solid Edge 2024 assembly model of the distillation column[cite: 64]
* `Columndiameter1.xlsx` — Spreadsheet calculations for column diameter and hydraulic sizing[cite: 64]
* `Efficiency.xlsx` — Spreadsheet calculations for temperature, viscosity, volatility, and tray efficiency[cite: 64]
* `molar flow rates.xlsx` — Spreadsheet calculations for vapor and liquid flow rates across stages[cite: 64]
