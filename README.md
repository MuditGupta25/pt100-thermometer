# PT100-Based Industrial Thermometer

A calibrated, standalone digital thermometer built around a **PT100 Platinum Resistance Temperature Detector (RTD)**, an **Arduino Uno**, a direct voltage-divider analog front-end, and a **16×2 JHD 162A parallel LCD**, housed in a custom 3D-modeled enclosure.

Developed for **EE1010 – Maths for Electrical Engineering** at **IIT Hyderabad** (Department of Electrical Engineering, ICDT) under **Prof. G. V. V. Sharma**.

| Team Member | Roll Number |
| :--- | :--- |
| Jaideep Singh | `EE26BTECH11213` |
| Mudit Gupta | `EE26BTECH11216` |

---

## Final Assembly

| Completed Setup | Live LCD Readout |
| :---: | :---: |
| ![Completed PT100 thermometer assembly](figs/final.jpeg) | ![Real-time temperature readout on 16x2 LCD](figs/final1.jpeg) |

---

## Features

- **PT100 RTD Sensing:** Measures temperature via resistance variations of a platinum element ($100\ \Omega$ at $0\,^\circ\text{C}$, governed by the IEC 60751 Callendar–Van Dusen relation).
- **Direct Voltage Divider:** Uses a fixed $120\ \Omega$ reference resistor ($R_{\text{ref}}$) fed directly into the Arduino Uno's 10-bit ADC on pin `A0`.
- **Software Noise Suppression:** Averages 25 consecutive ADC readings per update cycle (`4 ms` spacing) to stabilize live display values.
- **Empirical Quadratic LSQ Calibration:** Replaces ideal resistance equations with a second-order polynomial fitted in Python (`numpy.polyfit`) against a commercial reference pen thermometer ($\le 0.1\,^\circ\text{C}$ resolution) across heating and natural water-cooling runs.
- **4-Bit Parallel LCD Interface:** Streams real-time voltage and temperature to a 16×2 HD44780-compatible LCD (and Serial Monitor at `9600` baud).
- **Custom 3D Enclosure:** Includes both printable `.stl` parts and the full `.step` CAD model.

---

## Repository Structure

```text
pt100-thermometer/
├── figs/
│   ├── correct.jpeg        # Reference pen thermometer vs. calibrated LCD readout
│   ├── final.jpeg          # Completed thermometer assembly
│   ├── final1.jpeg         # Close-up of live LCD output
│   ├── lcdblocks.jpeg      # Solid black-blocks initialization fault during debugging
│   ├── lcdworking.jpeg     # Verified breadboard LCD output after Uno replacement
│   ├── perfboard_lcd.jpeg  # Final soldered perfboard circuit running live
│   ├── perfboard_rails.jpeg# Perfboard backside with dedicated +5V / GND rails
│   └── setup.jpeg          # Hot-water bath calibration setup
├── model/
│   ├── model_EE26BTECH11216_EE26BTECH11213_1.stl
│   └── model_EE26BTECH11216_EE26BTECH11213_2.stl
├── model_EE26BTECH11216_EE26BTECH11213.step
├── progress_log.pdf        # Compiled EE1010 project report (20 pages)
├── progress_log.tex        # LaTeX source for the project report
├── references.txt          # Reference links, docs, and acknowledgements
├── source_code.ino         # Final calibrated Arduino firmware
└── README.md
```

---

## Hardware & Bill of Materials

- 1× **Arduino Uno** (ATmega328P, 10-bit ADC, $V_{\text{ref}} = 5\text{ V}$)
- 1× **PT100 RTD Sensor**
- 1× **Reference Resistor** ($120\ \Omega$)
- 1× **JHD 162A 16×2 Parallel LCD** (HD44780 compatible)
- 1× **Potentiometer** ($22\ \text{k}\Omega$, LCD contrast control)
- **Perfboard** (2.54 mm pitch), breadboard (prototyping), and jumper/hookup wires
- **Calibration tools:** Reference pen thermometer ($\le 0.1\,^\circ\text{C}$ resolution) and electric kettle / water bath

### Pin Mapping (`source_code.ino`)

The final firmware initializes the display with `LiquidCrystal lcd(7, 6, 5, 4, 3, 2);`:

| LCD Pin | Name | Connected To | Function |
| :---: | :--- | :--- | :--- |
| 1 | `VSS` | Arduino `GND` | Ground reference |
| 2 | `VDD` | Arduino `+5V` | Logic power supply |
| 3 | `V0` | $22\ \text{k}\Omega$ pot wiper | Display contrast control |
| 4 | `RS` | Arduino `D7` | Register Select (command/data) |
| 5 | `R/W` | Arduino `GND` | Write-only mode |
| 6 | `E` | Arduino `D6` | Enable strobe |
| 7–10 | `D0`–`D3` | *Unconnected* | Unused in 4-bit mode |
| 11 | `D4` | Arduino `D5` | Data bus bit 4 |
| 12 | `D5` | Arduino `D4` | Data bus bit 5 |
| 13 | `D6` | Arduino `D3` | Data bus bit 6 |
| 14 | `D7` | Arduino `D2` | Data bus bit 7 |
| 15 | `A` | Arduino `+5V` | Backlight LED anode |
| 16 | `K` | Arduino `GND` | Backlight LED cathode |

