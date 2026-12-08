# pneudraulic-sim
The purpose of this program is to simulate hydraulic and pneumatic pressures of a HWIL system and continually test said pressures.

A physics-based Python simulation framework for modeling coupled pneudraulic systems, including double-acting hydraulic actuators, gas-charged accumulators, and shock-absorbing landing gear struts.

Built to replicate real-world fluid-power test stand dynamics—capturing pressure transients, fluid compressibility, and mechanical damping using stiff ODE solvers.

---

## Engineering Overview

Pneudraulic systems couple mechanical motion with high-pressure fluid dynamics. Because hydraulic fluid has a high bulk modulus (low compressibility), rapid actuator movement or sudden valve closures create "stiff" differential equations and sharp pressure spikes (water hammer).

This simulation models the coupled state variables of fluid-power hardware over time:
* **Kinematics:** Actuator stroke position (x) and velocity (v)
* **Fluid Dynamics:** Chamber pressures (P₁, P₂), orifice flow rates (Q), and fluid compressibility (β)
* **Pneumatic Compliance:** Polytropic gas compression (\(P V^n = \text{const}\)) for accumulator pre-charge and shock damping

---

## Features & Subsystems

* [x] **Single-Acting Actuator:** Baseline kinematic and hydraulic pressure coupling
* [ ] **Double-Acting Piston:** Differential area modeling (extend vs. retract chambers) and hard-stop boundary conditions
* [ ] **Gas-Charged Accumulator:** Pressure spike attenuation and energy storage modeling
* [ ] **Landing Gear Drop Test:** Dynamic impact load response and orifice damping trade studies
* [ ] **Automated Verification Suite:** `pytest` boundary checks validating max stroke limits and burst pressure margins

---

## Tech Stack

* **Python 3.11+**
* **NumPy:** Vectorized state arrays and linear algebra operations
* **SciPy (`scipy.integrate.solve_ivp`):** Implicit Runge-Kutta (`Radau`) and `BDF` solvers for stiff coupled ODEs
* **Matplotlib:** Multi-axis engineering telemetry plots (stroke, velocity, and chamber pressure transients)
* **Pytest:** Automated hardware-limit verification tests

---

## Project Structure

```text
pneudraulic-sim/
├── src/
│   ├── __init__.py
│   ├── physics.py         # Coupled ODE definitions (dydt) and fluid properties
│   ├── components.py      # Actuator, accumulator, and orifice parameter classes
│   └── simulate.py        # Solver execution and trade-study runner
├── tests/
│   └── test_limits.py     # Verification tests for stroke bounds and pressure safety
├── results/               # Generated telemetry plots and trade-study comparisons
├── requirements.txt
└── README.md
```

---

## Quickstart

1. **Clone the repository:**
   ```bash
   git clone https://github.com<your-username>/pneudraulic-sim.git
   cd pneudraulic-sim
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the baseline actuator simulation:**
   ```bash
   python src/simulate.py
   ```

4. **Run verification tests:**
   ```bash
   pytest
   ```

---

## Sample Telemetry & Trade Studies

*(Add your generated Matplotlib plots here once Week 1 & Week 2 runs are complete)*

| Test Case | Description | Key Metric |
| :--- | :--- | :--- |
| **Run 01** | Baseline step-input extension (uncompensated) | Peak pressure spike at end-of-stroke |
| **Run 02** | Orifice diameter sweep (2mm vs. 4mm vs. 6mm) | Damping ratio & settling time comparison |
| **Run 03** | Accumulator pre-charge integration | % reduction in peak transient pressure |

---

## Author

Developed by an Applied Computer Science graduate and aerospace test/R&D technician focusing on flight software, hardware-in-the-loop (HIL) simulation, and test automation.
