# DIC4 — IEEE Conference Draft and OpenSpec

This repository contains the editable manuscript sources, an intentionally defective baseline, and the OpenSpec structure for the DIC4 assignment.

## Topic
Performance analysis of BPSK, QPSK, and Gray-coded 16-QAM under AWGN, with coherent BPSK over flat Rayleigh fading as a fading reference.

## Contents
- `paper/good_version/main.tex`: corrected IEEE conference-style LaTeX source.
- `paper/bad_version/main.tex`: intentionally flawed comparison source.
- `openspec/`: project specification, change proposal, delta specification, and task tracking.
- `simulation/README.md`: analytical reference-curve assumptions.

## PDF deliverables
The two rendered review PDFs were generated alongside this repository package:
- `good_version.pdf`: corrected draft.
- `bad_version.pdf`: intentionally flawed draft for comparison only.

## Reproducibility and integrity
The BER curves are analytical reference results, not hardware measurements or Monte Carlo simulation. The corrected draft states its assumptions and limitations. Replace the author/email placeholders before submission.

## Overleaf
Create an Overleaf project using the IEEEtran conference template and upload `paper/good_version/main.tex`. Preserve the relative figure path and include the figure asset from the original assignment package when importing the source.
