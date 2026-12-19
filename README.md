# m4011-radiation-sonifier

[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey.svg)](#)
[![EDA: KiCad 9.0](https://img.shields.io/badge/EDA-KiCad%209.0-orange.svg)](#)

**An experimental testbed for radiation detection statistics and real-time sonification, built around an M4011 Geiger–Müller (GM) tube, a regulated 400 V bias supply, and an ESP32 microcontroller. Each accepted ionizing event triggers a note on a pentatonic scale while microsecond-resolution timestamps are logged over UART for later statistical analysis.**
<p align="center">
<img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/86d8267c-9bf4-47c5-a4cf-ef20cf48d971" />

</p> <br>

**Across ~30.5 hours of background acquisition, we recorded 33,666 accepted events in four primary runs (`run0`–`run3`), 479 events in a supplementary run, and 2 events in a high-voltage-off negative control. At the firmware's native 100 µs dead time, raw counts exhibit mild super-Poissonian (with a Fano factor of greater than 1) distribution at 1 s binning (Fano factor <i>F</i> = 1.0206, <i>p</i> &lt; 10<sup>-4</sup>). This variance is traced to a 0.61% population of secondary triggers (204 pulses) arriving between 100 µs–1 ms after a primary event, consistent with GM tube afterpulsing or front-end ringdown---the "after-vibration" of a sensor right after it sends out a pulse. Applying a 1.0 ms software dead time eliminates these secondary pulses and recovers stationary Poisson statistics across all tested timescales (1 s to 60 s).**
<br> <br>

**Watch the [video demonstration](https://www.youtube.com/watch?v=O2PKGvmKlGg) of the synthesizer in operation, showcasing real-time radiation detection, audio synthesis, and data acquisition. (Be sure to turn your volume all the way up, as the audio in our recording is a bit quiet.)**

## Results


| Metric | Result |
| :--- | :--- |
| Fano factor (1–60 s bins, filtered) | $0.9906\text{–}1.0020$ ($p = 0.49\text{–}0.99$) |
| Poisson $\chi^2$ goodness-of-fit | $p = 0.17\text{–}0.93$ |
| Inter-event waiting times | Exponential ($\text{CV} = 1.0004$, KS $p = 0.9705$) |
| Lag-1 autocorrelation | $r = -0.00798$ ($p = 0.1445$) |
| HV-off negative control | 2 events in 1,834 s ($0.0654\text{ CPM}$) |

The HV-off control confirms that the ESP32, SPI display, and Class-D audio amplifier introduce negligible interference to the data acquisition.
<p align="center">
<img width="99%" height="99%" alt="image" src="https://github.com/user-attachments/assets/3894d707-d612-4c5e-aa2b-6ded01075e92" />
<img width="1559" height="839" alt="image" src="https://github.com/user-attachments/assets/94d56490-e564-4324-8dad-34da2764f35f" />
<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/4330ef76-3e9b-4186-9acd-ca1029a13cbf" />
<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/fd119287-656c-4a43-a4b2-8abbdfee9092" />
<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/ba8a1b0c-4463-4099-bd11-200c281fcd43" />
</p>







---

## Hardware Architecture

The hardware is partitioned into a high-voltage analog front end that interfaces with the GM tube, and a digital back end responsible for microsecond timestamping, audio synthesis, and telemetry.

1. **High-voltage bias and filtering:** An HIA4V1 boost converter, powered from an isolated 3.3 V channel on a Siglent SPD1168X bench supply, generates ~400 V DC. A two-stage RC low-pass filter ($R_f = 1\text{ M}\Omega$, $C_1 = 20\text{ nF}$, $C_2 = 10\text{–}22\text{ nF}$) attenuates switching ripple prior to the anode limiting resistor ($R_1 = 4.65\text{ M}\Omega$).
2. **Pulse conditioning:** Ionization avalanches in the M4011 produce positive current pulses across the cathode load resistor ($R_2 = 22\text{ k}\Omega$). This signal drives a 2N2222 NPN inverter (`Q1`) with a $10\text{ k}\Omega$ pull-up (`R4`) to 3.3 V, presenting clean falling-edge logic pulses to the microcontroller.
3. **Timestamping:** An interrupt service routine (ISR) on `GPIO34` timestamps every falling edge using `esp_timer_get_time()`. Edges arriving within 100 µs of the previous accepted event are logged as rejected (`Accepted = 0`); all others are accepted (`Accepted = 1`) and queued for audio synthesis. A `STATUS` packet is emitted every 1 s with cumulative edge, rejection, and queue-drop counters.
4. **Synthesis:** Event and status records stream over UART at 115200 baud. Concurrently, each accepted event triggers a 6-voice polyphonic synthesizer over I2S (`MAX98357A`) and updates an `ILI9341` SPI display, paced by DMA buffer availability to prevent blocking.

(Across all acquisition runs, `Dropped_Total` remained 0, confirming lossless serial capture).

### Pitch Mapping

Inter-event intervals $\Delta t_{\text{ms}} \in [20, 4000]\text{ ms}$ are mapped logarithmically onto a 10-note C-major pentatonic scale (`C4`–`A5`, 261.63–880.00 Hz), accompanied by a 3 ms broadband transient click:

$$x = 1 - \frac{\ln(\Delta t_{\text{ms}}) - \ln(20)}{\ln(4000) - \ln(20)}$$

Because exponential waiting times are right-skewed, lower notes dominate the empirical distribution: `C4` accounts for 48.6% of triggered notes and `D4` for 17.1%.

---

## Data and Statistical Analysis

### Datasets

Six datasets were evaluated: four primary runs (`run0`–`run3`), one shorter supplementary run (`geiger_20261127_201109_601827`), and the HV-off control (`no HV data`).

### Preprocessing

Two systematic artifacts in the raw logs must be addressed prior to statistical analysis:

1. **Cutoff and HV-off startup transients:** Logs are truncated at the last complete `STATUS` timestamp because serial logging can stop mid-second (Ctrl+C), leaving a partial second at the end. Additionally, `run1`, `run2`, and `run3` begin with 4.6, 1.6, and 19.9 minutes of zero counts recorded before the 400 V bias was enabled. Retaining these unpowered intervals artificially inflates count variance (e.g., raising `run3`'s 60 s Fano factor to $2.159$), so all runs are trimmed to start at their first accepted event. <br>
<img width="1038" height="878" alt="image" src="https://github.com/user-attachments/assets/df25940f-fd63-47aa-ab10-22544aab33ff" /> <br>
3. **Secondary triggering (100 µs–1 ms):** Each primary avalanche generates ~1.6–2.1 rejected edges within the 100 µs firmware hold-off (65,834 rejected edges across `run0`–`run3`). A residual 204 events (0.61%) arrive between 100 µs and 1 ms—far above random coincidence at ~0.30 Hz—producing the observed super-Poissonian excess at 1 s binning.

### Count Statistics (`run0`–`run3` Combined)

Comparison of raw events ($\Delta t \ge 100\ \mu\text{s}$, $N_{\text{ev}} = 33{,}666$) and filtered events ($\Delta t \ge 1\text{ ms}$, $N_{\text{ev}} = 33{,}462$):

| Filter | Bin | $N_{\text{bins}}$ | Mean ($\bar{n}$) | Variance ($s^2$) | Fano ($s^2/\bar{n}$) | Fano $p$ | $\chi^2_{\text{GoF}}$ ($p$) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Raw ($\ge 100\ \mu\text{s}$) | 1 s | 109,784 | 0.3067 | 0.3130 | 1.0206 | $<0.0001$ | 43.97 ($<0.0001$) |
| Raw ($\ge 100\ \mu\text{s}$) | 10 s | 10,977 | 3.0668 | 3.0959 | 1.0095 | 0.4811 | 11.43 (0.2473) |
| Raw ($\ge 100\ \mu\text{s}$) | 60 s | 1,829 | 18.3991 | 18.6043 | 1.0112 | 0.7287 | 30.55 (0.1057) |
| Filtered ($\ge 1\text{ ms}$) | 1 s | 109,784 | 0.3048 | 0.3054 | 1.0020 | 0.6375 | 1.20 (0.7532) |
| Filtered ($\ge 1\text{ ms}$) | 5 s | 21,955 | 1.5240 | 1.5194 | 0.9969 | 0.7506 | 2.15 (0.9059) |
| Filtered ($\ge 1\text{ ms}$) | 10 s | 10,977 | 3.0482 | 3.0195 | 0.9906 | 0.4863 | 12.84 (0.1701) |
| Filtered ($\ge 1\text{ ms}$) | 30 s | 3,658 | 9.1438 | 9.1601 | 1.0018 | 0.9332 | 8.46 (0.9340) |
| Filtered ($\ge 1\text{ ms}$) | 60 s | 1,829 | 18.2876 | 18.2750 | 0.9993 | 0.9922 | 25.56 (0.2712) |

Overdispersion appears only at 1 s binning because sub-millisecond afterpulses nearly always fall into the same 1 s window as their parent event. The supplementary run (479 events, 16.68 CPM) is likewise consistent with a Poisson process ($F = 1.0274$, $p = 0.4191$ at 1 s).

### Waiting Times and Physical Random Bit Extraction

Across $33{,}458$ filtered intervals, the sample mean is $3.2807\text{ s}$ and standard deviation is $3.2821\text{ s}$ ($\text{CV} = 1.0004$), matching the theoretical unity CV of an exponential distribution. Fitting a shifted exponential ($\tau = 1\text{ ms}$) yields rate $\lambda = 0.3049\text{ s}^{-1}$ and Kolmogorov–Smirnov statistic $D = 0.00267$ ($p = 0.9705$).

Because consecutive intervals are uncorrelated ($r = -0.00798$, $p = 0.1445$), pairwise interval comparisons ($\Delta t_{2k} > \Delta t_{2k+1} \rightarrow 1$, else $0$) yield $16{,}729$ random bits with a ones fraction of $0.4964$ (exact binomial $p = 0.3616$), consistent with an unbiased physical entropy source.

---

## Hardware

### Major Components

* **MCU:** ESP32 Dev Module (dual-core Xtensa LX6, 240 MHz)
* **Detector:** M4011 glass Geiger–Müller tube, biased at 400 V DC
* **HV generator:** HIA4V1 DC–DC boost converter (isolated 3.3 V input)
* **Bench supply:** Siglent SPD1168X programmable linear supply (isolated 3.3 V rail with current monitoring)
* **Audio:** MAX98357A I2S Class-D amplifier driving a $3\ \Omega$ speaker
* **Display:** ILI9341 SPI TFT ($2.4\text{"}/2.8\text{"}$, $320 \times 240$)

### HV and Pulse-Shaping Network

High-value resistors and capacitors are implemented as series/parallel networks to prevent surface flashover and reduce voltage-coefficient drift at 400 V.

| Part | Nominal Value | Implementation | Function |
| :--- | :--- | :--- | :--- |
| `Rf` | $1\text{ M}\Omega$ | $1 \times 1\text{ M}\Omega$ | Series filter resistor for boost-converter ripple |
| `R1` | $4.7\text{ M}\Omega$ | $4 \times 1\text{ M}\Omega + 1 \times 650\text{ k}\Omega$ series ($4.65\text{ M}\Omega$ actual) | Anode current limiting; sets recovery time constant |
| `R_div_hi` | $100\text{ M}\Omega$ | $10 \times 10\text{ M}\Omega$ series | Upper HV divider leg (~40 V drop per resistor) |
| `R_div_lo` | $100\text{ k}\Omega$ | $1 \times 100\text{ k}\Omega$ | Lower HV divider leg (1001:1 ratio) |
| `C1` | $22\text{ nF}$ | $2 \times 10\text{ nF}$ HV caps parallel ($20\text{ nF}$ actual) | Primary HV reservoir and ripple bypass |
| `C2` | $10\text{–}22\text{ nF}$ | $1 \times$ HV cap | Secondary filter stage after `Rf` |
| `R2` | $22\text{ k}\Omega$ | $1 \times 22\text{ k}\Omega$ | Cathode load; develops positive pulse |
| `R3` | $4.7\text{ k}\Omega$ | $1 \times 4.7\text{ k}\Omega$ | Base current limiting for `Q1` |
| `R4` | $10\text{ k}\Omega$ | $1 \times 10\text{ k}\Omega$ | Pull-up to 3.3 V (`GPIO34` lacks internal pull-up) |
| `Q1` | 2N2222 | NPN BJT | Inverts cathode pulse to 3.3 V falling edge |

### Pinout and Power Distribution

All grounds (`HV GND`, `SPD1168X CH2 GND`, `ESP32`, `MAX98357A`, `ILI9341`) are tied to a single star-ground node.

| Subsystem | Signal | ESP32 Pin | Direction | Notes |
| :--- | :--- | :--- | :---: | :--- |
| GM front end | `PULSE_IN` | `GPIO34` | Input (ISR) | Falling-edge interrupt; external $10\text{ k}\Omega$ pull-up (`R4`) |
| I2S audio | `BCLK` | `GPIO26` | Output | Bit clock ($22.05\text{ kHz} \times 32\text{ bits}$) |
| I2S audio | `LRC` | `GPIO25` | Output | Word select |
| I2S audio | `DIN` | `GPIO22` | Output | 16-bit stereo PCM (mono-summed by amplifier) |
| SPI display | `CS` | `GPIO5` | Output | Chip select |
| SPI display | `RST` | `GPIO16` | Output | Reset |
| SPI display | `DC` | `GPIO17` | Output | Data/command |
| SPI display | `MOSI` | `GPIO23` | Output | VSPI MOSI |
| SPI display | `SCK` | `GPIO18` | Output | VSPI clock |
| SPI display | `MISO` | `GPIO19` | Input | Optional (`SDO`) |

* `ILI9341` (`VCC` and `LED`) is powered from the ESP32 3.3 V regulator.
* `MAX98357A` is powered from 5 V (`VIN`), with `SD` left floating for left/right channel mixing.
* `HIA4V1` is powered from its own isolated 3.3 V channel on the `SPD1168X`.

---

## Experiment Status & Roadmap

| Experiment | Status |
| :--- | :--- |
| Poisson statistics & exponential waiting times | **Complete.** Filtered data matches both models across all tested timescales. |
| Fano factor & dead-time characterization | **Partial.** Fano dispersion is characterized; at ~0.3 Hz, dead-time losses are negligible, so fitting the tube's true dead time requires a higher-rate source. |
| Dark counts & Geiger plateau curve | **Open.** Requires a shielded enclosure and a bias sweep from 360 V to 420 V. |
| Acoustic/amplifier EMI coupling | **Partial.** HV-off control shows zero measurable pickup; a systematic sweep across volume, frequency, and supply configurations remains open. |
