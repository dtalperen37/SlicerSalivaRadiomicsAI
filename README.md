# SalivaRadiomics AI

**Experimental, research-only 3D Slicer extension** for four-gland B-mode ultrasound mask review, quantitative image analysis and transparent reporting.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.txt)

> **Research software only.** This project is not a medical device and is not intended for diagnosis, treatment decisions, or clinical salivary-flow assessment. No independent clinical validation is claimed.

## Modules

### SalivaRadiomics AI | Portable DEMO (`SalivaDemo`)

A self-contained demonstration using procedurally generated ultrasound-like phantoms and synthetic masks. It illustrates loading, mask overlays, basic descriptive measurements and local report generation.

- No patient data or external model weights are required.
- The displayed CNN masks are precomputed demonstration outputs, not live inference.
- The demo does not implement the complete PyRadiomics workflow or live CNN inference.
- Synthetic numerical results must not be interpreted as clinical performance.

### SalivaRadiomics AI | Research (`SalivaResearchV90000`)

An experimental research workflow for authorized local deployments. It can connect to separately held model and report assets, support expert mask review, extract classical/adaptive radiomics and CNN-derived features, perform QC, and create local reports.

**Research assets are not included:** model checkpoints, fitted model parameters, participant-level data, private cohorts and local configuration files must be obtained and authorized separately. The repository does not imply that the V90000 model is deployed or independently validated.

## Installation for source testing

1. Install a compatible 3D Slicer release (the development target is 5.10.0).
2. Download or clone this repository.
3. In Slicer, open **Edit → Application Settings → Modules → Additional module paths**.
4. Add both the `SalivaDemo` and `SalivaResearchV90000` directories.
5. Restart Slicer and open the module from the **Research** category.

The portable demo is the recommended first test. The research module requires a separately configured, authorized local Python runtime and assets. Dependency installation is not automatic.

## Data, privacy and security

- The included demo NRRD files are synthetic phantoms.
- Do not commit patient images, DICOM/NIfTI/NRRD clinical volumes, masks derived from patients, participant tables, model weights, fitted parameters, reports, logs or local configuration files.
- Research reports may contain sensitive derived health information or image identifiers. Keep them local and inspect exports before sharing.
- The software is designed for local processing; users remain responsible for their environment and data governance.

## Reproducibility and validation status

The source preview has passed static Python syntax compilation during preparation. This is **not** equivalent to a clean-install test inside 3D Slicer. Before a public tagged release or Extensions Index submission, maintainers must complete the Slicer smoke test, verify module packaging and resource paths, inspect the synthetic demo visually, and document supported Slicer/platform versions.

No clinical accuracy, diagnostic performance, external validation, or regulatory clearance is claimed.

## Attribution

Maintainer: Dr. Alperen Tekin, Department of Oral and Maxillofacial Radiology, Istanbul Medeniyet University, Istanbul, Türkiye.

If you use or adapt this software, cite the repository and the associated study when a peer-reviewed publication becomes available. No study DOI is assigned in this source preview.

## License

Source code is distributed under the MIT License. Third-party dependencies and assets retain their own licenses.
