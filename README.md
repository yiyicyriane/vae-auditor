# VAE Auditor

CSYE 7380 — Assignment III: The VAE Meets the Agent

## Project Overview

This project combines a Variational Autoencoder (VAE) trained on MNIST with an LLM-based agent that autonomously audits incoming images and publishes evidence-based reports to GitHub.

## Question 1: VAE Experiments

- Compared five VAE configurations with different KL regularization weights and latent dimensions.
- Evaluated reconstruction loss, KL divergence, generated images, and latent-space representations.
- Trained an anomaly detector with digit 9 held out.

## Question 2: AI Agent

Implemented a Gemini-powered agent with four tools:

- `score_batch`: Calculates reconstruction-based anomaly scores.
- `inspect_image`: Evaluates reconstruction-score stability.
- `save_contact_sheet`: Generates visual audit evidence.
- `publish_report`: Validates and publishes reports to GitHub.

## Key Results

| Metric | Result |
|---|---:|
| Detector AUROC | 0.4756 |
| Test false-alarm rate | 4.65% |
| Test detection rate | 2.38% |
| Agent precision | 11.11% |
| Agent recall | 5.00% |
| Successful audit LLM calls | 4 |

The agent successfully completed the audit, although anomaly detection accuracy remained limited by the underlying VAE.

## Reliability Experiment

An inconsistent publication-tool parameter caused a rejected tool call. Removing the redundant parameter and calculating it deterministically reduced the number of LLM calls from five to four and eliminated the observed tool error.

## Audit Reports

- [Main Audit Report](reports/audit_report.md)
- [Before Experiment](reports/experiment_before/audit_report.md)
- [After Experiment](reports/experiment_after/audit_report.md)

## Setup

The notebook can be executed in Google Colab.

Required Colab Secrets:

- `GEMINI_API_KEY`
- `GITHUB_TOKEN`
- `GITHUB_REPO`

Credentials are not included in this repository.

## Files

- `Assignment_III.ipynb`: Complete implementation with execution outputs.
- `Assignment_III.html`: HTML export of the notebook.
- `reports/`: Agent-generated reports and visual evidence.
