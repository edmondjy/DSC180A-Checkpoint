
# DSC 180A — Probability Education Through Simulation and Visualization

## Project Overview

This project investigates how simulation-based visualizations can support students' understanding of probability distributions. The project focuses on the relationship between Exponential and Gamma distributions and extends these concepts through the Poisson Process.

The goal is to improve existing instructional notebooks by incorporating real-world applications, parameter exploration, simulations, and visual interpretation exercises.

## Author

- Edmond Yang
- University of California, San Diego
- Mentor: Dr. Peter Chi
- Course: DSC 180A
- Quarter: Fall 2026

## Repository Contents

| File | Description |
|---|---|
| Relationship_Exercises.ipynb | Exercises exploring Exponential and Gamma distributions, waiting times, parameter effects, and memorylessness. |
| PoissonProcess_Visualization_Exercises.ipynb | Exercises exploring event arrivals, stationary increments, independent increments, and relationships between probability distributions. |
| requirements.txt | Python dependencies required to run the notebooks. |

## Installation

Clone the repository:

```bash
git clone https://github.com/edmondjy/DSC180A-Checkpoint.git
cd DSC180A-Checkpoint
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the desired notebook and execute the simulation cells in order. Complete any unfinished student exercise cells before running dependent cells.

## Data

This project uses simulated data generated from probability distributions rather than an external dataset.

Random seeds are provided in the visualization exercises to support reproducibility.

## Quarter 1 Contributions

- Developed real-world probability application exercises.
- Added visualizations for Exponential and Gamma distributions.
- Explored the effects of rate and shape parameters.
- Added visual comparisons of the memoryless property.
- Developed additional Poisson Process visualization exercises.
- Connected continuous waiting times with discrete event counts.
- Investigated the educational use of simulation-based probability exercises.

## Quarter 2 Research Direction

Future work will investigate potential misalignment between students' computational performance and their conceptual understanding of probability distributions.

Student performance data have not yet been analyzed.

## Original Materials

This project builds upon existing probability education materials from Dr. Peter Chi and course contributors:

https://github.com/peterbchi/codingprobsim25_for26work