- **PT100 Voltage Divider:** Series combination of the $120\ \Omega$ reference resistor and the PT100 probe across `+5V` and `GND`, with the midpoint node connected to **Arduino `A0`**.

---

## Calibration & Mathematical Model

Both the PT100 probe and the reference pen thermometer were submerged in hot water and logged as the water cooled naturally. After a second, denser dataset reduced drift at the temperature extremes, quadratic Least Squares (LSQ) regression was computed via `numpy.polyfit`:

$$T(V) = aV^2 + bV + c$$

where $V$ is the averaged voltage measured at `A0` and $T$ is the temperature in $^\circ\text{C}$.

### Final Coefficients

| Coefficient | Value |
| :---: | :---: |
| `a` | `82.25613492` |
| `b` | `-156.49781957` |
| `c` | `-78.32855762` |

### Verification Checkpoints

| Test Point | Reference ($^\circ\text{C}$) | Measured $V$ (V) | LCD Readout ($^\circ\text{C}$) | Error (LCD − Ref) |
| :--- | :---: | :---: | :---: | :---: |
| Ambient / Room | 27.2 | 2.429130 | 26.88 | −0.32 °C |
| Warm Water | 39.4 | 2.478006 | 38.963 | −0.44 °C |
| Mid-Range | 50.5 | 2.521994 | 50.171 | −0.33 °C |
| Hot Water | 76.2 | 2.619746 | 76.216 | +0.02 °C |
| Near-Boiling | 95.4 | 2.685630 | 94.657 | −0.74 °C |

---

## Build & Run

1. Open `source_code.ino` in the **Arduino IDE** (uses the built-in `LiquidCrystal.h` library).
2. Wire the LCD and PT100 voltage divider according to the pin mapping above.
3. Select **Board:** `Arduino Uno` and the corresponding serial port, then upload.
4. Open the **Serial Monitor** at `9600` baud to view readings alongside the LCD (`V: <voltage> V | Temp: <temperature> C`).
5. *(Optional)* Adjust the $22\ \text{k}\Omega$ potentiometer until the LCD text is crisp and readable.

To recalibrate with your own probe or resistor, collect $(V, T)$ pairs across your target range and run:

```python
import numpy as np

# Replace with your measured voltages (V) and reference temperatures (°C)
a, b, c = np.polyfit(V, T, deg=2)
print(f"a = {a:.8f}\nb = {b:.8f}\nc = {c:.8f}")
```

Update `A_COEFF`, `B_COEFF`, and `C_COEFF` in `source_code.ino` and re-upload.

---

## Engineering Journey & Debugging Highlights

| Breadboard Fault (`RS`/`E`/I/O) | Working Breadboard Output |
| :---: | :---: |
| ![LCD solid black blocks error](figs/lcdblocks.jpeg) | ![Working LCD on breadboard](figs/lcdworking.jpeg) |

| Perfboard Rails Soldering | Perfboard Live Run |
| :---: | :---: |
| ![Perfboard backside power rails](figs/perfboard_rails.jpeg) | ![Final soldered perfboard running](figs/perfboard_lcd.jpeg) |

| Water-Bath Calibration Setup | Reference vs. Calibrated LCD |
| :---: | :---: |
| ![Calibration water bath setup](figs/setup.jpeg) | ![Pen thermometer vs LCD comparison](figs/correct.jpeg) |

Key issues resolved during hardware integration:
- **Defective Arduino Uno:** Systematic isolation (backlight check, $V_0$ contrast sweep, pin continuity audit, Serial-only sensor polling) revealed damaged digital I/O pins (`D4`, `D6`) on the first board. Replacing the Uno restored normal HD44780 initialization.
- **Cold Solder Joints on Perfboard:** Tight `2.54 mm` pad pitch caused bridges and open joints on control lines `RS` and `E` (producing solid black blocks after soldering). Multimeter continuity probing and reflowing the joints resolved the issue.
- **Thermal Drift on Initial Fit:** Sparse extreme-temperature readings caused drift in the first polynomial fit; re-running the heating-and-cooling sweep with stabilized settling times tightened accuracy across $27\,^\circ\text{C}$–$95\,^\circ\text{C}$.

---

## 3D Enclosure

The `model/` directory contains the two printable `.stl` enclosure parts (top plate with rectangular LCD cutout/mounting holes and hollow housing with internal supports/access openings), and `model_EE26BTECH11216_EE26BTECH11213.step` contains the editable CAD assembly. Verify physical perfboard clearance and LCD cutout alignment before final printing.

---

## Documentation & References

- Full write-up: [`progress_log.pdf`](progress_log.pdf) (source: [`progress_log.tex`](progress_log.tex))
- Detailed sources and credits: [`references.txt`](references.txt)
- Primary references:
  - [gadepall/pt100](https://github.com/gadepall/pt100) — PT100 principle, circuit front-end, and LSQ formulation
  - [NumPy Documentation](https://numpy.org/doc/) — `numpy.polyfit` polynomial regression
  - IEC 60751 Callendar–Van Dusen coefficients & HD44780 / JHD 162A datasheets

## Acknowledgements

Thanks to **Prof. G. V. V. Sharma**, the **IIT Hyderabad ICDT lab staff and TAs** for equipment and testing support, and our classmates for debugging feedback. AI assistance (mainly Gemini) was acknowledged in `references.txt` for planning, troubleshooting guidance, and LaTeX preparation.
