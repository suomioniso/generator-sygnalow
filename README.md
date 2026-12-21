# Generator sygnałów

Dwukanałowy generator sygnałów sterowany przez USB. Projekt ze studiów na Politechnice Wrocławskiej, wykonany w KiCadzie.

![Płytka od góry](docs/pcb-top.png)

## Budowa

| Arkusz | Plik | Zawartość |
|---|---|---|
| Zasilanie | `zasilanie.kicad_sch` | ±15 V z ±24 V (LM317, LM337), +5 V z +12 V (L7805) |
| uC | `untitled.kicad_sch` | ATmega32A ze złączem ISP (J2) i dwukanałowy przetwornik C/A DAC7612 na SPI |
| Komunikacja | `komunikacja.kicad_sch` | USB-C, FT232RL, izolator cyfrowy ADuM1401 |
| Filtry i wzmacniacze | `filtry.kicad_sch` | filtr dolnoprzepustowy Sallena-Keya i wzmacniacz z regulacją składowej stałej (ADA4622-2), wyjścia BNC |

Schemat w PDF: [docs/schemat.pdf](docs/schemat.pdf)

## Pliki

- `ppue_zal3.kicad_pro` – projekt, otwierać w KiCadzie 10
- `ppue_zal3.kicad_pcb` – płytka
- `ppue_zal3.kicad_dru` – dodatkowa reguła DRC dla otworu gniazda USB-C
- `graf.pretty/` – footprinty z grafikami na płytkę
- `lt1498/` – symbol i footprint LT1498
- `LT_spice/PPUE_ZAL_1.asc` – symulacja toru analogowego w LTspice (wymaga modelu ADA4622)
