# Attacks

One subfolder per attack evaluated in the paper, named after the attack (for example `attacks/<attack-name>/`).

Each subfolder should contain:

- `README.md`: target protocol or layer, affected devices, preconditions, exact command lines and parameters, and the expected effect on the target.
- The script or tool configuration used to launch the attack, with the tool version.
- A pointer to the corresponding captures in `measurements/raw/`.

Run these procedures only inside an isolated testbed with equipment you own or are authorized to test (see `../SECURITY.md`).
