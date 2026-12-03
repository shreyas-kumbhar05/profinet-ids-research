# PROFINET IDS: ML-Based Anomaly Detection for Industrial Protocol Traffic

**Project Status:** In Progress

**Current Stage:** V1 baseline preserved. PROFINET RT frame verification and correction pending.

## Research Question

Can a lightweight anomaly detection approach identify replay traffic, source MAC spoofing, and unexpected PROFINET RT FrameID values in a controlled testbed, and what limitations affect its detection performance?

## Author

**Shreyas Kumbhar**

ORCID: [https://orcid.org/0009-0004-7610-9018](https://orcid.org/0009-0004-7610-9018)

GitHub: [https://github.com/shreyas-kumbhar05](https://github.com/shreyas-kumbhar05)

## Project Overview

This project investigates anomaly detection in PROFINET Real-Time industrial network traffic using a controlled Python-based testbed.

The initial implementation includes a configurable traffic generator, three attack scenarios, PCAP feature extraction pipeline, labeled dataset construction, and an Isolation Forest model.

The first experimental version generated 232,900 feature records across normal, replay, spoofing, and malformed FrameID traffic.

## Implemented Components

- PROFINET RT Ethernet frame construction and packet inspection.
- Configurable cyclic traffic generation targeting a 4 ms communication cycle.
- Replay, source MAC spoofing, and unexpected FrameID attack scenarios.
- PCAP-based feature extraction and CSV/SQLite storage.
- Automated labeled dataset construction and statistical analysis.
- Isolation Forest training and initial evaluation.

## V1 Baseline: Week 7

The initial Isolation Forest achieved an ROC-AUC of 0.7018 and an attack recall of 19.01%.

These results are preliminary. The normal observations used for evaluation were also used during training. A subsequent protocol review also identified a possible frame-layout error in the original generator.

The original V1 implementation and results are preserved as a reference for future experiments.

Detailed results, attack detection rates, and identified limitations are documented in [V1 Baseline](docs/v1-baseline.md).

## Current Work

The current preparation phase focuses on verifying the PROFINET RT frame layout, correcting the testbed where necessary, independently validating packet fields, and rebuilding a reproducible dataset.

