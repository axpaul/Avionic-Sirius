# Datasheets — Avionic-Sirius (MotorShield)

Index des fiches techniques des composants actifs, discrets, protections, capteurs de courant et connecteurs utilisés sur **MotorShield (Avionic-Sirius)**.

| Réf. schéma | Composant | Rôle | Boîtier | Datasheet locale |
| :--- | :--- | :--- | :--- | :--- |
| `U1` | `74HC14` | Hex inverseur à trigger de Schmitt (2–6 V) | SOIC-14 | [SN74HC14.pdf](SN74HC14.pdf) |
| `U2`, `U3` *(DNP)* | `TLP292(TPL,E` *(ACPL-214)* | Optocoupleur entrée AC/DC 80 V / 3750 Vrms (optionnel non monté) | SOP-4 | [TLP292.pdf](TLP292.pdf) |
| `U4` | `ADUM1281ARZ-RL7` | Isolateur numérique bidirectionnel double voie 3 kVrms / 100 Mbps | SOIC-8 | [ADuM1281.pdf](ADuM1281.pdf) |
| `U5`, `U6` | `DRV8872DDAR` | Driver moteur DC pont en H 45 V / 3,6 A (`nFAULT`) | HTSOP-8-EP | [DRV8872.pdf](DRV8872.pdf) |
| `IC1`, `IC2` | `INA381A3IDGSR` | Amplificateur de mesure de courant 26 V / 100 V/V avec comparateur surintensité | VSSOP-10 | [INA381.pdf](INA381.pdf) |
| `R35`, `R36` | `WSK2512R0220FEA` | Résistance shunt Kelvin 4 broches 22 mΩ / 1 W / 1 % *(hors LCSC)* | 2512 | [WSK2512.pdf](WSK2512.pdf) |
| `Q1` | `BSS138` | MOSFET canal N 50 V / 340 mA (commande buzzer) | SOT-23 | [BSS138.pdf](BSS138.pdf) |
| `Q2` | `FDN360P` | MOSFET canal P 30 V / 2 A (protection inversion polarité) | SOT-23 | [FDN360P.pdf](FDN360P.pdf) |
| `D1` | `1N4148WT` | Diode de commutation rapide 100 V / 150 mA (roue libre buzzer) | SOD-523 | [1N4148WT.pdf](1N4148WT.pdf) |
| `D3` | `SMAJ14A` | Diode TVS unidirectionnelle 14 V / 400 W (protection alimentation) | SMA (DO-214AC) | [SMAJ14A.pdf](SMAJ14A.pdf) |
| `F1` | `1812L260/16MR` | Fusible réarmable PPTC 16 V / 2,6 A | 1812 | [1812L260_16MR.pdf](1812L260_16MR.pdf) |
| `BZ1` | `TMB12A05` | Buzzer électromagnétique actif 5 V / 2,4 kHz / 85 dB | Ø12×9,5 mm RM7,6 TH | [TMB12A05.pdf](TMB12A05.pdf) |
| `J1`, `J2` | `HX PM2.54-1x15P ZC` | Connecteurs femelles 15 broches pas 2,54 mm (STM32 Nucleo-32) | TH 2,54 mm | [HX_PM254_1x15P.pdf](HX_PM254_1x15P.pdf) |
| `J3`–`J13` | `B2B/B4B-EH-A(LF)(SN)` | Connecteurs JST EH pas 2,50 mm verticaux traversants | JST EH | [JST_EH.pdf](JST_EH.pdf) |
