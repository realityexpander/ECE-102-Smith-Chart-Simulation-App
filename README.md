# ECE-102 Interactive Smith Chart & VNA Laboratory

An offline RF laboratory for exploring impedance, reflection, transmission lines and matching. 

<img width="878" alt="image" src="https://github.com/user-attachments/assets/abdddd00-d16e-4365-8fba-7d2eee57c31c" />

Link to live app: https://realityexpander.github.io/ECE-102-Smith-Chart-Simulation-App/

Link to Student How-to guide: https://realityexpander.github.io/ECE-102-Smith-Chart-Simulation-App/ECE-102-Student-Guide.pdf

## Run locally

Download **index.html** and open it in a modern browser. The HTML contains the simulator, equations, diagrams and all 17 guided experiments. No installation, internet connection, local server or calculator library is required. The README is optional. For GitHub Pages, copy the HTML to the publishing directory as **index.html**.

The lab opens on a live, uncalibrated series RLC circuit. Use **Lab guide** to start with a simpler load. Numbers beside sliders are editable. Press Enter or move focus away to commit a typed value. The sun or moon switches themes. Display preferences are saved where browser storage is available. Save a JSON setup to preserve an experiment between sessions.

Link to public conversation for app: https://chatgpt.com/share/6b2aaf37-1658-83ea-a4d8-3eb426061df0

Link to public conversation for student guide: https://chatgpt.com/s/cx_6b2aafa44094819194a8f5f0e31a7730

Link to public conversation for quiz app: https://share.gemini.google/bOwHjNpLPOfP

Dev link to conversation: https://chatgpt.com/g/g-p-6b282f710a6c8191b2852315d7042f23-ece-102-smith-chart-simulation/c/6b282f72-3dfc-83ea-8c0e-e99050222bd4

Dev link to student guide pdf: https://chatgpt.com/local/6b28adc2-43f8-83e9-a5d2-39ac5de0717b

Dev link to Quiz app: https://gemini.google.com/app/42591e16236a7bb5

## First experiment · calibrate and rotate a load

1. Open **Lab guide → 01 Calibrate a virtual VNA**. Leave the reference at 50 Ω. The detector initially shows the error of a raw measurement.
2. In **Calibration**, select **Measure OPEN**, **Measure SHORT**, **Measure LOAD**, then **Apply calibration**. Each action connects and records the next standard. Alternatively select a standard icon first to preview it. The lab reconnects the DUT after correction.
3. The matched termination now measures 50 + j0 Ω. Select **View raw** to see the error again. Choose **Use correction** to return. The checkbox beneath the chart overlays the other trace.
4. Choose **100 Ω termination** in Circuit. The line starts at 0 m in this lab. With M1 at 100 MHz, select **λ / 4** and then **λ / 2**. The shortcuts set the physical length at that instant. Moving the marker later leaves the length fixed.

| Cable setting | Input impedance | VSWR | Reflected power |
| --- | ---: | ---: | ---: |
| 0 m | 100 Ω | 2.00:1 | 11.11% |
| λ / 4, about 0.495 m | 25 Ω | 2.00:1 | 11.11% |
| λ / 2, about 0.989 m | 100 Ω | 2.00:1 | 11.11% |

These results use lossless 50 Ω coax with velocity factor 0.66. A quarter wavelength rotates the reflection coefficient by 180°. A half wavelength completes one lap. To match this 100 Ω load with a quarter-wave section, set its impedance to approximately 70.71 Ω at the design frequency.

<img width="666" alt="image" src="https://github.com/user-attachments/assets/5804b08b-0f48-46d4-a6ae-b3b9f4e1a742" />


## Instrument controls

| Control | How to use it |
| --- | --- |
| Sweep | Choose 0.1–6000 MHz, 101–1601 samples, a 10–300 Ω reference, and linear or logarithmic spacing. A sweep change clears calibration. |
| Circuit | Choose one of 24 models. L uses nH and C uses pF. The complex R + jX load holds its reactance constant with frequency. An actual L or C changes reactance with frequency. |
| Cable | Choose a line model and adjust physical length, line impedance, velocity factor or loss in dB/m at 100 MHz. The line impedance and the VNA reference are independent. |
| Smith chart | Select Z, Y or Z+Y. Solid grid lines in combined mode show impedance. Dashed grid lines show admittance. The blue trace is the sweep, the circle marks its start and the square marks its end. Yellow identifies the active marker and its constant-VSWR circle. |
| Chart tools | The sliders icon opens grid, pan, edit and PNG controls. Hover to inspect a point. Shift-drag to pan, use +/− to zoom and the target to recenter. The outer scale reads wavelengths toward the source, clockwise from open. |
| Edit load | Switches to a direct, calibrated R + jX load, removes the line length and matching network, and clears noise. Drag inside the disk to set R and X within their control limits. Choose **Exit tool** when done. Save your setup first to recover the previous circuit. |
| Markers | Click or drag along the trace or frequency graph. Use the marker slider or enter a frequency for exact placement. Add up to five markers with **+**. The three-dot menu shows details and removes markers. At a crossing or a stationary trace, use the frequency graph to choose the branch. |
| Matching | Elements are numbered from load toward source. Point 0 is the original load. The dashed path shows ideal-plane transformations at the active frequency including the selected component losses. The measurement marker also includes any cable and instrument effects. |
| Hold trace | Store up to three comparison traces, including imports. Remove one using ×. Changing the reference impedance clears incompatible overlays. |
| Response | Choose reflection magnitude, return loss, VSWR, impedance, R/X, phase, power, transmission, insertion loss, group delay or TDR. **Find best match** minimizes sampled reflection over the sweep. |
| Waves | Play, pause, advance 15°, or reset. Select voltage, current, standing envelopes or a fault pulse. Animation speed is independent of electrical frequency. A nonzero length is required. |
| Live equations | Compare ideal cable-end and port impedances with the instrument reading. Open **Theory guide** for the underlying equations. |

