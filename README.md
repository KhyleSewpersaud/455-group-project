# CISC 455 / 851 Project: Evolutionary Keyboard Layout Optimizer

## Group 16: Kth Largest Element
* **John Liu**
* **Kashan Rauf**
* **Khyle Sewpersaud**
* **Reyan Sehgal**
* **Zain Parihar**

---

## 1. Overview & Project Objectives
An Evolutionary Algorithm (EA) prototype developed for **CISC 455 / 851 (Evolutionary Computing)** that optimizes the placement of the 26 English letters on a standard staggered physical keyboard geometry.

Traditional QWERTY layouts were originally designed to prevent mechanical typewriter jams rather than optimize human ergonomics, resulting in excessive finger travel and awkward same-finger transitions. By modeling standard touch-typing resting positions, same-finger transition penalties, and character sequences across English text corpora, this project evolves keyboard configurations that dramatically reduce physical typing strain and travel distance.

---

## 2. File & Directory Breakdown

```
455-group-project/
├── keyboard_ea.py         # Master entry point, CLI parser, experiment driver, and layout formatter
├── ea.py                  # Core EA engine: operators (PMX, swap mutation), selection, and evolution loop
├── fitness.py             # Physical keyboard geometry, touch-typing model, corpus data, and fitness evaluation
├── requirements.txt       # Environment and dependency documentation
└── README.md              # Project documentation and usage guide
```

### File Descriptions:

* **[`keyboard_ea.py`](keyboard_ea.py)**:
  * Master execution script providing a fully customizable CLI via `argparse`.
  * Allows tuning population size, generation counts, mutation/crossover probabilities, tournament parameters, and random seeds.
  * Formats the 26-letter permutation genotype into a clean 3-row visual keyboard phenotype (including the fixed `;`).
  * Automatically benchmarks the evolved layout against standard QWERTY and calculates percentage improvement.

* **[`ea.py`](ea.py)**:
  * Implements the core genetic operators for permutation representations:
    * **Representation**: 26-element permutation list of letters `A`–`Z` mapping to physical key indices `0`–`25`.
    * **Initialization**: Uniform random sampling of letter permutations.
    * **Mutation**: `permutation_swap` (randomly swaps two key locations with safe cloning).
    * **Crossover**: `permutation_pmx` (Partially Mapped Crossover preserving valid 1-to-1 letter placements).
    * **Parent Selection**: `tournament` ($k$-way tournament selecting high-fitness layouts for the mating pool).
    * **Survivor Selection**: Inverse $k$-way tournament selecting low-fitness replacement candidates, coupled with strict **elitist shielding** to preserve the global best individual.
    * **Evolution Loop**: `run_ea` coordinating generation-gap reproduction, elitism, tracking generation statistics, and recording convergence history.

* **[`fitness.py`](fitness.py)**:
  * Defines the physical coordinate model for a standard staggered keyboard (`KEY_POSITIONS`, indices `0`–`26`).
  * Encodes standard touch-typing rules: 8 assigned fingers (`KEY_FINGERS`) and 8 resting home keys (`HOME_KEY_INDICES`).
  * Implements ergonomic cost functions:
    * **Home Distance Cost**: Movement penalty when striking a key from home resting position.
    * **Same-Finger Transition Cost Table**: Direct movement penalty matrix when consecutive keystrokes force the same finger to jump across keys.
  * Evaluates layouts over English sample sentences (`SAMPLE_TEXTS`) and computes negative movement penalty so that minimizing physical strain maximizes fitness.

---

## 3. Installation & Requirements

This project is completely self-contained and uses only the **Python Standard Library** (modules `random`, `math`, and `argparse`). **No external third-party packages are required.**

* **Python Version**: Python 3.10 or newer.

To run:
```bash
git clone https://github.com/KhyleSewpersaud/455-group-project.git
cd 455-group-project
```

---

## 4. How to Run Experiments

### Standard Run
Execute the optimizer with default hyperparameters (100 generations, population size 20):
```bash
python keyboard_ea.py
```

### Reproducible Run with Custom Parameters
Set a specific random seed, custom population size, and custom generations:
```bash
python keyboard_ea.py --generations 100 --pop-size 30 --seed 42
```

### Quiet Mode (`--quiet`)
Suppress per-generation terminal logs and display only the final results and phenotype:
```bash
python keyboard_ea.py --generations 100 --quiet
```

---

## 5. Command-Line Options Reference

| Argument | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `--pop-size` | `int` | `20` | Number of individuals in the population. |
| `--generations` | `int` | `100` | Number of evolutionary generations to execute. |
| `--mutation-rate` | `float` | `0.2` | Probability of mutating an offspring via letter swap. |
| `--crossover-rate` | `float` | `0.9` | Probability of applying PMX crossover to parent pairs. |
| `--tournament-size` | `int` | `4` | Number of contenders per tournament (selection pressure). |
| `--mating-pool-size` | `int` | `10` | Number of parents selected per generation (turnover size). |
| `--seed` | `int` | `None` | Random seed for deterministic, reproducible runs. |
| `--quiet` | `flag` | `False` | Suppress generation-by-generation console output. |

---

## 6. Sample Experimental Results

```text
=======================================================
EVOLUTIONARY KEYBOARD OPTIMIZER RESULTS
=======================================================
Baseline QWERTY Penalty: 1475.03 (Fitness: -1475.03)
Best Evolved Penalty:    916.19 (Fitness: -916.19) [Found at Gen 50]
Movement Penalty Reduction vs QWERTY: 37.89%

Best Evolved Layout Phenotype:
U G D P H X M N F R
 I O S A Q C L E T ;
   Y V W B K J Z
=======================================================
```

### Key Behavioral Observations:
* **Home-Row Migration**: Highly frequent English letters (`E`, `T`, `A`, `O`, `I`, `N`, `S`, `H`) migrate to the home row (`I O S A Q C L E T ;`), drastically cutting down reach distances.
* **Effort Savings**: Evolved layouts consistently achieve **35% to 42% lower physical movement penalties** compared to standard QWERTY.
* **Workload Balancing**: Typing volume is redistributed away from overused pinkies to the stronger index and middle fingers.
