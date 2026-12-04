# Non-Isolated DC-DC Converters: Buck & Boost Simulation (LTspice)

This repository contains transient circuit simulations and performance analyses of **Buck (Step-Down)** and **Boost (Step-Up)** DC-DC switching converters implemented in **LTspice (v26.0.2)**. Unlike ideal behavioral models, both topologies incorporate discrete power MOSFETs, fast-recovery rectifier diodes, inductor Equivalent Series Resistance (ESR), and dedicated PWM + floating/low-side gate-driver subcircuits (`switching.lib`) to capture realistic switching dynamics, startup transients, and conduction losses.

---

## 📂 Repository Structure

```text
├── buck-converter/
│   ├── buck.asc                  # Buck converter LTspice schematic
│   ├── switching.lib             # Custom PWM & gate driver subcircuit models
│   └── waveforms/                # Buck schematic & waveform screenshots
├── boost-converter/
│   ├── boost.asc                 # Boost converter LTspice schematic
│   ├── switching.lib             # Custom PWM & gate driver subcircuit models
│   └── waveforms/                # Boost schematic & waveform screenshots
├── .gitignore                    # Ignores generated .net, .raw, .log, and .fft files
└── README.md
```

---

## ⚡ 1. Buck Converter (Step-Down)

### Circuit Parameters
| Parameter / Component | Symbol / Ref | Value / Part Number | Description |
| :--- | :---: | :---: | :--- |
| **Input Voltage** | $V_g$ | $24\text{ V}$ | DC input supply |
| **Duty Cycle & Frequency** | $D, f_s$ | $0.60$ ($60\%$), $100\text{ kHz}$ | PWM modulation ($V_M = 1\text{ V}$) |
| **Power MOSFET** | $M_1$ | `IRFS4010` | High-side N-Channel Power MOSFET |
| **Freewheeling Diode** | $D_1$ | `RF1601NS2D` | Fast-recovery rectifier diode |
| **Filter Inductor & ESR** | $L_1, R_L$ | $40\text{ }\mu\text{H}, 100\text{ m}\Omega$ | Output filter inductor with series resistance |
| **Output Capacitor** | $C_1$ | $22\text{ }\mu\text{F}$ | Output voltage ripple filtering |
| **Load Resistance** | $R_{\text{load}}$ | $5\text{ }\Omega$ | Resistive load |
| **Floating Gate Driver** | $V_{\text{driver}}, R_1$ | $12\text{ V}, 5\text{ }\Omega$ | Floating gate drive supply ($I_{\max} = 3\text{ A}$) referenced to $V_{\text{sw}}$ |
| **Simulation Directive** | `.tran` | `5 ms` (`20 ns` max step) | `.tran 0 5msec 0 20e-9 startup uic` with `reltol=0.0005` |

### Theoretical vs. Simulated Performance
* **Theoretical Ideal Output:**
  $$V_{\text{out, ideal}} = D \cdot V_g = 0.60 \times 24\text{ V} = 14.4\text{ V}$$
* **Simulated Steady-State Output:** Settles at **$\approx 13.95\text{ V}$** after $\sim 0.8\text{ ms}$, accounting for conduction drops across $R_L$ ($100\text{ m}\Omega$), MOSFET $R_{DS(\text{on})}$, and the freewheeling diode forward voltage ($V_F$).
* **Transient Startup Behavior:** Starting from $0\text{ V}$ (`startup uic`), the inductor inrush current $I(L_1)$ peaks at **$\approx 11.4\text{ A}$** ($t \approx 0.08\text{ ms}$), producing a damped output voltage overshoot up to **$\approx 21.8\text{ V}$** ($t \approx 0.12\text{ ms}$) before stabilizing.
* **Conduction Mode:** In steady state, $I(L_1)$ oscillates continuously around **$\approx 2.8\text{ A}$** ($\Delta I_L \approx 1.4\text{ A}$, ranging from $2.1\text{ A}$ to $3.5\text{ A}$) without reaching zero, confirming **Continuous Conduction Mode (CCM)** operation while supplying **$\approx 2.79\text{ A}$** to the $5\text{ }\Omega$ load.

---

## ⚡ 2. Boost Converter (Step-Up)

