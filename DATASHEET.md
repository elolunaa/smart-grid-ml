# Datasheet for Electrical Grid Stability Simulated Data

## Dataset Name

Electrical Grid Stability Simulated Data

---

## Dataset Source

Dataset obtained from the UCI Machine Learning Repository.

* Source: https://archive.ics.uci.edu/dataset/471/electrical+grid+stability+simulated+data
* DOI: 10.24432/C5PG66

---

## Motivation

This dataset was created to analyze the stability behavior of decentralized smart electrical grids under different operating conditions.

The dataset simulates a smart grid environment using the Decentral Smart Grid Control (DSGC) methodology and is commonly used for:

* Smart grid stability prediction
* Machine Learning classification tasks
* Explainable AI experiments
* Statistical robustness analysis
* Energy systems research

---

## Dataset Composition

| Property         | Value                         |
| ---------------- | ----------------------------- |
| Total Instances  | 10,000                        |
| Input Features   | 12                            |
| Output Variables | 2                             |
| Missing Values   | No                            |
| Feature Type     | Continuous                    |
| Learning Tasks   | Classification and Regression |

---

## Grid Architecture

The simulated system represents a 4-node star topology:

* 1 producer node
* 3 consumer nodes

The simulations evaluate the effect of:

* Reaction time
* Power generation/consumption
* Electricity price elasticity

on electrical grid stability.

---

## Variables Description

### Reaction Time Variables

* `tau1`
* `tau2`
* `tau3`
* `tau4`

Reaction time of each participant to electricity price changes.

Range:

```text
[0.5, 10]
```

---

### Power Variables

* `p1`
* `p2`
* `p3`
* `p4`

Nominal power produced or consumed.

* Positive values → production
* Negative values → consumption

Constraint:

```text
p1 = abs(p2 + p3 + p4)
```

---

### Elasticity Variables

* `g1`
* `g2`
* `g3`
* `g4`

Electricity price elasticity coefficients.

Range:

```text
[0.05, 1]
```

---

## Target Variables

### `stab`

Continuous stability score.

Interpretation:

```text
stab > 0 → unstable
stab < 0 → stable
```

---

### `stabf`

Categorical stability label.

Classes:

* `stable`
* `unstable`

This project uses `stabf` as the target variable for classification tasks.

---

## Data Generation Process

The dataset was generated using simulation-based experiments derived from decentralized smart grid differential equation models.

Fixed simulation parameters:

| Parameter         | Value    |
| ----------------- | -------- |
| Averaging Time    | 2 s      |
| Coupling Strength | 8 s^-2   |
| Damping           | 0.1 s^-1 |

---

## Preprocessing Applied in This Project

The following preprocessing steps were applied:

* Feature-target separation
* Label encoding
* Feature scaling
* Train-test split
* Data transformation for model compatibility

---

## Machine Learning Tasks

This repository focuses on:

* Binary classification
* Stability prediction
* Robustness evaluation
* Explainable Machine Learning

---

## Models Evaluated

The project evaluates multiple Machine Learning models, including:

* Random Forest
* Support Vector Machine (SVM)
* Logistic Regression
* Decision Tree
* XGBoost

---

## Advanced Experimental Analysis

The repository incorporates advanced validation techniques such as:

* Monte Carlo simulation
* Confidence intervals
* Wilcoxon statistical test
* SHAP explainability
* Sensitivity analysis
* Error analysis
* Reproducible experimentation

---

## Ethical Considerations

This dataset is fully simulated and does not contain:

* Personal information
* Sensitive records
* Human subject data

Therefore, privacy risks are minimal.

---

## Limitations

* The dataset represents a simplified simulated environment.
* Results may differ in real-world large-scale smart grids.
* The topology is limited to a 4-node system.

---

## License

CC BY 4.0

---

## Citation

Arzamasov, V. (2018). *Electrical Grid Stability Simulated Data*. UCI Machine Learning Repository. https://doi.org/10.24432/C5PG66
