# ADFR-IoTFlow: A Controlled Benchmark for HTTP Intrusion Detection
Dataset DOI: [10.5281/zenodo.24601995](https://doi.org/10.5281/zenodo.24601995).

**Dataset creators**

Fifto Nugroho and Hadhrami Ab Ghani

**Affiliations**

- Fifto Nugroho: Faculty of Computer Science, Universitas Bung Karno, Jakarta 10320, Indonesia
- Hadhrami Ab Ghani: Faculty of Data Science and Computing, Universiti Malaysia Kelantan, Pengkalan Chepa, Kota Bharu 16100, Kelantan, Malaysia
- Hadhrami Ab Ghani: Institute of Artificial Intelligence and Big Data, Universiti Malaysia Kelantan, Pengkalan Chepa, Kota Bharu 16100, Kelantan, Malaysia


ADFR-IoTFlow is a dataset of 24,928 Hypertext Transfer Protocol (HTTP) transactions from 188 controlled client–relay–origin sessions, with 17 numeric features per transaction. It includes cross-site scripting (XSS) reflection, man-in-the-middle (MITM) response substitution, and benign reflections and authorised relay transformations. Paired packet and event records, transaction mappings, and reproduction tools support inspection of individual exchanges and grouped evaluation by session or block.

The dataset name uses ADFR for Anomaly-Driven Feature Reweighting and IoT for the Internet of Things. The captures are scripted laboratory sessions, rather than measurements of a production IoT deployment.

| Split | Sessions | Benign | XSS | MITM |
| --- | ---: | ---: | ---: | ---: |
| Development | 12 | 288 | 32 | 32 |
| Calibration | 48 | 5,760 | 384 | 384 |
| Held-out evaluation | 128 | 15,360 | 1,344 | 1,344 |

Each row represents one HTTP transaction. The three split CSVs contain numeric features and labels. The session and row fields form a join key. The session table supplies block and profile membership for grouped evaluation and lists the controlled scenario and family.

M0 denotes the client-facing flow feature set. M1 combines M0 with response-comparison measurements from both relay legs; the HTTP extension supplies request/response features used by the XSS view.

Use only the numeric fields for the selected observation view in feature_schema.json. XSS HTTP uses m0 and http_extension. MITM M0 uses m0. MITM M1 uses m0 and m1_extension, which require both sides of the relay. Use labels as outcomes and session/block/profile/scenario/family metadata for grouping and reporting. Fit on development. Select thresholds on calibration Benign, then score the held-out split once at the fixed operating point.

## Labels and scope

The labels identify controlled transaction scenarios and were checked against packet captures and Suricata EVE records.

- `Benign` includes ordinary HTTP traffic, benign reflections, and authorised relay transformations. Mixed sessions can contain both benign and attack transactions.
- `XSS` identifies the scripted HTTP reflection case in its specified response context. The observation establishes reflection. Browser execution was outside the measurement scope.
- `MITM` identifies controlled unauthorised response substitution at the HTTP relay. Legitimate response transformations can also change the body observed downstream.

The benchmark covers scripted HTTP traffic in one controlled client-relay-origin lab.

`SHA256SUMS.txt` at the distribution root lists the seven ZIP archives and the other top-level documentation files. Each ZIP also contains its own member checksums.

## Collection and interpretation

Traffic was generated in a controlled client-relay-origin lab. Packet capture and Suricata EVE telemetry supported flow verification. The development split uses the corrected URL-attribute session in place of its original recording. The split tables contain 24,928 transactions from 188 sessions. The row index is a join key within a session. Treat sessions and blocks as grouping units for analysis, and use scenario and family for stratified reporting. Mixed sessions include Benign traffic.

M0 fields describe packet counts, IPv4 byte totals, packet-size bins, and the elapsed duration in seconds. HTTP extension fields describe the decoded query values and observed response. The reflection flag checks whether a nonempty decoded query value appears in the response. The per-transaction identity parameter is omitted from these measurements. For M1, response_length_delta is the downstream response body length minus the origin-side response body length, in bytes. response_observed_differs is 1 when the two bodies differ, and 0 otherwise. Legitimate relay transformations can also make this flag 1.

## Limitations

Sessions and transaction keys do not overlap across splits. Feature vectors can nevertheless recur: among 18,048 evaluation transactions, 8 exactly match a development vector and 106 exactly match a calibration vector across all 17 exported numeric features.

In a descriptive comparison excluding `duration_seconds`, 17,970 of the 18,048 evaluation transactions exactly match a calibration vector across the remaining 16 features. Session separation should therefore not be interpreted as evidence of generalization to previously unseen feature patterns. Use the supplied session or block grouping when evaluating models or estimating uncertainty.

`response_length_delta` is zero throughout the corpus. In evaluation, `response_observed_differs` equals 1 for all 1,344 MITM transactions and for 3,360 of 15,360 benign transactions. A rule that alerts on every response mismatch would therefore have a benign FPR of 21.875%; response disagreement alone does not distinguish authorized from unauthorized changes.

## Reference results

For each binary task, the learned models fit on development Benign and the target class. The direct mismatch control uses the exported binary mismatch flag. Thresholds were selected using 5,760 benign calibration transactions at a target false-positive rate of 0.5% and then applied to the held-out evaluation split without retuning.

Evaluation FPR uses 15,360 benign transactions as its denominator; recall uses 1,344 transactions of the target attack class. The 1,344 transactions of the other attack class are also scored but are excluded from both denominators.

At the frozen operating points, all nine learned configurations had an observed evaluation FPR above the 0.5% calibration target.

The direct-mismatch control used binary scores in {0, 1} and a frozen decision rule requiring a score strictly greater than 1. Consequently, it generated zero alerts and zero recall at that operating point.

## Supporting archives

The supporting archives complete the packet evidence and reproducibility materials for the existing 188-session dataset. They introduce no new sessions and do not alter the data, labels, dataset splits, feature values or reported benchmark results.

| Archive | Contents |
|---|---|
| `ADFR-IoTFlow-V1.zip` | Feature and label tables for 188 sessions, schema and session metadata |
| `ADFR-IoTFlow-V1-PCAP-samples.zip` | Five sanitized PCAP/EVE examples and mapping |
| `ADFR-IoTFlow-V1-reproduction.zip` | Original-checkpoint evaluation and optional refitting from feature tables |
| `ADFR_IoTFlow_Raw_188.zip` | Complete 188-session PCAP/EVE/mappings and frozen reference bundle |
| `ADFR_IoTFlow_S1_Feature_Extraction.zip` | Five-example packet-to-feature extraction code and reference rows |
| `ADFR_IoTFlow_S2_Interval_Analysis.zip` | Block counts, interval analysis and retrospective XSS diagnostic |
| `ADFR_IoTFlow_S3_Full_Replay_Code.zip` | Full packet-to-feature replay from the complete data ZIP; legacy encrypted input also supported |

The reproduction package includes original frozen checkpoints, preprocessing, fixed calibration thresholds and an evaluator without training. S2 supplies interval analysis and the retrospective XSS diagnostic for Raw188.

## Reproduce the reference results

Use the reproduction ZIP with the feature ZIP for original-checkpoint evaluation without training or optional refitting. Use S1 for five extraction examples, S2 for paired intervals and the retrospective XSS diagnostic, and S3 with Raw188 for complete packet-to-feature replay.

Obtain the feature ZIP and the reproduction companion from the dataset record or repository. Verify each file against the `SHA256SUMS.txt` supplied at its download location. Keep `ADFR-IoTFlow-V1.zip` unextracted, and extract the companion beside it:

```text
work/
  ADFR-IoTFlow-V1.zip
  ADFR-IoTFlow-V1-reproduction/
    reproduce.py
    requirements.txt
    model_config.json
    reference_metrics.csv
    reference_results.json
```

Follow the companion README for environment requirements and commands. `evaluate_checkpoints.py` verifies the original checkpoints and stored preprocessing, applies frozen calibration thresholds, and checks score/decision digests and point results for ten configurations. `reproduce.py` separately supports optional refitting. Paired intervals and packet-to-feature replay are provided by S2 and S3. Exact floating-point agreement depends on the software build and hardware.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0)
https://creativecommons.org/licenses/by/4.0/

Dataset creators: Fifto Nugroho and Hadhrami Ab Ghani.

CC BY 4.0 covers the feature and label tables, session metadata, schema, packet/event/mapping data and dataset documentation. S1-S3 code and dependency configuration are MIT; their included data, metadata and documentation are CC BY 4.0. See `LICENSING.md` and each package's file-level notices for the exact scope.

The separate reproduction code and its software documentation are licensed under MIT, as specified in the reproduction package. The MIT licence does not replace the dataset CC BY 4.0 licence. Third-party dependencies retain their own licences.

## Suggested citation

Nugroho, F., & Ab Ghani, H. (2026). *ADFR-IoTFlow: A Controlled Benchmark for HTTP Intrusion Detection* (Version 1.0) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.24601995
