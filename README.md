
# Galápagos Giant Tortoise Research

## Overview
This project investigates variation in shell morphology among Galápagos giant tortoise populations using geometric morphometrics, statistical analysis, machine learning, and environmental datasets.

The study uses previously published 3D landmark data to conduct a computational reanalysis and explore the relationship between geographic variation and shell morphology.

## Research Question
To what extent are geographic and environmental characteristics of Galápagos tortoise populations associated with differences in shell morphology, and can morphological characteristics be classified using machine learning?

## Research Objectives
- Explore shell morphology across five tortoise populations.
- Apply Generalized Procrustes Analysis to 3D landmark configurations.
- Investigate shape variation using Principal Component Analysis.
- Compare shell measurements statistically.
- Evaluate machine learning models for shell-category classification.
- Explore available environmental and climate datasets.
- Assess model performance and methodological limitations.

## Dataset
The primary morphometric dataset comes from the supplementary material of:

Chiari et al. (2017), "Self-righting potential and the evolution of shell shape in Galápagos tortoises."

The dataset contains 89 tortoises, 25 three-dimensional landmarks per individual, and five population groups.

## Methodology
1. Exploratory Data Analysis
2. Geometric Morphometrics
3. Procrustes Alignment
4. Principal Component Analysis
5. Statistical Shape Comparisons
6. Machine Learning Classification
7. Environmental Data Exploration
8. Model Validation
9. Advanced Morphometric Analysis

## Machine Learning
The classification approaches include:
- Logistic Regression
- Support Vector Machine
- Random Forest

Model evaluation uses cross-validation and classification metrics.

## Environmental Data
Environmental sources include:
- Galápagos Archipelago Refined Analysis (GAR)
- Charles Darwin Foundation climate station records

## Limitations
- The sample contains 89 individuals.
- Shell category is completely confounded with population.
- Exact sampling coordinates have not been verified for all populations.
- Environmental station records do not necessarily represent tortoise sampling locations.
- Predictive performance does not establish generalization to unseen populations.
- Environmental associations cannot be interpreted as causal effects.

## Repository Structure
The repository contains notebooks, processed data, results, and research references.

## References
Chiari, Y., et al. (2017). Self-righting potential and the evolution of shell shape in Galápagos tortoises. Scientific Reports, 7, 15828.

https://doi.org/10.1038/s41598-017-15787-7

## Status
Computational analysis completed. Research documentation and validation are in progress.
