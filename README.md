# UV-Vis food dye calibration: pre-processing versus model class under beverage-matrix shift

**A simulation benchmark** for the quantification of five overlapping synthetic food dyes (tartrazine E102, sunset yellow FCF E110, allura red AC E129, ponceau 4R E124, brilliant blue FCF E133) from UV-Vis spectra, with an out-of-domain "trust gate" and HPLC triage.

> **Important: all data in this repository are simulated.** The study makes no claim about real beverages. Its findings are hypotheses for experimental validation against HPLC-DAD.

Authors: Priom Dey (corresponding, 2023131044@student.sust.edu), Avro Talukder, Yuvraj Roy. Department of Chemistry, Shahjalal University of Science and Technology, Sylhet, Bangladesh.

## What is here
| Folder | Content |
|---|---|
| `notebooks/` | `UVVis_ML_FoodDyes_INSILICO_READY.ipynb`: the complete analysis (simulator, models, validation, Monte Carlo study, trust gate, export). Pre-set to `MODE = "simulated"`, `SIM_STUDY = True` |
| `results/` | Tables, figures and `run_config.json` of the run used in the manuscript (seed 42; Monte Carlo seeds 1000-1009; run on 2026-11-25) |
| `paper_figures/` | The ten manuscript figures, numbered as in the paper (PNG and PDF) |
| `manuscript/` | Manuscript (Word) |
| `docs/` | `number_verification.csv` (every reported number matched to its source table), `reference_check.md`, `SUBMISSION_NOTES.md` |
| `lab_validation_materials/` | Planning workbooks for a future experimental validation (not used in the simulation study) |

## Reproduce the results (Google Colab, about 30-40 minutes on CPU)
1. Open https://colab.research.google.com, choose **File > Upload notebook** and select `notebooks/UVVis_ML_FoodDyes_INSILICO_READY.ipynb` (or **File > Open notebook > GitHub** once the repository is public).
2. Check that the first code cell reads `MODE = "simulated"`, `QUICK = False`, `SIM_STUDY = True`.
3. Choose **Runtime > Run all**. No upload is needed.
4. Download `paper_outputs.zip` and compare `run_config.json` and the tables with `results/`.

Runs are seeded (seed 42 for the main run, seeds 1000-1009 for the Monte Carlo study), so results should match up to library-version differences. The package versions of the recorded run are in `results/run_config.json`. `QUICK = True` gives a small, fast test run that does **not** reproduce the paper.

## Notebook modes
| `MODE` | Purpose |
|---|---|
| `"simulated"` | This study (simulation); with `SIM_STUDY = True` figures carry a small "Simulated data" tag |
| `"demo"` | Synthetic practice experiment (pipeline rehearsal); figures are watermarked |
| `"real"` | For a future validation with real spectra and HPLC reference values (workbook + spectra zip, or two CSV files) |

## Manuscript figure map
| Paper | File in `paper_figures/` | Original name in `results/figures/` |
|---|---|---|
| Fig. 1 | Fig01_spectra | Fig1_spectra |
| Fig. 2 | Fig02_overlap | Fig2_overlap |
| Fig. 3 | Fig03_domain_shift | Fig3_domain_shift |
| Fig. 4 | Fig04_model_comparison | Fig4_model_comparison |
| Fig. 5 | Fig05_montecarlo_sensitivity | Fig13_montecarlo_sensitivity |
| Fig. 6 | Fig06_leave_one_beverage_out | Fig9_LOBO |
| Fig. 7 | Fig07_trust_gate_triage | Fig11_trust_gate_triage |
| Fig. 8 | Fig08_robustness | Fig7_robustness |
| Fig. 9 | Fig09_learning_curve | Fig8_learning_curve |
| Fig. 10 | Fig10_interpretability | Fig10_interpretability |

## Main findings (simulation only)
- Clean medium: PLS and ridge best (about 0.8% normalised RMSEP).
- Under beverage-matrix shift, first-derivative pre-processing mattered more than model class; cross-validation on clean standards chose the less robust pre-processing.
- Adding other beverage types to calibration reduced PLS error on an unseen type from 10.4% to 2.1% (optimistic: all simulated types share one generator).
- The trust gate flagged most water-calibrated beverage spectra, so it works as a warning, not as a screening shortcut.

## Limitations
Results depend on the simulator and its parameters (chosen by the authors, not measured). Only five dyes and six simulated beverage types; HPLC confirmation is assumed exact; the strong noise dependence of SVR with first-derivative pre-processing is unexplained. See the manuscript, Section 3.7.

## Licence and citation
Code and simulated data: MIT licence (see `LICENSE`; change before publishing if your institution requires another). Cite using `CITATION.cff` (GitHub shows a "Cite this repository" button). To obtain a DOI, link the repository to Zenodo and create a release.

## AI assistance
Generative AI (Anthropic's Claude) helped write the first draft of the analysis code and of the manuscript. The authors edited and revised both drafts, ran the notebooks, and take full responsibility for the content.
