# Connectome-Based Predictive Modelling (CPM)

### Functional Brain Connectivity and Trait Anxiety

**John Walkey, BA, BEd, MSc (Neuroscience)**  
Lethbridge, Alberta, Canada

## Overview

This project explores the application of connectome-based
predictive modelling (CPM) to investigate relationships between
functional brain connectivity and individual differences in
trait anxiety.

The broader objective is to understand how interactions among
distributed brain networks contribute to anxiety, attention,
emotional regulation and the processing of internal and
external information.

## Research Question

Can individual differences in trait anxiety be predicted from
patterns of functional brain connectivity, particularly those
involving the anterior insula and the default mode network?

## Theoretical Background

This work is motivated by research into three large-scale
functional brain networks:

| Network | Functions of Interest |
|---------|-----------------------|
| Default Mode Network (DMN) | Self-referential processing, autobiographical memory and internally directed cognition |
| Salience Network (SN) | Salience detection, interoception and network switching |
| Central Executive Network (CEN) | Executive control, working memory and goal-directed behaviour |

Of particular interest is the role of the anterior insula
in interoceptive processing and the coordination of activity
among large-scale brain networks.

A working hypothesis is that individual differences in anxiety
may be associated with altered interactions between networks
supporting internally directed cognition, salience detection
and executive control.

## Methodological Approach

The computational workflow explores:

1. Acquisition and loading of resting-state fMRI data.
2. Anatomical and functional brain parcellation.
3. Extraction of regional BOLD time series.
4. Construction of functional connectivity matrices.
5. Identification of connectivity features associated with
   behavioural measures within training data.
6. Development of predictive models.
7. Cross-validation and evaluation of predictive performance.
8. Visualization and interpretation of connectivity patterns.

## Data Sources

- Nathan Kline Institute – Rockland Sample (NKI-RS)
- Simulated functional connectivity and behavioural data
- Harvard–Oxford anatomical atlas

Simulated data are used to develop and evaluate computational
procedures before applying them to suitable empirical datasets
containing validated anxiety measures.

## Software and Tools

- Python
- Jupyter Notebook
- Nilearn
- NiBabel
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Matplotlib

## Repository Structure

| Directory | Contents |
|-----------|----------|
| data/phenotypes | Behavioural and simulated phenotype data |
| notebooks | Computational workflows and exploratory analyses |
| figures | Connectivity matrices and predictive modelling visualizations |
| results | Model predictions and selected connectivity features |

## Current Status

This repository documents exploratory research and methodological
development in computational neuroscience.

Current work includes simulated behavioural data, real fMRI
data processing, connectome construction and predictive modelling
experiments.

Results obtained using simulated anxiety scores demonstrate
computational procedures and do not constitute empirical
evidence of a relationship between brain connectivity and anxiety.

## Future Directions

- Application to datasets containing validated measures of anxiety.
- Comparison of whole-brain and network-specific predictive models.
- Investigation of anterior insula and DMN connectivity.
- Evaluation of predictive generalizability across independent datasets.
- Investigation of interoceptive and exteroceptive processing.
- Exploration of relationships between anxiety and large-scale
  brain network dynamics.

## Selected References

- Menon, V. (2011). Large-scale brain networks and psychopathology:
  A unifying triple network model.
  [Trends in Cognitive Sciences](https://doi.org/10.1016/j.tics.2011.08.003)

- Menon, V., & Uddin, L. Q. (2010). Saliency, switching, attention
  and control: A network model of insula function.
  [Brain Structure and Function](https://doi.org/10.1007/s00429-010-0262-0)

- Shen, X., et al. (2017). Using connectome-based predictive
  modeling to predict individual behavior from brain connectivity.
  [Nature Protocols](https://doi.org/10.1038/nprot.2016.178)

## Related Projects

- [Computational Neuroscience and Research Methods](https://github.com/johnbwalkey/PhD)
- [Insula and Default Mode Network](https://github.com/johnbwalkey/insula_dmn_project)

## Author

John Walkey  
MSc Neuroscience, University of Lethbridge

[www.walkey.ca](https://www.walkey.ca)
