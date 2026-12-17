# Measurements

- `raw/`: data as recorded during the experiments (packet captures, device CPU and memory logs, syslog, SNMP polls, throughput and latency logs).
- `processed/`: cleaned tables derived from `raw/`, ready for the code in `../analysis/`.

## Naming convention

Suggested pattern for files: `<device>_<attack>_<scenario>_<run>.<ext>`, where `scenario` distinguishes baseline, attack and attack-with-mitigation runs.

## Large files

GitHub rejects files above 100 MB. Large captures should be compressed, split, stored with Git LFS, or deposited in a data repository (Zenodo, IEEE DataPort) and linked from this file together with their checksums.

## Data dictionary

Describe every column of the processed tables (name, unit, meaning) in `processed/DATA_DICTIONARY.md`.

Data in this folder is licensed under CC BY 4.0 (see `../LICENSE-DATA`).
