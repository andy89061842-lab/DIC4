# DIC4 — IEEE Conference Paper and OpenSpec

This repository contains the IEEE-style conference paper draft, a deliberately flawed comparison draft for the assignment, and the OpenSpec project/change structure.

## Topic
Performance analysis of BPSK, QPSK, and Gray-coded 16-QAM over AWGN and Rayleigh fading channels.

## Contents
- `paper/good_version/`: corrected IEEE-style paper draft and PDF
- `paper/bad_version/`: intentionally flawed draft and PDF for comparison
- `openspec/`: project specification and change proposal/tasks
- `figures/`: BER reference and comparison figures
- `simulation/`: notes about the theoretical reference curves

## Important note
The BER plots in the paper are theoretical reference curves, not results from a Monte Carlo simulation. The LaTeX source uses the IEEEtran conference class and should be compiled in Overleaf with the project files and figure paths preserved.
