# doubletrouble-mammals

Identification and classification of duplicated genes in *Homo sapiens*, *Macaca fascicularis*, *Mus musculus* and *Cavia porcellus* with the R/Bioconductor package [doubletrouble](https://almeidasilvaf.github.io/doubletrouble/), using *Monodelphis domestica* as the only outgroup. The workflow follows the one used by the doubletrouble authors ([paper code and data](https://almeidasilvaf.github.io/doubletrouble_paper/)).

> **Status:** work in progress. The scripts have not yet been validated end to end.

## What it does

1. Downloads proteins, CDS and GFF3 from Ensembl (release 110).
2. Keeps the longest protein per protein-coding gene (assembled chromosomes when available; scaffold mode otherwise).
3. Classifies duplicate pairs and genes into segmental (SD), tandem (TD), proximal (PD), retrotransposed (rTRD), DNA-transposed (dTRD) and dispersed (DD) duplicates. Extended, standard and binary schemes are derived from the full one.
4. Calculates Ka, Ks and Ka/Ks for every duplicate pair.
5. Plots Ks distributions by duplication mode.
6. *(Optional)* Places duplicate pairs in relative age bins using ortholog Ks between species.

## Species

| Species | Role |
|---|---|
| *Homo sapiens* | query |
| *Macaca fascicularis* | query |
| *Mus musculus* | query |
| *Cavia porcellus* | query (scaffold-level assembly) |
| *Monodelphis domestica* | outgroup |

## Requirements

Linux or macOS with `curl`, `tar` and `bash`. Everything else (R, Bioconductor packages, DIAMOND) is installed inside the project folder by `01_install.sh`; nothing is installed system-wide.

## Usage

```bash
git clone [https://github.com/](https://github.com/)<user>/doubletrouble-mammals.git
cd doubletrouble-mammals

bash 01_install.sh                      # environment
bash 02_download.sh                     # Ensembl data
THREADS=8 bash run.sh 03_classify       # duplicate classification
THREADS=8 bash run.sh 04_kaks           # Ka/Ks
bash run.sh 05_ks_plots                 # Ks distributions
THREADS=8 bash run.sh 06_dating         # optional: relative ages
```

Species, outgroup, Ensembl release and parameters are set in `config.sh`.

## Outputs

Results are written to `results/` (not tracked by git):

- `results/classification/`: pairs, genes and counts per duplication mode.
- `results/kaks/`: Ka, Ks and Ka/Ks per pair.
- `results/figures/`: Ks distributions.
- `results/dating/`: optional relative ages.

## Notes and limitations

- With a single outgroup, transposed duplicates (rTRD, dTRD) depend on synteny with *Monodelphis* only.
- The guinea pig assembly is scaffold-level, which can undercount SD, TD and PD.
- Ks saturates at high values, so Ks-based ages are approximate orderings, not precise dates.

## Citation

If you use this workflow, cite doubletrouble:

Almeida-Silva F, Van de Peer Y. doubletrouble: an R/Bioconductor package for the identification, classification, and analysis of gene and genome duplications. *Bioinformatics* (2025). https://doi.org/10.1093/bioinformatics/btaf043

## License

Add your license here (for example MIT).
