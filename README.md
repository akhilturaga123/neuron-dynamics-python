# neuron-dynamics-python
Implementations of LIF, Adapting IF, Resonate-and-Fire, and Izhikevich neuron models from scratch in Python


# Spiking Neuron Models from Scratch

Implementations of four canonical computational neuron models built from first principles in Python, exploring membrane dynamics, spike-rate adaptation, oscillatory behavior, and bifurcation analysis.

Built as part of coursework in Quantitative Neuroscience at Georgia Institute of Technology.

---

## Models Implemented

### 1. Leaky Integrate-and-Fire (LIF)
The foundational spiking neuron model. Simulates membrane potential dynamics under injected current, firing a spike and resetting when voltage crosses threshold.

- Membrane time constant and resistance parameterization
- Configurable rest potential, threshold, and reset voltage
- Spike time extraction and voltage trace visualization

### 2. Spike-Rate Adapting Integrate-and-Fire
Extends the LIF model with a slow potassium conductance that builds up after each spike, causing firing rate to decrease over sustained stimulation — capturing the biological phenomenon of spike-rate adaptation (SRA).

- Dynamic adaptation conductance with decay time constant
- Potassium reversal potential modulation
- Inter-spike interval analysis showing adaptation over time

### 3. Resonate-and-Fire
Models neurons with subthreshold oscillations using complex-plane dynamics. The neuron resonates at a preferred frequency and fires when the oscillation amplitude crosses threshold.

- Two-variable system (x, y) representing real and imaginary membrane components
- Configurable damping coefficient and natural frequency
- Captures frequency-selective firing behavior absent in LIF models

### 4. Izhikevich Neuron
A computationally efficient yet biologically rich model capable of reproducing a wide range of neural firing patterns. Includes full phase plane analysis.

- Quadratic integrate-and-fire dynamics with recovery variable
- Equilibrium point calculation via nonlinear solver (`scipy.optimize.fsolve`)
- Jacobian-based stability analysis (eigenvalue classification)
- Phase portrait visualization with nullclines and vector fields

---

## Tech Stack

- **Python 3**
- **NumPy** — numerical simulation
- **Matplotlib** — visualization
- **SciPy** — equilibrium finding and stability analysis

---

## Repository Structure

```
spiking-neuron-models/
│
├── HW1_Group5.ipynb       # Main notebook with all four models
├── README.md
└── .gitignore
```

---

## Key Concepts Covered

- Membrane potential dynamics and RC circuit analogy
- Threshold-based spike generation and voltage reset
- Spike-rate adaptation via slow ionic conductances
- Subthreshold resonance and frequency selectivity
- Phase plane analysis, nullclines, and fixed point stability
- Bifurcation behavior in the Izhikevich model

---

## Results Overview

Each model was simulated under step current injection and analyzed for:
- Voltage traces and spike rasters
- Firing rate vs. input current (F-I curves)
- Phase portraits (Izhikevich)
- Adaptation dynamics over sustained stimulation

---

## Background

These models span the spectrum from minimal (LIF) to biophysically expressive (Izhikevich), illustrating the tradeoff between computational tractability and biological realism — a central tension in computational neuroscience.

---

## Author

**Akhil Turaga**  
MS Biomedical Engineering, Georgia Institute of Technology  
Incoming PhD, Biomedical Engineering — UT Austin