## Calibration and matching

**Calibration → Setup** selects the reference plane. At the VNA port the cable is part of the measurement. At the cable end, SOL removes the fixture response. Changing the cable after cable-end calibration requires new standards. Setup also provides receiver noise, adapter series inductance, connector shunt capacitance and extra delay.

The one-port model uses complex directivity D, reflection tracking T and source match M. The simulated raw reading is m = D + TΓ/(1 − MΓ). The three standards determine the correction Γ = (m − D)/(T + M(m − D)). Standards are noiseless and the optional measurement noise is repeatable. Raw or noisy readings may fall outside the passive disk. Undefined readings appear as a dash.

For forward transmission, select an RC low-pass, RC high-pass or matched termination. Complete SOL, open **Setup**, measure **Isolation** and then **Through**. Select S₂₁ in Frequency response. This is a simplified forward leakage and tracking correction. It does not implement a full twelve-term two-port calibration.

**Auto match** replaces the network with an ideal L solution at the active marker. **Alternate** selects the other solution where available. Both reset component Q and tolerance shift. The target is the reference impedance at the cable end. A mismatched line can still transform that impedance at the port. A lossless L match requires finite positive load resistance. Use a real resistive load for the quarter-wave transformer preset.

Manual networks include series and shunt R, L and C, line sections, open and short stubs, Pi, T, single and double stubs, and a custom ladder of up to ten elements. The line and stubs use the selected velocity factor. Use E12 rounding, finite component Q and a common value shift to explore sensitivity. The parts remain fixed when the marker moves. Use **Clear** before switching to an unrelated circuit if you want to remove the network.

## Guided experiments

| Level | Experiments |
| --- | --- |
| Fundamentals | 01 SOL calibration · 02 Open, short and match · 03 Resistance · 04 Reactance · 05 Series RC sweep · 06 Series resonance |
| Transmission lines | 07 Impedance rotation · 08 Quarter-wave transformation · 09 Cable attenuation |
| RF design and measurement | 10 Match 100 Ω · 11 Tune an antenna model · 12 Build an L-network · 13 Compare bandwidths · 14 Locate a fault · 15 Capacitor self-resonance · 16 Calibration error · 17 Two-port filter |

Each lab loads its own settings and provides a **What to look for** explanation. Labs 02–17 include SOL. Lab 17 also includes forward correction.

External learning about VNA's by Rhode & Schwartz, "Vector Network Analyzer Fundamentals": 
https://rohdeschwarz.talentlms.com/plus/catalog/courses/129

External learning about Cable and Antenna Test Fundamentals:
https://rohdeschwarz.talentlms.com/plus/my/training/162

## Local files

Use **Files** to import, save or export. Files are processed in the browser. No live USB connection to a VNA is needed.

- **JSON** saves sweep, circuit, matching components, markers, display settings and completed calibration state. It excludes held traces, partial calibration captures and animation position.
- **Touchstone 1.x** imports ordinary ascending-frequency S1P and S2P files in RI, MA or DB format with Hz, kHz, MHz or GHz units. The real reference impedance must match the current reference. S2P imports use S₁₁ and S₂₁. Imported data appears as an overlay. Marker readouts and TDR continue to use the simulated DUT.
- **CSV** accepts three or five numeric columns in the order below. Frequencies default to Hz. Real and imaginary values are linear ratios. An optional header may identify kHz, MHz or GHz.
- **CSV and S1P exports** use the displayed sweep. **S2P export** uses the ideal reciprocal network at the selected plane, with parameter order S₁₁, S₂₁, S₁₂, S₂₂. The network model includes configured component and cable losses.
- **PNG** saves the chart or response canvas. **Download source** saves the HTML. Import limits are 16 MB per file and 100,000 trace points.

Example CSV for a constant 100 Ω load on a 50 Ω reference

```csv
Hz,S11_Re,S11_Im
10000000,0.3333333333,0
100000000,0.3333333333,0
300000000,0.3333333333,0
```

## Interpretation and limits

- Cable presets are approximate teaching models. Attenuation scales with the square root of frequency. The dipole and crystal use lumped equivalent circuits. The simulation range is independent of the operating range of any physical NanoVNA.
- Accepted power includes downstream dissipation. A lossy cable can improve the displayed return loss while delivering less power to the load. S₁₁ magnitude in dB and return loss have opposite signs.
- TDR plots a Hann-windowed bandpass echo magnitude from the simulated complex reflection sweep. Log sweeps are recalculated on a uniform grid. Nominal distance resolution is c·VF/(2·span). The unambiguous range is c·VF/(2·frequency step). The fault represents the termination at the chosen distance. The separate pulse animation uses a resistive approximation and loss at the marker.
- Narrow resonances and long cables can be undersampled. Narrow the frequency span or increase points. Group delay uses adjacent phase samples. Plot limits are 100 dB in magnitude, VSWR 100 and 100 kΩ for impedance. The impedance readout can show larger values or infinity.
- This educational simulator does not calibrate a physical instrument. Verify component and cable parameters on the bench before using the results in a design.

## Verification

The browser workflow was checked in Chrome. Numerical checks covered all 17 lab configurations and 24 circuit presets, both L-match solutions, SOL at both reference planes, simulated adapter errors, cable transformations, filter matrices, JSON restoration, and CSV and Touchstone round trips. The 10 m fault example produced a peak near 10.022 m at a nominal resolution of 0.168 m. A 75 + j25 Ω load matched to 50 + j0 Ω at 100 MHz in Lab 12.

© 2026 Chris Athanas
