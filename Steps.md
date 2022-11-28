General steps of a Network Modeling Study (WIP)

1. Estimate the networks
2. Calibrate the epidemic parameters
3. Run interventions

This template makes you run each steps on your local machine with smaller
networks and shorter simulation duration to demonstrate the processes and ensure
that the code is working properly. In a second time, the code necessary to
migrate to a Slurm enabled HPC environment is explained.

## Chapters

### 0 - Estimation

- Fit the underlying networks
- Compute fitting diagnostics
- Assess the fits
- Test `netsim`
    - Classic
    - With local EpiModelHIV-p
    - With `raw.output` and interactive module code run
- Test `netsim_scenarios`
    - link to EpiModel parameters vignette
    - classic netsim with param_sc?
    - no scenario
    - simple scenarios
    - multi-step scenarios

### 1 - Calibration

### 3 - Intervention

### 4 - Output production

### 5 - HPC
