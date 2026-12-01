# BaMFA: Wood Cycle

Bayesian material flow analysis of global and regional wood cycles.

[BaMFAHub](https://bamfahub.github.io/) · [Releases](https://github.com/BaMFAHub/BaMFA-Wood-Cycle/releases)

## Related publication

Yayla, A., Mason, A. R., Wang, J., van Ewijk, S., & Myers, R. J. (2025). Global wood harvest is sufficient for climate-friendly transitions to timber cities. *Nature Sustainability, 8*(9), 1013–1025. https://doi.org/10.1038/s41893-025-01605-w

## Model documentation

The repository contains the BaMFA codebase, global and regional wood cycle data, and the source files for the interactive visualisations associated with the study by Yayla et al. (2025).

[Interactive Sankey diagrams](https://alperenyayla.github.io/globalwoodcycle/) · [Input and output datasets (Zenodo)](https://doi.org/10.5281/zenodo.10828213)

### Overview

The study uses BaMFA to reconcile available data, quantify uncertainty, and improve the reliability of quantitative results. The model produces posterior distributions of child stock changes and flows through Bayesian inference with prior distributions, observations, and mass balance conditions for all processes. Results are summarised by posterior means and 95% credible intervals.

### System requirements

The original model uses Python 3.9.16 and PyMC3 3.11.2 with the No-U-Turn Sampler (NUTS). The code was tested on Microsoft Windows 11 Pro with an x64 processor and 32 GB of RAM. The reported runtime for a regional wood cycle analysis is about 1 hour and 15 minutes.

### Python dependencies

- `pymc3`
- `arviz`
- `pandas`
- `numpy`
- `matplotlib`

The code also uses the Python standard library modules `math`, `random`, and `os`.

### Running the model

The [BaMFA](BaMFA/) directory contains separate implementations for global and regional analyses:

- Global model: [`run-wood-model-global.ipynb`](BaMFA/global/run-wood-model-global.ipynb)
- Regional model: [`run-wood-model-regions.ipynb`](BaMFA/regions/run-wood-model-regions.ipynb)

The Python source files in each implementation have the following functions:

| File | Function |
| --- | --- |
| `preprocessingagg.py` | Prepare input data for analysis. |
| `prior.py` | Construct prior distributions. |
| `model.py` | Conduct Bayesian material flow analysis. |
| `posteriorpredictive.py` | Construct posterior predictive distributions and plots for model and data checking. |
| `outputforsankey.py` | Prepare flow results for Sankey diagrams. |

Obtain the required input datasets from [Zenodo](https://doi.org/10.5281/zenodo.10828213) and place them in the locations expected by the corresponding notebook. Use the relevant notebook to run the model and generate results. The original documentation states that the quantitative global and regional wood cycle results can be reproduced with the specified input tables and BaMFA codebase.

### Further documentation

- [BaMFA methodology (Wang et al., 2024)](https://doi.org/10.1111/jiec.13550)
- [Python documentation](https://docs.python.org/3/)
- [PyMC3 documentation](https://pymc3-fork.readthedocs.io/en/latest/)

## Source and licence

Original repository: [alperenyayla/globalwoodcycle](https://github.com/alperenyayla/globalwoodcycle).

Source commit: [`0d7a31b`](https://github.com/alperenyayla/globalwoodcycle/commit/0d7a31b448e4d1004c6fd304fc78834e0790efd0).

The original software is distributed under the [MIT License](LICENSE).