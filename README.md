# m4011-radiation-sonifier
[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey.svg)](#)
[![EDA: KiCad 9.0](https://img.shields.io/badge/EDA-KiCad%209.0-orange.svg)](#)
An experimental nuclear instrumentation testbed and real-time stochastic sonification platform built around an M4011 Geiger-Müller (GM) tube, a 400V regulated high-voltage bias stage, and a dual-core ESP32 acquisition/synthesis engine. 

Beyond real-time audio-visual telemetry, this platform is designed to characterize the statistical and physical behavior of gas-filled radiation detectors—including **Poisson arrival statistics, sub-Poisson variance (Fano factor / dead-time distortion), tube dead-time recovery, dark count floors, and electromagnetic/acoustic cross-coupling** between high-current audio stages and high-impedance HV front-ends.

---

## System Architecture & Signal Chain

The hardware is partitioned into an isolated high-voltage analog front-end (AFE) and a deterministic digital acquisition/DSP back-end:

1. **High-Voltage Bias & Ripple Filtering:** An `HIA4V1` boost converter (powered by an isolated `3.3V` rail from a Siglent `SPD1168X` bench supply) generates a `400V DC` plateau bias. A two-stage passive RC low-pass network (`Rf = 1 MΩ`, `C1 = 20 nF`, `C2 = 10–22 nF`) attenuates switching transients before the anode limiting resistor (`R1 = 4.65 MΩ`).
2. **Avalanche Quenching & Pulse Conditioning:** Ionizing events trigger a Townsend avalanche inside the M4011 halogen-quenched tube. Current pulses across the cathode load (`R2 = 22 kΩ`) forward-bias a `2N2222` NPN common-emitter inverter (`Q1`), translating positive cathode excursions into crisp active-low logic edges pulled up to `3.3V` (`R4 = 10 kΩ`).
3. **Microsecond Event Timestamping:** `GPIO34` captures falling edges via a hardware ISR (`registerPulse()`), recording inter-arrival times ($\Delta t$) with `1 µs` resolution (`micros()`) and enforcing a configurable `100 µs` software hold-off (`dt < 100`) to reject switch bounce and secondary after-pulsing.
4. **Non-Blocking DSP & Telemetry:** Event timestamps are streamed over UART (`115200 baud`) for offline statistical analysis while simultaneously driving a 6-voice I2S polyphonic synthesizer (`MAX98357A`, `22.05 kHz`) and a time-sliced SPI TFT display (`ILI9341`) paced by DMA buffer availability.

---

## Experimental & Physics Investigation Roadmap

The firmware and hardware architecture support five core experimental studies:

### 1. Poisson Arrival Statistics & Exponential Inter-Arrival Distributions
Radioactive decay is a memoryless homogeneous Poisson process where the probability of observing $k$ events in an interval $T$ follows:
$$P(X = k) = \frac{(\lambda T)^k e^{-\lambda T}}{k!}$$
* **Methodology:** Log continuous inter-arrival timestamps ($\Delta t_i = t_i - t_{i-1}$) over extended background runs (`SIMULATE_PULSES 0`) and compare empirical histograms against the theoretical exponential probability density function $f(\Delta t) = \lambda e^{-\lambda \Delta t}$ as well as synthetic Poisson baselines (`SIMULATE_PULSES 1`).
* **Objective:** Verify goodness-of-fit ($\chi^2$ and Kolmogorov-Smirnov tests) under low-flux background conditions where dead-time distortion is negligible.

### 2. Variance-to-Mean Ratio (Fano Factor) & Non-Paralyzable Dead-Time Distortion
For an ideal Poisson process, the index of dispersion (Fano factor, $F = \sigma^2 / \mu$) equals unity ($F = 1$). However, finite detector dead time ($\tau$) regularizes the pulse train at elevated count rates, compressing variance and driving $F < 1$:
$$F \approx (1 - n\tau)^2$$
where $n$ is the observed count rate.
* **Methodology:** Bin fixed-window counts across varying source-to-tube distances (or controlled synthetic rate sweeps) to measure the departure of $F$ from unity as dead-time losses mount.
* **Objective:** Extract the effective dead time $\tau$ of the M4011 + RC front-end by fitting observed count rates ($m$) against true interaction rates ($n$) using the non-paralyzable detector model $m = \frac{n}{1 + n\tau}$, and inspect the lower tail cutoff of the $\Delta t$ distribution (typically `~90–150 µs` for an M4011).

### 3. Dark Count Characterization & Plateau Stability
* **Methodology:** Shield the M4011 tube in a low-background enclosure (lead/iron shielding) and sweep the `HIA4V1` bias voltage across the Geiger plateau (`360V–420V`, verified via the 1001:1 HV divider test point).
* **Objective:** Quantify intrinsic dark counts caused by field emission, cosmic muon flux, and insulator leakage currents, and determine the plateau slope ($\text{\% per 100V}$).

### 4. Electro-Acoustic & EMI Cross-Coupling Study (Speaker Interference)
High-impedance GM anode/cathode nodes (`MΩ` regime) operating inches away from a Class-D switching amplifier (`MAX98357A`) and a `3Ω` voice coil are susceptible to both conducted ground bounce and microphonic/inductive coupling.
* **Methodology:** Compare baseline count rates and inter-arrival distributions across four isolation states:
  1. Audio muted (`VOLUME 0.0f`), speaker disconnected.
  2. Audio active at `VOLUME 0.20f` vs. elevated gain (`VOLUME 0.80f`) with a continuous low-frequency tone vs. transient clicks.
  3. Isolated bench supply (`SPD1168X`) powering the `HIA4V1` vs. shared `3.3V` rail from the ESP32 regulator.
* **Objective:** Quantify false-trigger rates induced by Class-D switching harmonics, supply rail sag, and mechanical acoustic vibration of the tube envelope/jumper leads.

### 5. Auditory Display & Psychophysical Pitch Mapping
* **Methodology:** Inter-arrival intervals ($\Delta t \in [20\text{ ms}, 4000\text{ ms}]$) are mapped logarithmically onto a 10-note C-major pentatonic array (`261.63 Hz` to `880.00 Hz`) via:
  $$x = 1 - \frac{\ln(\Delta t_{\text{ms}}) - \ln(20)}{\ln(4000) - \ln(20)}$$
* **Objective:** Evaluate human auditory perception of stochastic rate fluctuations (burst clustering vs. uniform spacing) when logarithmic pitch mapping is paired with a `3 ms` broadband transient click.

---

## Hardware Implementation & Bill of Materials

### Active Modules & Test Equipment
* **MCU:** ESP32 Dev Module (Dual-Core Xtensa LX6 @ 240 MHz)
* **Detector:** M4011 Glass Geiger-Müller Tube (operating bias: `400V DC`)
* **HV Generator:** HIA4V1 DC-DC Boost Converter (isolated `3.3V` input)
* **Lab Power Supply:** Siglent SPD1168X Programmable Linear DC Supply (provides isolated `3.3V` HV rail and current-limit monitoring)
* **Audio Stage:** MAX98357A I2S Class-D Amplifier driving a `3Ω` speaker
* **Display:** ILI9341 2.4"/2.8" SPI TFT (`320×240`)

### High-Voltage & Pulse-Shaping Network
To prevent surface flashover and resistor voltage-coefficient drift at `400V`, critical high-voltage impedances are constructed from series/parallel arrays:

| Designator | Schematic Value | Physical Implementation | Engineering Role |
| :--- | :--- | :--- | :--- |
| **Rf** | `1 MΩ` | 1× `1 MΩ` resistor | Primary RC filter resistor for boost switching ripple |
| **R1** | `4.7 MΩ` | 4× `1 MΩ` + 1× `650 kΩ` in series (`4.65 MΩ`) | Anode current limiter; sets recovery time constant with tube capacitance |
| **R_div_hi** | `100 MΩ` | 10× `10 MΩ` in series (`100 MΩ` net) | High-voltage divider leg; distributes voltage stress across 10 bodies (`~40V` per resistor) |
| **R_div_lo** | `100 kΩ` | 1× `100 kΩ` resistor | Low-side divider leg (`to meter` calibration node; **1001:1** attenuation ratio) |
| **C1** | `22 nF` | 2× `10 nF` HV capacitors in parallel (`20 nF`) | Primary HV energy reservoir & ripple bypass |
| **C2** | `10–22 nF` | 1× `10–22 nF` HV capacitor | Secondary RC filter stage after `Rf` |
| **R2** | `22 kΩ` | 1× `22 kΩ` resistor | Cathode load resistor developing positive pulse voltage |
| **R3** | `4.7 kΩ` | 1× `4.7 kΩ` resistor | Base current-limiting resistor for `Q1` |
| **R4** | `10 kΩ` | 1× `10 kΩ` resistor | Collector pull-up to `3.3V` (`GPIO34` has no internal pull-up) |
| **Q1** | `2N2222` | NPN BJT | Signal conditioning & logic-level inversion (`FALLING` edge trigger) |

---

## Pinout & Interconnects

All ground references (`HV GND`, `SPD1168X CH2 GND`, `ESP32 GND`, `MAX98357A GND`, `ILI9341 GND`) are tied to a single star-ground bus[cite: 1].

| Subsystem | Signal | ESP32 Pin | Direction | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **GM Front-End** | `PULSE_IN` | `GPIO34` | Input (ISR) | Hardware `FALLING` interrupt; external `10 kΩ` pull-up (`R4`) |
| **I2S Audio** | `BCLK` | `GPIO26` | Output | Bit clock (`22.05 kHz × 32 bits`) |
| **I2S Audio** | `LRC` | `GPIO25` | Output | Word select / Left-Right clock |
| **I2S Audio** | `DIN` | `GPIO22` | Output | 16-bit stereo PCM stream (mono summed by amp) |
| **SPI Display** | `CS` | `GPIO5` | Output | TFT Chip Select |
| **SPI Display** | `RST` | `GPIO16` | Output | TFT Hardware Reset |
| **SPI Display** | `DC` | `GPIO17` | Output | Data/Command select |
| **SPI Display** | `MOSI` | `GPIO23` | Output | Hardware VSPI MOSI |
| **SPI Display** | `SCK` | `GPIO18` | Output | Hardware VSPI Clock |
| **SPI Display** | `MISO` | `GPIO19` | Input | Optional (`SDO`)[cite: 1] |

* **Power Rails:** `ILI9341` (`VCC`, `LED`) runs off the ESP32 `3V3` regulator. `MAX98357A` (`VIN`, `GAIN`) runs off `5V` (`VIN`), with `SD` left floating to sum left and right channels. `HIA4V1` is powered independently by an isolated `3.3V` channel on the `SPD1168X`[cite: 1].

---

## Bring-Up & Calibration Protocol

> **High-Voltage Safety:** The HV rail operates at **400V DC**. Discharge `C1` and `C2` through a bleed resistor before touching the HV stage. The prototype currently isolates the M4011 tube on a non-conductive LEGO test fixture while a dedicated 2-layer PCB (incorporating HV creepage slots and guard rings) is prepared.

1. **Stage 1 — DSP & Display Verification (`SIMULATE_PULSES 1`):**
   * Flash the firmware with `#define SIMULATE_PULSES 1`.
   * Confirm startup calibration tones (`440 Hz` and `660 Hz`) and verify exponential inter-arrival generation (`-ln(u) / SIM_RATE_HZ`) on the serial telemetry stream (`115200 baud`).
2. **Stage 2 — Interrupt Path & Noise Floor Check (`SIMULATE_PULSES 0`, HV Off):**
   * Set `#define SIMULATE_PULSES 0` with the `HIA4V1` unpowered.
   * Confirm `GPIO34 idle level: 1` on boot and verify ISR response (`100 µs` hold-off) by manually shorting `GPIO34` to `GND`.
3. **Stage 3 — HV Plateau Calibration (`SIMULATE_PULSES 0`, Tube Disconnected):**
   * Energize the `HIA4V1` at `3.3V` via the `SPD1168X` (set current limit to `~50–100 mA`).
   * Probe the `to meter` divider node with a standard `10 MΩ` input-impedance DMM and trim the `HIA4V1` potentiometer until the meter reads `~0.396V` (`400V` across the HV rail, accounting for the `100 kΩ || 10 MΩ` DMM loading).
4. **Stage 4 — Live Tube Acquisition:**
   * Power down, discharge `C1`/`C2`, mount the M4011 tube, and re-energize. Log serial telemetry (`pulse #<n> interval <dt> ms`) directly to CSV/Python for statistical analysis.

---

## Planned Hardware & Firmware Upgrades

* [ ] **Custom HV/AFE PCB:** Replace breadboard/jumper interconnects with a dedicated PCB featuring routed HV isolation slots, ground-plane guard rings around the `MΩ` anode nodes, and onboard test points to reduce parasitic leakage and speaker EMI coupling.
* [ ] **Microsecond Serial Telemetry Format:** Upgrade serial output to emit raw `g_lastUs` and `g_intervalUs` (`µs` precision instead of integer `ms` truncation) alongside a session sequence ID for exact dead-time and Fano factor regression.
* [ ] **Hardware Dead-Time Characterization:** Add an optional monostable or firmware-configurable hold-off sweep (`50 µs` to `500 µs`) to separate intrinsic tube recovery from after-pulsing.
* [ ] **ESP32 Arduino Core 3.x Migration:** Port legacy `driver/i2s.h` calls to `driver/i2s_std.h` (`ESP_I2S`).