### Circuit Parameters
| Parameter / Component | Symbol / Ref | Value / Part Number | Description |
| :--- | :---: | :---: | :--- |
| **Input Voltage** | $V_g$ | $24\text{ V}$ | DC input supply |
| **Duty Cycle & Frequency** | $D, f_s$ | $0.40$ ($40\%$), $100\text{ kHz}$ | PWM modulation ($V_M = 1\text{ V}$) |
| **Power MOSFET** | $M_1$ | `IRFS4010` | Low-side N-Channel Power MOSFET |
| **Boost Diode** | $D_1$ | `RF1601NS2D` | Output fast-recovery rectifier diode |
| **Inductor & ESR** | $L_1, R_L$ | $100\text{ }\mu\text{H}, 100\text{ m}\Omega$ | Energy storage inductor with series resistance |
| **Output Capacitor** | $C_1$ | $33\text{ }\mu\text{F}$ (`ic=20`) | Output filter capacitor initialized at $20\text{ V}$ |
| **Load Resistance** | $R_{\text{load}}$ | $20\text{ }\Omega$ | Resistive load |
| **Gate Driver** | $V_{\text{driver}}, R_g$ | $12\text{ V}, 10\text{ }\Omega$ | Ground-referenced gate driver ($I_{\max} = 3\text{ A}$) |
| **Simulation Directive** | `.tran` | `5 ms` (`20 ns` max step) | `.tran 0 5msec 10n 20e-9 uic` with `reltol=0.0005` |

### Theoretical vs. Simulated Performance
* **Theoretical Ideal Output:**
  $$V_{\text{out, ideal}} = \frac{V_g}{1 - D} = \frac{24\text{ V}}{1 - 0.40} = 40.0\text{ V}$$
* **Simulated Steady-State Output:** Settles at **$\approx 39.2\text{ V}$** after $\sim 2.5\text{ ms}$, reflecting conduction losses across $R_L$ ($100\text{ m}\Omega$), MOSFET $R_{DS(\text{on})}$, and the forward voltage drop of `RF1601NS2D`.
* **Transient Startup Behavior:** Starting from `ic=20 V`, the inductor current $I(L_1)$ peaks at **$\approx 13.5\text{ A}$** ($t \approx 0.18\text{ ms}$), causing a damped output voltage overshoot up to **$\approx 53.0\text{ V}$** ($t \approx 0.35\text{ ms}$) before reaching steady state.
* **Conduction Mode:** In steady state, $I(L_1)$ oscillates continuously around **$\approx 3.4\text{ A}$** without dropping to zero, confirming **Continuous Conduction Mode (CCM)** operation while delivering **$\approx 1.96\text{ A}$** to the $20\text{ }\Omega$ load.

---

## 📊 Summary Comparison

| Metric | Buck Converter | Boost Converter |
| :--- | :---: | :---: |
| **Input Voltage ($V_g$)** | $24.0\text{ V}$ | $24.0\text{ V}$ |
| **Duty Cycle ($D$)** | $0.60$ | $0.40$ |
| **Theoretical $V_{\text{out}}$** | $14.40\text{ V}$ | $40.00\text{ V}$ |
| **Simulated $V_{\text{out}}$ (Steady-State)** | $\approx 13.95\text{ V}$ | $\approx 39.20\text{ V}$ |
| **Peak Startup Overshoot ($V_{\text{out, max}}$)** | $\approx 21.8\text{ V}$ | $\approx 53.0\text{ V}$ |
| **Peak Inrush Current ($I_{L,\text{peak}}$)** | $\approx 11.4\text{ A}$ | $\approx 13.5\text{ A}$ |
| **Steady-State Inductor Current ($I_{L,\text{avg}}$)** | $\approx 2.80\text{ A}$ (CCM) | $\approx 3.40\text{ A}$ (CCM) |
| **Steady-State Load Current ($I_{\text{load}}$)** | $\approx 2.79\text{ A}$ ($5\text{ }\Omega$) | $\approx 1.96\text{ A}$ ($20\text{ }\Omega$) |

---

## 🖼️ Waveforms & Visuals

### Buck Converter
![Buck Converter Schematic](buck-converter/waveforms/Buck_schematic.png)
![Buck Output Voltage](buck-converter/waveforms/Buck_Voltage_graphic.png)
![Buck Inductor Current](buck-converter/waveforms/Buck_Current_graphic.png)

### Boost Converter
![Boost Converter Schematic](boost-converter/waveforms/Boost_schematic.png)
![Boost Output Voltage](boost-converter/waveforms/Boost_Voltage_graphic.png)
![Boost Inductor Current](boost-converter/waveforms/Boost_Current_graphic.png)

---

## 🚀 How to Run

1. Install **LTspice** (tested on LTspice 26.0.2).
2. Clone the repository:
   ```bash
   git clone [https://github.com/TofigHaydarov/dc-dc-converter-ltspice.git](https://github.com/TofigHaydarov/dc-dc-converter-ltspice.git)
   ```
3. Open `buck.asc` or `boost.asc` (ensure `switching.lib` and any custom `.asy` symbol files remain in the same directory as the `.asc` file).
4. Press **Run** (`Alt + R`) to execute the transient simulation.
