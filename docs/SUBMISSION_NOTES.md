# Submission notes

## Before submitting
- [ ] Upload this repository to GitHub, create a release, and link it to Zenodo to get a DOI. Insert the URL and DOI in the manuscript (Code and data availability) and in `CITATION.cff`.
- [ ] Complete the items marked COMPLETE in `reference_check.md`.
- [ ] Avro Talukder and Yuvraj Roy: the Author contributions state that you checked cited sources and reported numbers against the tables. Do it with `docs/number_verification.csv` (67 numbers matched to their source files) and `docs/reference_check.md`, and tick each row.
- [ ] Insert the ten figures from `paper_figures/` into the Word file; check that each carries the "Simulated data" tag.
- [ ] Make sure the title, abstract and conclusions say "simulation" and make no claim about real beverages.
- [ ] Check the target journal's policy on simulation-only studies, preprints and AI-use statements.
- [ ] Run a similarity check on the final text.

## Where to submit
Venues that publish methodology and benchmarking, such as Chemometrics and Intelligent Laboratory Systems and Journal of Chemometrics, are worth checking for scope. A simulation-only study has lower impact than an experimentally validated one. Consider a ChemRxiv preprint (check the journal's preprint policy first).

## Best upgrade: a small real validation
Ask a laboratory with a UV-Vis spectrophotometer and HPLC-DAD for a collaboration (about 40 mixtures and 6 beverages; see `lab_validation_materials/`). The notebook's `MODE = "real"` analyses the data.

### Collaborator email (edit and send)
Subject: Collaboration request: UV-Vis calibration for food dyes in beverages

Dear [Name],

We have completed a simulation study of machine-learning calibration for five synthetic food dyes in beverages from UV-Vis spectra, including an out-of-domain check that routes doubtful samples to HPLC. Our results suggest that pre-processing matters more than model choice under beverage-matrix effects, and we would like to test this experimentally. We are looking for a laboratory with a UV-Vis spectrophotometer and HPLC-DAD to run a small validation (about 40 mixtures and 6 beverages; a bench protocol and workbook are ready, and the analysis code is open). You would be a co-author and the data would be deposited openly. Would you be willing to discuss this?

Best regards,
Priom Dey, Department of Chemistry, Shahjalal University of Science and Technology
