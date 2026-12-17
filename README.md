# SIMULATION OF RC PHASE SHIFT AND WIEN BRIDGE OSCILLATORS USING LTspice

## 1. AIM

To design and simulate RC phase shift and Wien bridge oscillator circuits using LTspice and observe their sinusoidal output waveforms.

## 2. SOFTWARE REQUIRED

- LTspice

## 3. COMPONENTS REQUIRED

| S.No | Component | Value |
|---|---|---|
| 1 | Operational Amplifier | 2 |
| 2 | Resistors | 10 kΩ, 20 kΩ |
| 3 | Capacitors | 10 nF |
| 4 | DC Power Supply | ±12 V |

## 4. THEORY

An oscillator is an electronic circuit that generates a continuous periodic waveform without requiring an external input signal. RC oscillators are commonly used to generate sinusoidal signals at audio frequencies.

There are two types of RC oscillators considered in this experiment.

### A. RC PHASE SHIFT OSCILLATOR

An RC phase shift oscillator consists of an inverting amplifier and three RC sections connected in the feedback network.

Each RC section contributes a phase shift. The three RC sections provide a total phase shift of 180°, and the inverting amplifier provides another 180°.

Therefore, the total phase shift is 360°, satisfying the Barkhausen criterion for sustained oscillations.

The circuit produces a continuous sinusoidal output waveform.

### B. WIEN BRIDGE OSCILLATOR

A Wien bridge oscillator consists of an operational amplifier and a frequency-selective RC feedback network.

The feedback network contains a series RC circuit and a parallel RC circuit. At the oscillation frequency, the network provides zero phase shift.

For sustained oscillations, the amplifier gain must be 3 because the feedback attenuation is one-third.

The circuit produces a low-distortion sinusoidal output waveform.

## 5. CIRCUIT DESCRIPTION

### A. RC PHASE SHIFT OSCILLATOR

- An operational amplifier is connected in inverting configuration.
- Three RC sections are connected in the feedback network.
- The resistor and capacitor values determine the oscillation frequency.
- The amplifier provides the required gain.
- The output is a sinusoidal waveform.

### B. WIEN BRIDGE OSCILLATOR

- An operational amplifier is connected in non-inverting configuration.
- A series RC network is connected between output and the non-inverting input.
- A parallel RC network is connected between the non-inverting input and ground.
- Two resistors form the negative feedback network.
- The output is a sinusoidal waveform.

## 6. DESIGN SPECIFICATIONS

### A. RC PHASE SHIFT OSCILLATOR

| Parameter | Value |
|---|---|
| R | 10 kΩ |
| C | 10 nF |
| Number of RC sections | 3 |
| Amplifier gain | 29 or greater |

### B. WIEN BRIDGE OSCILLATOR

| Parameter | Value |
|---|---|
| R1 | 10 kΩ |
| R2 | 10 kΩ |
| R3 | 10 kΩ |
| Rf | 20 kΩ |
| Rg | 10 kΩ |
| C1 | 10 nF |
| C2 | 10 nF |
| Amplifier gain | 3 |

## 7. FORMULAE AND CALCULATIONS

### A. RC PHASE SHIFT OSCILLATOR

Oscillation frequency:

\[
f=\frac{1}{2\pi RC\sqrt{6}}
\]

Given:

\[
R=10k\Omega,\quad C=10nF
\]

Substituting:

\[
f=\frac{1}{2\pi(10\times10^3)(10\times10^{-9})\sqrt6}
\]

\[
\boxed{f=649.7\ Hz}
\]

Minimum amplifier gain:

\[
\boxed{A_v\geq29}
\]

### B. WIEN BRIDGE OSCILLATOR

Oscillation frequency:

\[
f=\frac{1}{2\pi RC}
\]

Given:

\[
R=10k\Omega,\quad C=10nF
\]

Substituting:

\[
f=\frac{1}{2\pi(10\times10^3)(10\times10^{-9})}
\]

\[
\boxed{f=1591.5\ Hz}
\]

Voltage gain:

\[
A_v=1+\frac{R_f}{R_g}
\]

\[
A_v=1+\frac{20k}{10k}
\]

\[
\boxed{A_v=3}
\]

## 8. SIMULATION PROCEDURE USING LTspice

1. Open LTspice software.
2. Select File and create a new schematic.
3. Place the operational amplifier component.
4. Connect the operational amplifier according to the RC phase shift oscillator configuration.
5. Connect three RC sections in the feedback network.
6. Set the resistor values to 10 kΩ and capacitor values to 10 nF.
7. Set the amplifier gain to at least 29.
8. Create the Wien bridge oscillator circuit using another operational amplifier.
9. Connect the series and parallel RC feedback networks.
10. Set the feedback resistor values to obtain an amplifier gain of 3.
11. Connect the required positive and negative power supplies.
12. Provide a small initial disturbance for starting oscillations.
13. Select Transient Analysis from the simulation settings.
14. Set the stop time to 20 ms.
15. Run the simulation.
16. Observe the sinusoidal output waveforms of both circuits.
17. Measure the oscillation frequency using the waveform viewer.

## 9. SIMULATION SETTINGS

| Parameter | RC Phase Shift | Wien Bridge |
|---|---:|---:|
| Analysis | Transient | Transient |
| Stop time | 20 ms | 20 ms |
| Resistance | 10 kΩ | 10 kΩ |
| Capacitance | 10 nF | 10 nF |
| Amplifier gain | ≥29 | 3 |
| Frequency | 649.7 Hz | 1591.5 Hz |

## 10. OBSERVATION TABLE

| S.No | Oscillator | Theoretical Frequency |
|---|---|---:|
| 1 | RC Phase Shift Oscillator | 649.7 Hz |
| 2 | Wien Bridge Oscillator | 1591.5 Hz |

## 11. SIMULATION OUTPUT

### A. RC PHASE SHIFT OSCILLATOR

The LTspice waveform viewer displays a continuous sinusoidal waveform. The theoretical oscillation frequency is approximately 649.7 Hz.

### B. WIEN BRIDGE OSCILLATOR

The LTspice waveform viewer displays a continuous sinusoidal waveform. The theoretical oscillation frequency is approximately 1591.5 Hz.

**Screenshots to be included:**

1. RC phase shift oscillator circuit schematic.
2. RC phase shift oscillator output waveform.
3. Wien bridge oscillator circuit schematic.
4. Wien bridge oscillator output waveform.

## 12. COMPARISON TABLE

| Parameter | RC Phase Shift | Wien Bridge |
|---|---|---|
| Feedback network | Three RC sections | Lead-lag RC network |
| Phase shift | 180° from RC network | 0° |
| Amplifier configuration | Inverting | Non-inverting |
| Required gain | At least 29 | 3 |
| Output waveform | Sinusoidal | Sinusoidal |
| Frequency | 649.7 Hz | 1591.5 Hz |
<img width="1911" height="878" alt="Screenshot 2026-11-03 192544" src="https://github.com/user-attachments/assets/f3fd7be4-f610-428e-be62-3b27ac65cd17" />
## 13. RESULT

Thus, the RC phase shift oscillator and Wien bridge oscillator circuits were designed and simulated using LTspice. The sinusoidal output waveforms were obtained, and their theoretical oscillation frequencies were calculated and verified.
