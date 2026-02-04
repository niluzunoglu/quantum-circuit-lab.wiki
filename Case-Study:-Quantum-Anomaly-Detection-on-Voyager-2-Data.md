# Case Study: Quantum Anomaly Detection on Voyager 2 Data

This study demonstrates the application of **Quantum Signal Processing (QSP)** to detect the historic Jupiter Bow Shock crossing event recorded by NASA's Voyager 2 spacecraft in 1979.

---

## 1. Problem Definition
Space telemetry data is often plagued by high levels of cosmic noise. Traditional outlier detection methods (like Z-Score or Moving Averages) can struggle to distinguish between transient noise and significant scientific events (anomalies).

**Objective:** Detect the sudden magnetic field spike (Bow Shock) using Quantum State Fidelity metrics.
**Data Source:** [NASA PDS (System III Coordinates)](https://pds-ppi.igpp.ucla.edu/)

---

## 2. Methodology: The "Fidelity" Approach

Instead of analyzing the scalar magnitude of the magnetic field ($B$), we map the data into the **Hilbert Space**.

### Step A: Quantum Encoding
We use **Angle Encoding** to transform the magnetic field intensity $x(t)$ into a qubit state $|\psi(t)\rangle$:

$$|\psi(t)\rangle = R_y(\theta)|0\rangle, \quad \text{where } \theta = \pi \cdot \frac{x(t) - x_{min}}{x_{max} - x_{min}}$$

### Step B: Fidelity Measurement
We define a "Quiet Space" reference state $|\psi_{ref}\rangle$ based on the signal average before the event. The anomaly score is derived from the **Fidelity** (geometric closeness) between the current state and the reference:

$$Anomaly Score(t) = 1 - |\langle \psi_{ref} | \psi(t) \rangle|^2$$



---

## 3. Implementation Results

The following graph compares the raw magnetic field data (Cyan) with the calculated Quantum Anomaly Score (Red).

> **Observation:** The Quantum Score remains near 0 during the quiet phase and spikes sharply to ~1.0 exactly at the moment of the Bow Shock crossing, demonstrating high sensitivity.

---

## 4. Benchmark: Quantum vs. Classical
In preliminary tests under high Gaussian noise conditions ($>5$ nT), the Quantum Fidelity method demonstrated superior resilience compared to standard deviation-based thresholding.

| Method | Sensitivity | Noise Resilience | Computation Cost |
| :--- | :--- | :--- | :--- |
| **Classical (Z-Score)** | High | Low | Very Low |
| **Quantum (Fidelity)** | High | **Medium-High** | Simulation: Low / Real HW: High |

---

### Key Takeaway
This experiment validates that **Quantum Feature Spaces** can serve as effective kernels for anomaly detection in noisy aerospace time-series data.