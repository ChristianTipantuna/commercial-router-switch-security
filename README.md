# Experimental Analysis of Security Vulnerabilities in Commercial Routers and Switches

Supplementary material for the paper **"Experimental Analysis of Security Vulnerabilities in Commercial Routers and Switches: Attacks, Measurements, and Mitigation Strategies"**.

The repository collects what is needed to inspect and reproduce the experimental part of the study: the testbed description, the scripts used to launch each attack, the raw and processed measurements, the analysis code behind the figures and tables, and the configurations evaluated as mitigation strategies.

> **Status:** the manuscript is under review. Code and data are being added progressively; citation details will be included once the paper is published.

## Repository layout

```
.
├── testbed/        Topology, device inventory (models, firmware/OS versions) and sanitized base configurations
├── attacks/        Scripts and procedures for each attack, one subfolder per attack
├── measurements/
│   ├── raw/        Captures and logs as recorded on the testbed
│   └── processed/  Cleaned tables used by the analysis code
├── analysis/       Scripts and notebooks that regenerate the figures and tables of the paper
├── mitigation/     Configuration snippets for the mitigation strategies and their evaluation
└── figures/        Figures as they appear in the manuscript
```

Each folder has its own `README.md` describing the expected contents and naming conventions.

## Reproducing the results

1. Rebuild the testbed following `testbed/README.md` (equipment, firmware versions and topology).
2. Run the attack procedures in `attacks/` against the testbed only.
3. Process the captures with the scripts in `analysis/`; the processed tables in `measurements/processed/` let you regenerate the figures without repeating the experiments.

Software versions and dependencies are documented in `analysis/README.md`.

## Responsible use

The attack scripts are published for reproducibility and for defensive research, such as validating mitigations on your own equipment. Run them only on devices and networks that you own or have written authorization to test. Launching these attacks against third-party infrastructure may be illegal in your jurisdiction. See [`SECURITY.md`](SECURITY.md) for how to report issues related to this material.

## Licenses

- Code (scripts, notebooks, configuration templates): [MIT License](LICENSE).
- Data (captures, logs, processed tables) and figures: [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-DATA).

## Citation

If you use this material, please cite the paper. The reference and BibTeX entry will be added here after publication.

## Contact

Christian Tipantuña, Department of Electronics, Telecommunications and Computer Networks (DETRI), Escuela Politécnica Nacional, Quito, Ecuador. For questions about the material, please open an issue in this repository.
