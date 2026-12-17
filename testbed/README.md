# Testbed

Description of the experimental setup used in the paper.

Expected contents:

- `topology.pdf` / `topology.png`: physical and logical topology, with the role of each device (target, attacker, victim host, monitoring point).
- `inventory.csv`: one row per device with vendor, model, hardware revision, firmware or OS version, and the role it plays in the experiments.
- `configs/`: base configuration of each device before any attack or mitigation is applied, sanitized (no passwords, keys, SNMP communities, serial numbers or public addresses).
- `hosts.md`: operating system, NIC and tool versions of the attacker, victim and monitoring hosts.

Firmware versions matter: the behavior reported in the paper is tied to the versions listed in `inventory.csv`.
