# V1 Baseline: Week 7

## 1. Overview

V1 represents the first complete experimental implementation of the PROFINET IDS project.

It includes normal traffic generation, three attack scenarios, packet feature extraction, labeled dataset construction, and an initial Isolation Forest model.

The purpose of preserving these results is to maintain a reference point for comparison with future corrected implementations.

The original dataset and model were generated before the PROFINET RT frame-layout issue was identified. Therefore, these results are preliminary and are not considered validated performance on conformant PROFINET RT traffic.

## 2. Dataset Summary

The labeled dataset contained 232,900 feature records from four separate PCAP captures.

| Traffic Type | Captured Packets | Feature Rows |
|---|---:|---:|
| Normal | 149,969 | 149,968 |
| Replay | 100 | 99 |
| Spoof | 41,509 | 41,508 |
| Malformed | 41,326 | 41,325 |
| **Total** | **232,904** | **232,900** |

Each capture was processed independently before the resulting feature DataFrames were combined. Inter-arrival time was calculated within each individual capture, not across a mixed normal and attack stream.

The difference between packet counts and feature rows is due to IAT calculation, which requires a previous packet timestamp.

### Dataset Labels

| Label | Traffic Type | Feature Rows | Percentage |
|---:|---|---:|---:|
| 0 | Normal | 149,968 | 64.39% |
| 1 | Replay | 99 | 0.04% |
| 2 | Spoof | 41,508 | 17.82% |
| 3 | Malformed | 41,325 | 17.74% |
| | **Total** | **232,900** | **100%** |

## 3. Extracted Features

The initial feature extractor produced four per-frame features.

| Feature | Description |
|---|---|
| `iat` | Time difference between consecutive captured frames |
| `frame_size` | Ethernet frame length in bytes |
| `src_mac_known` | Whether the source MAC address belongs to the normal baseline |
| `payload_entropy` | Shannon entropy of the extracted IO payload |

The final labeled dataset showed the following characteristics:

- Frame size was 60 bytes across all observations.
- Payload entropy was zero across all observations.
- Normal traffic had a known source MAC address.
- Spoof traffic contained unknown source MAC addresses.
- IAT showed timing variation across the different captures.

FrameID, CycleCounter, DataStatus, and TransferStatus were not included as per-frame features in the initial dataset.

## 4. Isolation Forest Configuration

The model was trained using only the normal traffic observations.

| Parameter | Value |
|---|---|
| Algorithm | Isolation Forest |
| Training samples | 149,968 |
| Features | 4 |
| Contamination | 0.05 |
| Random state | 42 |
| Model file | `saved_model.pkl` |

The trained model was saved using joblib and subsequently loaded by the evaluation script.

Attack observations were not included in model training.

## 5. Initial Evaluation Results

The evaluation used the complete labeled dataset. The four original labels were converted into two classes: normal and attack.

### Overall Metrics

| Metric | Result |
|---|---:|
| Accuracy | 67.95% |
| Attack precision | 67.82% |
| Attack recall | 19.01% |
| Attack F1-score | 29.69% |
| False Positive Rate | 4.99% |
| ROC-AUC | 0.7018 |

### Confusion Matrix

| Actual / Predicted | Normal | Attack |
|---|---:|---:|
| Normal | 142,489 | 7,479 |
| Attack | 67,168 | 15,764 |

### Attack Detection

| Attack | Detected | Total | Detection Rate |
|---|---:|---:|---:|
| Replay | 1 | 99 | 1.01% |
| Spoof | 8,075 | 41,508 | 19.45% |
| Malformed | 7,688 | 41,325 | 18.60% |

Replay had the lowest detection rate. Only one of the 99 replay observations was classified as anomalous.

## 6. Problems and Limitations

| Problem | Observation | Status |
|---|---|---|
| PROFINET RT frame layout | CycleCounter and status fields were placed immediately after FrameID rather than in the expected cyclic PDU trailer | Correction pending |
| Protocol verification | Generator, verifier, and extractor shared the same field-layout assumption | Independent verification pending |
| Missing protocol features | FrameID, CycleCounter, DataStatus, and TransferStatus were not included in the dataset | Pending |
| Constant frame size | All observations in the labeled dataset had a frame size of 60 bytes | Unresolved |
| Zero-filled IO payload | Payload entropy was zero throughout the labeled dataset | Unresolved |
| Replay data | Only 99 replay feature records were available | More data required |
| Timing variation | Virtualized execution showed substantial timing variation and occasional long delays | Further measurement required |
| Evaluation data separation | Normal observations used during evaluation were also used during training | Independent evaluation pending |
| Replay experiment design | Replay traffic was captured separately rather than injected into an active normal stream | Existing experimental limitation |
| FrameID assumptions | The selected FrameID values had not all been verified against the relevant protocol allocations | Verification pending |

## 7. Baseline Interpretation

The first Isolation Forest model achieved an ROC-AUC of 0.7018, but its attack recall was only 19.01%.

The model missed 67,168 attack observations. Replay detection was particularly weak, while spoofing and malformed traffic also had low detection rates.

The initial feature set provided limited variation. Frame size and payload entropy were constant, while important protocol fields such as FrameID and CycleCounter were absent.

The results also need to be interpreted with the evaluation methodology in mind. All normal observations used for evaluation were included in the training data. Therefore, the normal-class results are in-sample and do not represent independent test performance.

## 8. PROFINET RT Frame Conformance Issue

A subsequent review identified a discrepancy between the original frame construction and the field positions interpreted by the Wireshark PROFINET RT dissector.

The original generator placed CycleCounter, DataStatus, and TransferStatus immediately after FrameID, followed by the IO payload.

The expected cyclic RT PDU layout places the IO data between FrameID and the final trailer containing CycleCounter, DataStatus, and TransferStatus.

The generator, verifier, and extractor shared the original field-layout assumption. Their agreement therefore did not independently establish protocol conformance.

The original V1 captures and results are retained. Independent verification and correction are required before the dataset can be treated as representing conformant cyclic PROFINET RT frames.

## 9. V1 Preservation

The following files represent the original Week 7 baseline:

- `models/isolation_forest/train.py`
- `models/isolation_forest/evaluate.py`
- `models/isolation_forest/saved_model.pkl`
- `models/isolation_forest/confusion_matrix.png`
- `models/isolation_forest/roc_curve.png`
- `models/isolation_forest/anomaly_score_distribution.png`
- `dataset/labeled_dataset.csv`
- `dataset/dataset_stats.md`

The V1 baseline is preserved for future comparison. Its results will not be overwritten by subsequent testbed corrections or experiments.

