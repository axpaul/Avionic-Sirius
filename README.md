# Avionic-Sirius — MotorShield Controller

*Électronique embarquée (carte actionneur / contrôleur moteurs DC) de la fusée expérimentale **Sirius** — Club **PICAS**, lancée au **C'Space 2024**.*

![MCU](https://img.shields.io/badge/MCU-STM32%20Nucleo--32%20(L432KC)-03234B?style=flat-square&logo=stmicroelectronics)
![Driver](https://img.shields.io/badge/Drivers-2%C3%97%20DRV8872DDA-CC0000?style=flat-square&logo=texasinstruments)
![Current Sense](https://img.shields.io/badge/Current%20Sense-2%C3%97%20INA381A3-CC0000?style=flat-square&logo=texasinstruments)
![PCB](https://img.shields.io/badge/PCB-4%20Couches%20%C2%B7%2036%C3%9790%20mm-2EA44F?style=flat-square)
![EDA](https://img.shields.io/badge/KiCad-10.0-314CB0?style=flat-square&logo=kicad)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey?style=flat-square)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![KiLaunch Hardware CI](https://github.com/axpaul/Avionic-Sirius/actions/workflows/kibot.yml/badge.svg)](https://github.com/axpaul/Avionic-Sirius/actions/workflows/kibot.yml)
[![Portail Fabrication & iBoM](https://img.shields.io/badge/GitHub%20Pages-iBoM%20%7C%20Sch%C3%A9ma%20%7C%20Gerbers-2f81f7?style=flat-square)](https://axpaul.github.io/Avionic-Sirius/)
[![View on BoardRepo](https://boardrepo.com/badge/github.svg?v=2)](https://boardrepo.com/b/fa9ed08d-94b8-41e5-9444-c8288ee143e9?ref=github-readme)

*CC BY-NC-SA 4.0 — Copyright © 2023–2024 **Paul Miailhe** (Club PICAS), all rights reserved.*

---

> **Livrables publics (générés automatiquement par [KiLaunch](https://github.com/axpaul/KiLaunch))** :  
> [Portail complet (iBoM interactive, rendus 3D, stock JLCPCB/LCSC, Gerbers)](https://axpaul.github.io/Avionic-Sirius/) · [Schéma PDF (local)](Document/MotorShield-schematic.pdf) · [Schéma PDF (Pages)](https://axpaul.github.io/Avionic-Sirius/Schematic/MotorShield-schematic.pdf) · [iBoM interactive](https://axpaul.github.io/Avionic-Sirius/BOM/MotorShield-ibom.html) · [Datasheets locales](Document/Datasheet/)

![Fusée expérimentale Sirius — C'Space 2024](Image/Fus%C3%A9e%20exp%C3%A9rimentale%20pour%20le%20C%E2%80%99Space%202024%20%281%29.png)

---

## 1. Vue d'ensemble

Le **MotorShield Controller** est une carte d'actionneur embarquée compacte ($36\text{ mm} \times 90\text{ mm}$, 4 couches) développée comme bouclier (*shield*) pour une carte **STM32 Nucleo-32** (ex. `NUCLEO-L432KC`, `NUCLEO-F303K8` ou `NUCLEO-F031K6`).

Conçue pour la baie avionique de la fusée expérimentale **Sirius** (C'Space 2024), elle assure :
- Le **pilotage indépendant de deux moteurs DC à balais** en pont en H (`DRV8872DDA`) avec contrôle PWM, retour de défaut matériel (`nFAULT`) et LEDs bicolores de sens de rotation.
- La **mesure de courant haute précision et détection matérielle de surintensité** sur chaque voie moteur via amplificateurs `INA381A3` et shunts Kelvin 4 broches de $22\text{ m}\Omega$ (`Vishay WSK2512`).
- Le **retour de position** via deux entrées d'encodeurs en quadrature (`ENCODER_1A/1B` et `ENCODER_2A/2B`).
- Le **conditionnement anti-rebond et anti-bruit** de 4 entrées d'interruptions / capteurs externes (`74HC14` à trigger de Schmitt + filtrage RC).
- Une **liaison série UART isolée galvaniquement** (`ADuM1281`, $3\text{ kV}_{\text{RMS}}$) vers le reste de l'avionique.
- Les **protections d'alimentation embarquées** (fusible réarmable PPTC, anti-inversion de polarité par P-MOSFET, diode TVS) ainsi qu'un **buzzer actif de signalisation** (`TMB12A05`).

---

## 2. Caractéristiques électriques & mécaniques

| Paramètre | Composant / Réf. | Spécification | Notes |
| :--- | :--- | :--- | :--- |
| **Microcontrôleur hôte** | `J1`, `J2` (2×15 broches 2,54 mm) | **STM32 Nucleo-32** (`L432KC` / `F303K8` / `F031K6`) | Alimentation `VCC` / `+5V` / `+3.3V` |
| **Format PCB** | `MotorShield.kicad_pcb` | **$36{,}0 \times 90{,}0\text{ mm}$**, **4 couches** | `F.Cu`, `In1.Cu`, `In2.Cu`, `B.Cu` · 4× trous M3 (`Ø3,2 mm`) |
| **Protection surintensité entrée** | `F1` (`1812L260/16MR`) | Fusible réarmable PPTC **$2{,}6\text{ A}$ / $16\text{ V}$** | Boîtier 1812 |
| **Protection inversion polarité** | `Q2` (`FDN360P`) | MOSFET canal P **$-30\text{ V}$ / $-2\text{ A}$** | Boîtier SOT-23 |
| **Protection transitoires (TVS)** | `D3` (`SMAJ14A`) | Diode TVS unidirectionnelle **$14\text{ V}$ / $400\text{ W}$** | Boîtier SMA (DO-214AC) |
| **Drivers moteurs DC (×2)** | `U5`, `U6` (`DRV8872DDAR`) | **$6{,}5\text{–}45\text{ V}$**, jusqu'à **$3{,}6\text{ A}$ crête** | Pont en H PWM, protections UVLO / OCP / TSD + `nFAULT` |
| **Capteurs de courant (×2)** | `IC1`, `IC2` (`INA381A3IDGSR`) | Gain **$100\text{ V/V}$**, $V_{\text{CM}}$ jusqu'à **$26\text{ V}$** | Amplificateur + comparateur de surintensité intégré |
| **Résistances shunt (×2)** | `R35`, `R36` (`WSK2512R0220FEA`) | **$22\text{ m}\Omega$ ±1 % / $1\text{ W}$** (Kelvin 4 broches) | Sensibilité sortie : **$2{,}2\text{ V/A}$** (`VOUT`) |
| **Seuil d'alerte surintensité** | `R37/R51`, `R38/R53` ($20\text{ k}\Omega / 10\text{ k}\Omega$) | **$V_{\text{CMPREF}} = 1{,}10\text{ V}$ → $I_{\text{ALERT}} = 0{,}50\text{ A}$** | Ajustable par pont diviseur sur `CMPREF` |
| **Isolateur numérique UART** | `U4` (`ADUM1281ARZ-RL7`) | Double voie bidirectionnelle, **$3\text{ kV}_{\text{RMS}}$ / $100\text{ Mbps}$** | Isolation complète `UART1` (`+3.3V-EXT` / `GNDD-EXT`) |
| **Mise en forme GPIO/IT** | `U1` (`74HC14`) | Hex inverseur à **trigger de Schmitt** ($2\text{–}6\text{ V}$) | Filtrage RC $10\text{ k}\Omega$ / $1\ \mu\text{F}$ ($\tau = 10\text{ ms}$) |
| **Signalisation sonore** | `BZ1` (`TMB12A05`) + `Q1` (`BSS138`) | Buzzer actif **$5\text{ V}$ / $2{,}4\text{ kHz}$ / $85\text{ dB}$** | Diode de roue libre `D1` (`1N4148WT`) |

---

## 3. Architecture matérielle & sous-systèmes

Le schéma est structuré de manière hiérarchique autour de 3 feuilles KiCad :
- [`MotorShield.kicad_sch`](MotorShield.kicad_sch) : feuille racine (interface Nucleo-32 `J1`/`J2`, alimentation & protections, buzzer et connectique externe `J3`–`J13`).
- [`Avionic_Motor.kicad_sch`](Avionic_Motor.kicad_sch) : étage de puissance double moteur (`U5`/`U6` `DRV8872DDA`), mesure de courant (`IC1`/`IC2` `INA381A3` + `R35`/`R36`), indicateurs LED de direction (`D4`–`D7`) et points de test (`TP1`–`TP8`).
- [`Avionic_GPIO.kicad_sch`](Avionic_GPIO.kicad_sch) : filtrage RC + trigger de Schmitt (`U1` `74HC14`), isolation galvanique `UART1` (`U4` `ADuM1281`), empreintes optionnelles optocoupleurs (`U2`/`U3` DNP) et cavaliers de routage (`JP1`–`JP8`).

### Alimentation & protections
L'entrée batterie `J8` (`+BATT`) traverse successivement le fusible réarmable PPTC **`F1`** (`1812L260/16MR`), le MOSFET canal P **`Q2`** (`FDN360P`) monté en protection contre l'inversion de polarité, et est protégée contre les surtensions par la diode TVS **`D3`** (`SMAJ14A`). Une LED bleue **`D2`** témoigne de la présence de `VCC`.

### Ponts en H (`DRV8872`) & indicateurs de direction
Chaque voie moteur est pilotée par un **`DRV8872DDA`** (`U5` pour Moteur 1, `U6` pour Moteur 2) alimenté respectivement par `VCCM1` et `VCCM2` en aval des shunts. Deux LEDs tête-bêche rouge/verte (`D4`/`D5` pour M1 et `D6`/`D7` pour M2, limitées par `750 Ω`) indiquent visuellement le sens de rotation sans instrumentation externe.

### Mesure de courant & comparateur (`INA381A3`)
Chaque moteur dispose d'une mesure de courant *high-side* sur shunt Kelvin 4 broches de $22\text{ m}\Omega$ (`R35`, `R36`) amplifiée par un **`INA381A3`** ($G = 100\text{ V/V}$) :

$$V_{\text{OUT}} = G \cdot R_{\text{SHUNT}} \cdot I_{\text{M}} = 2{,}2\ \text{V/A} \times I_{\text{M}}$$

Le comparateur interne reçoit la référence $V_{\text{CMPREF}} = 3{,}3\text{ V} \times \frac{10\text{ k}\Omega}{20\text{ k}\Omega + 10\text{ k}\Omega} = 1{,}10\text{ V}$, déclenchant la sortie open-drain `~{ALERT}` à $I_{\text{ALERT}} = 0{,}50\text{ A}$ (modifiable via `R37`/`R51` et `R38`/`R53`). Des résistances de sélection `0 Ω` (`R41`/`R43` sur M1 et `R42`/`R45` sur M2) permettent d'aiguiller vers les entrées ADC du MCU (`/ADC9`, `/ADC15`) soit la mesure analogique `VOUT`, soit le drapeau `~{ALERT}`.

### Configuration des cavaliers (`JP1`–`JP8`)
| Cavaliers | Fonction |
| :--- | :--- |
| **`JP1` – `JP4`** | Bypass direct des voies `IN_GPIO/IT_1..4` vers `GPIO/IT_1..4` (ou passage par filtre RC + trigger de Schmitt `74HC14` si ouvert) |
| **`JP5` – `JP6`** | Aiguillage des signaux `UART1-TX` / `UART1-RX` via les sorties mises en forme (`OUT_ISO_N1` / `OUT_ISO_N2`) |
| **`JP7` – `JP8`** | Bypass direct de l'isolateur galvanique `ADuM1281` (`UART1-RX-EXT` ↔ `UART1-RX`, `UART1-TX-EXT` ↔ `UART1-TX`) |

---

## 4. Connectique embarquée (`J1`–`J13`)

| Réf. | Type | Fonction | Brochage / Signaux |
| :--- | :--- | :--- | :--- |
| **`J1`, `J2`** | Embase femelle 1×15 (`2,54 mm`) | Support **STM32 Nucleo-32** | `PWM_1/2`, `ENCODER_1/2`, `ADC9/15`, `GPIO/IT_1..6`, `UART1/2`, `VCC`, `+5V`, `+3.3V`, `GND` |
| **`J8`** | JST EH 2 broches (`2,50 mm`) | Alimentation batterie | `1: +BATT` · `2: GND` |
| **`J10`** | JST EH 2 broches (`2,50 mm`) | Sortie **Moteur 1** | `1: OUTB_M1` · `2: OUTA_M1` |
| **`J13`** | JST EH 2 broches (`2,50 mm`) | Sortie **Moteur 2** | `1: OUTB_M2` · `2: OUTA_M2` |
| **`J7`** | JST EH 4 broches (`2,50 mm`) | **Encodeur Moteur 1** | `1: ENCODER_1A` · `2: ENCODER_1B` · `3: +3.3V` · `4: GND` |
| **`J11`** | JST EH 4 broches (`2,50 mm`) | **Encodeur Moteur 2** | `1: ENCODER_2B` · `2: ENCODER_2A` · `3: +3.3V` · `4: GND` |
| **`J4`, `J6`, `J5`, `J3`** | JST EH 2 broches (`2,50 mm`) | Entrées **GPIO / IT 1 à 4** | `1: IN_GPIO/IT_1..4` · `2: GND` |
| **`J9`** | JST EH 4 broches (`2,50 mm`) | **UART1 isolé galvaniquement** | `1: +3.3V-EXT` · `2: UART1-RX-EXT` · `3: UART1-TX-EXT` · `4: GNDD-EXT` |
| **`J12`** | JST EH 2 broches (`2,50 mm`) | **UART2 / ST-Link** (debug) | `1: UART2-STLINK` · `2: GND` |

---

## 5. Galerie matérielle & intégration

| Rendu 3D KiCad (MotorShield) | Assemblage 3D avec Nucleo-32 |
| :---: | :---: |
| ![Rendu 3D PCB](Image/image%20%281%29.png) | ![Assemblage 3D Nucleo-32](Image/Assemblage_v10.png) |

| Série de PCB fabriqués | Intégration vol dans la baie Sirius (`NUCLEO-L432KC`) |
| :---: | :---: |
| ![PCB fabriqués](Image/IMG_9967.jpg) | ![Intégration vol](Image/PXL_20240707_150430366.jpg) |

---

## 6. Structure du dépôt & CI/CD matérielle (KiLaunch)

```text
Avionic-Sirius/
├── .github/workflows/kibot.yml    # Pipeline CI/CD délégué à axpaul/KiLaunch@v1
├── MotorShield.kicad_pro          # Projet KiCad
├── MotorShield.kicad_sch          # Feuille schéma racine
├── Avionic_GPIO.kicad_sch         # Sous-feuille GPIO / Schmitt / Isolation UART
├── Avionic_Motor.kicad_sch        # Sous-feuille Drivers DRV8872 & INA381A3
├── MotorShield.kicad_pcb          # Routage PCB 4 couches (36 × 90 mm)
├── sym-lib-table                  # Table des symboles locaux (${KIPRJMOD})
├── Library/INA381A3QDGSRQ1/       # Symbole & empreinte personnalisés INA381
├── Document/
│   ├── MotorShield-schematic.pdf  # Schéma PDF à jour (export KiCad 10)
│   ├── Datasheet/                 # 14 fiches techniques locales + index README.md
│   ├── Reference/                 # Notes d'application TI & pinouts Nucleo-32
│   └── Mechanical/                # Plans mécaniques DXF (PCB-N1.dxf, PCB-N2.dxf)
└── Image/                         # Rendus 3D et photos d'intégration C'Space 2024
```

La CI matérielle ([`.github/workflows/kibot.yml`](.github/workflows/kibot.yml)) s'appuie sur **[`axpaul/KiLaunch`](https://github.com/axpaul/KiLaunch)** (KiCad 10 / KiBot) et génère automatiquement à chaque modification :
- Contrôle **ERC schéma** bloquant (0 erreur) et rapport **DRC PCB** ;
- **Schéma PDF**, **iBoM interactive**, **BOM ingénierie** (CSV/HTML) ;
- Pack de fabrication **JLCPCB 4 couches** (Gerbers + perçages `.zip`, BOM LCSC, CPL) ;
- Modèle **STEP 3D** et rendus **PNG Top/Bottom** ;
- **Vérification hebdomadaire live du stock JLCPCB / LCSC** de toute la BOM ;
- **Portail statique GitHub Pages** et **GitHub Releases** automatiques sur tag `v*`.

---

## 7. Licence

Ce projet matériel est distribué sous licence **Creative Commons Attribution - Pas d'Utilisation Commerciale - Partage dans les Mêmes Conditions 4.0 International (CC BY-NC-SA 4.0)**.

![CC BY-NC-SA 4.0](https://github.com/axpaul/Avionic-Marsaut1/blob/main/Cc-by-nc-sa_icon.svg.png)
