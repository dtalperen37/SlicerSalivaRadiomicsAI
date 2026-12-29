# Public release checklist

## Completed in source review
- [x] Public repository exists.
- [x] MIT license file is present.
- [x] Synthetic demo assets are included.
- [x] No model checkpoint files are present in the source package.
- [x] Python files pass static syntax compilation.
- [x] Source package scan found no embedded GitHub token or absolute Windows user path.

## Required before tagging a release
- [ ] Run both modules in a clean 3D Slicer 5.10.0 installation.
- [ ] Confirm all engine resource paths resolve after Extension packaging.
- [ ] Verify all four synthetic phantom views and mask overlays visually.
- [ ] Run live demo measurements and local HTML/CSV report generation.
- [ ] Test on a second supported operating system or clearly declare Windows-only support.
- [ ] Confirm third-party license notices and institutional/publication permissions.
- [ ] Review all outputs for patient identifiers and hidden metadata.
- [ ] Replace any remaining placeholder repository URLs.
- [ ] Add a real Slicer screenshot after the smoke test.
- [ ] Verify CMake packaging and Extension Index build.
- [ ] Obtain institutional and all rightsholder approvals for the exact published commit.

## Explicit limitations
The portable demo uses synthetic phantoms and precomputed demonstration masks; it does not perform live CNN inference or full PyRadiomics extraction. The research module requires separately authorized local assets. No independent clinical validation is claimed.
