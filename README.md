# NonLinear-Analysis – A Hands-on Notebook Collection
Deconstructing non-linear data analysis
This repository is a curated collection of Jupyter notebooks and reusable Python utilities developed while following a course on **Nonlinear Data Analysis**.  

## Topics covered

Each folder in `notebooks/` corresponds to one main topic or session of the course:

1. **Basic terminology & dynamical systems**  
   Discrete and continuous dynamical systems, simple prototypical models (logistic map, Lorenz system), basic concepts such as fixed points and attractors.

2. **Dimensions & fractals**  
   Fractal geometry, box-counting dimension, examples of fractal sets and strange attractors.

3. **Symbolic dynamics**  
   Partitioning phase space, symbolic encodings of trajectories, basic measures such as symbol distributions and entropies.

4. **Phase space & reconstruction**  
   Phase space, delay-coordinate embedding, selection of embedding dimension and delay, correlation sums.

5. **Lyapunov exponents**  
   Sensitivity to initial conditions, numerical estimation of Lyapunov exponents from time series.

6. **Recurrence plots & Recurrence Quantification Analysis (RQA)**  
   Concept of recurrence in phase space, construction of recurrence plots, and RQA measures (recurrence rate, determinism, laminarity, etc.).

7. **Regime transitions & statistical tests**  
   Detection of regime shifts and transitions in time series, early warning indicators and related statistical tests.

8. **Synchronization & coupling analysis**  
   Synchronization between oscillators, coupling measures, phase-based and amplitude-based approaches.

9. **Spatial and spatio-temporal data with recurrence features**  
   Extending recurrence analysis to spatial and spatio-temporal data, simple case studies.

10. **Complex networks – models and measures**  
    Basic network models (random graphs, small-world, scale-free), standard measures (degree, centrality, clustering, modularity).

11. **Functional networks & climate networks**  
    Reconstruction of functional networks from time series, climate networks as a key example.

12. **Time series analysis using complex networks**  
    Network-based representations of time series and their use for characterising dynamics.

_Not all topics may be fully developed at once; the repository will grow as the course progresses._

---

## Repository structure

```text
nonlinear-data-analysis/
├── README.md
├── requirements.txt           # Python dependencies (optional but recommended)
├── notebooks/
│   ├── 01_basic_dynamical_systems/
│   │   └── 01_overview_logistic_map.ipynb
│   ├── 02_dimensions_and_fractals/
│   ├── 03_symbolic_dynamics/
│   ├── 04_phase_space_and_embedding/
│   ├── 05_lyapunov_exponents/
│   ├── 06_recurrence_plots_and_rqa/
│   ├── 07_regime_transitions/
│   ├── 08_synchronization_and_coupling/
│   ├── 09_spatio_temporal_recurrence/
│   ├── 10_complex_networks_basics/
│   ├── 11_functional_and_climate_networks/
│   └── 12_network_based_time_series/
'''├── src/
│   └── nltools/
│       ├── __init__.py
│       ├── embedding.py       # phase space reconstruction
│       ├── lyapunov.py
│       ├── fractals.py
│       ├── recurrence.py      # recurrence plots & RQA
│       ├── regime_transitions.py
│       ├── synchronization.py
│       └── networks.py
├── data/
│   ├── synthetic/             # logistic map, Lorenz, etc.
│   └── real/                  # climate / environmental / agricultural data
└── docs/                      # (optional) short theory summaries'''
