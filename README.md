# Inter-assay variability in bioactivity measurements

Computational workflows accompanying the manuscript **Relative molecular activity relationships are largely preserved despite substantial inter-assay variability in absolute potency values**, by Luis Felipe de Morais Melo, Luciana Scotti and Marcus Tullius Scotti.

The study characterizes absolute inter-assay potency discrepancies, pairwise molecular activity consistency, sensitivity to cross-assay mixing, common assay-associated shifts and variance components using ChEMBL30 binding-assay IC50 measurements for single-protein targets.

## Repository contents

- `relative_activity_relationship_analysis.ipynb`: data retrieval, curation, statistical analyses, bootstrap confidence intervals, figures and export of the mixed-model input.
- `linear_mixed_model_analysis.R`: mixed-effects model fitting, diagnostics, variance components and likelihood ratio tests.
- `requirements.txt`: Python dependencies and proposed installation versions.
- `LICENSE`: software license.

## Data source

Obtain release 30 of ChEMBL from the [ChEMBL release archive](https://ftp.ebi.ac.uk/pub/databases/chembl/ChEMBLdb/releases/chembl_30/). Download and extract the PostgreSQL distribution and follow the database restoration instructions supplied with it. Restore it to a local PostgreSQL server and ensure that your database user can read the ChEMBL tables. The database dump and intermediate datasets are not redistributed here. Use release 30 rather than a newer release to reproduce the study dataset.

## Software environment

The study used Python 3.8.13, PostgreSQL 13.2, NumPy 1.20.3, pandas 1.5.3, Matplotlib 3.7.1 and seaborn 0.13.2.

R analysis was performed using R 4.6.2, lme4 2.1.0 and lmerTest 3.2.1 (reported study versions). Install the corresponding versions where available. The R script records session information.

## Reproducing the analyses

1. Download or clone this repository and open a terminal in its root directory.
2. Create a Python 3.8 environment and activate it. For example, using a Python 3.8 interpreter:

   ```sh
   python -m venv .venv
   ```

   On Windows, activate with `.venv\Scripts\activate`; on Linux/macOS, use `source .venv/bin/activate`.

3. Install dependencies and launch Jupyter:

   ```sh
   python -m pip install -r requirements.txt
   python -m notebook
   ```

4. Open `relative_activity_relationship_analysis.ipynb`. Set `DATABASE`, `USER` and `PASSWORD` in the database credentials cell to match your local ChEMBL30 installation. The connection uses the driver's default host and port settings; adjust the connection arguments locally if necessary. Do not commit credentials.
5. Restart the kernel and execute all cells sequentially from top to bottom. Bootstrap analyses share a single seeded random number generator (seed 3860928437), so execution order matters. The workflow constructs millions of comparisons and may require substantial memory and processing time. The saved notebook outputs are provided for inspection; they do not substitute for a fresh run.
6. Ensure that `lmm_data.csv` has been generated in the repository root. Install the R packages `lme4` and `lmerTest` if needed, then run from the same directory:

   ```sh
   Rscript linear_mixed_model_analysis.R
   ```

   Alternatively, source the script in R with the working directory set to the repository root.

## Generated outputs

The notebook exports `figure_1.pdf` through `figure_7.pdf` and corresponding PNG files at 1000 dpi, plus `lmm_data.csv` (semicolon-separated). The R script exports `lmm_vpcs.csv` and `lrt_test.csv` and prints model diagnostics and session information. Generated files are excluded from version control.

The notebook retains warnings from the original analysis. In the squared-discrepancy calculations, groups with zero denominators yield undefined ratios and are excluded from the corresponding averages.

## Citation

Please cite the associated manuscript when using this workflow:

Melo, L. F. M., Scotti, L., and Scotti, M. T. Relative molecular activity relationships are largely preserved despite substantial inter-assay variability in absolute potency values.

Publication details and DOI will be added when available.

## License

The original software is intended for distribution under the MIT License (see `LICENSE`). ChEMBL data remain subject to their own licensing terms; the software license does not relicense third-party data.

## Contact

Luis Felipe de Morais Melo — luisfelipe.melo@hotmail.com
