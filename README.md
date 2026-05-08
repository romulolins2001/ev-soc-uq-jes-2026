# Uncertainty Quantification and Robustness Benchmarking for SOC Estimation

This repository contains the code (Jupyter notebooks) supporting the paper:

> Matiolli, G., Maia da Silva, P., Furlan de Oliveira, V., Asano, P. T. L., Lins, R. G. (2026).
> **"Uncertainty Quantification and Robustness Benchmarking for State-of-Charge Estimation: 
> Beyond Point-Wise Accuracy"**. *Journal of Energy Storage*. (Under review)

## Overview

This work proposes a systematic framework that quantifies and recalibrates uncertainty 
in hybrid LSTM-Kalman SOC estimators. We compare four UQ methods and adapt Temperature 
Scaling for post-hoc recalibration of Kalman prediction intervals, evaluated on the 
public CALCE benchmark across ten unseen test conditions.

## Key Findings

- Raw Kalman covariance is severely under-confident: PICP = 0.31 vs 0.95 nominal target
- Temperature Scaling improves PICP from 0.31 to 0.82 with a single scalar parameter
- MC Dropout achieves PICP = 0.91 with the highest worst-case coverage (0.85)
- Three failure regimes identified: stochastic, systematic, and communication-failure
- A conservative leakage-free retraining (v2) preserves the qualitative UQ hierarchy

## Repository Contents

This repository contains the Jupyter notebooks used to produce all results, tables, 
and figures reported in the paper:

| Notebook | Purpose |
|----------|---------|
| `JES_experiments.ipynb` | Main experimental pipeline (training, evaluation, UQ) |
| `JES_uq_advanced.ipynb` | Advanced UQ analyses (worst-case, regime-conditional, sensor) |
| `JES_retrain.ipynb` | Leakage-free v2 retraining |
| `JES_deep_ensemble.ipynb` / `JES_deep_ensemble_v2.ipynb` | Deep Ensemble experiments |
| `JES_figure2.ipynb` | Generation of paper figures |
| `JES_finalize_paper.ipynb` | Final aggregation of tables and figures |
| `code_soc_lstm_kf*.ipynb` | Baseline LSTM-Kalman implementation |
| `Models.ipynb` | Predictive model benchmarking |

## Requirements

- Python 3.10+
- TensorFlow 2.13+
- NumPy, Pandas, scikit-learn, matplotlib, scipy
- Jupyter Notebook or JupyterLab

## Data Availability

The experimental data is publicly available from the CALCE Battery Research Group:  
**https://web.calce.umd.edu/batteries/data.htm**

Download the A123 battery data (DST, FUDS, US06 cycles at 10°C, 20°C, 25°C, 30°C, 40°C) 
and place it in a local `data/` directory before running the notebooks.

## Trained Models

Trained Keras models (the original EI-LSTM, the leakage-free v2 retrained model, 
and the Deep Ensemble members) and the Min-Max scalers are available from the 
corresponding author upon reasonable request.

## Citation

If you use this code or findings in your research, please cite:

```bibtex
@article{Matiolli2026SOC,
  title={Uncertainty Quantification and Robustness Benchmarking for State-of-Charge 
         Estimation: Beyond Point-Wise Accuracy},
  author={Matiolli, Guilherme and Maia da Silva, Priscila and 
          Furlan de Oliveira, Vitor and Asano, Patr{\'i}cia T. L. 
          and Lins, Romulo G.},
  journal={Journal of Energy Storage},
  year={2026},
  note={Under review}
}
```

## Acknowledgments

This work was supported by FUNDEP/Rota 2030 — Linha V (Grant No. 27192*65), under 
the project "Aplicação de algoritmos de inteligência artificial para a estimação 
do estado de carga e do estado de saúde de baterias de íon-lítio para veículos 
elétricos". R. G. Lins gratefully acknowledges the support of the Alexander von 
Humboldt Foundation through an Experienced Researcher Fellowship at the Institute 
for Machine Tools and Factory Management (IWF), Technische Universität Berlin, 
hosted by Prof. Dr.-Ing. Rainer Stark.

The authors thank the CALCE Battery Research Group at the University of Maryland 
for making the experimental dataset publicly available.

## License

MIT License — see [LICENSE](LICENSE) file.

## Contact

**Romulo G. Lins** (corresponding author): romulo.lins@ufabc.edu.br
