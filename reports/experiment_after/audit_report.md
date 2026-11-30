# VAE Anomaly Audit Report

## Audit Summary

- Images audited: 200
- Anomaly threshold: 232.8195
- Images flagged: 9
- Mean anomaly score: 152.0112

## Flagged Images

| Image ID | Reconstruction Error | Evidence |
|---:|---:|---|
| 18 | 251.7108 | Above calibrated threshold |
| 27 | 239.2976 | Above calibrated threshold |
| 70 | 244.1819 | Above calibrated threshold |
| 86 | 238.2897 | Above calibrated threshold |
| 92 | 238.0754 | Above calibrated threshold |
| 100 | 238.8518 | Above calibrated threshold |
| 111 | 232.9916 | Above calibrated threshold |
| 122 | 314.2209 | Above calibrated threshold |
| 141 | 242.6382 | Above calibrated threshold |

## Additional Image Inspections

| Image ID | Sampled Mean | Sampled Std | Fraction Above Threshold |
|---:|---:|---:|---:|
| 111 | 232.1946 | 7.5159 | 45.00% |

## Visual Evidence

![Flagged images](contact_sheet_1.png)

## Limitations

Flags indicate elevated reconstruction error, not confirmed anomalies. The detector may miss unseen digits or flag unusual seen-digit handwriting.