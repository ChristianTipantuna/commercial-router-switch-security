# Mitigation strategies

Configuration snippets for each mitigation evaluated in the paper, grouped by the attack they address (`mitigation/<attack-name>/`).

Each subfolder should contain:

- The configuration applied to each device, per vendor and firmware version.
- A short `README.md` explaining what the mitigation does, its side effects (for example on legitimate traffic or device CPU), and where its evaluation results are stored in `../measurements/`.
