# ECMx PV Thermography — Supplementary Materials

Supporting data and code for *CNN Performance Predictability and Data Requirements for Image-Based Photovoltaic Fault Classification* by Mohammad Mahdi Asghari, Sarmad Rostami, and Aslan Gholami.

[Download the complete licensed supplementary package](ECMx_Supplementary_Licensed_Package.zip). It contains Supplementary Data S1, training and analysis code, fixed split manifests, seed-level run records, actual execution-environment records, and available diagnostic outputs. Extract the ZIP to browse its files. A separate data-only package is prepared for Kaggle.

**Licenses:** The authors' code is licensed under [MIT](LICENSE-CODE.txt). The authors' derived supplementary data and run records are licensed under [CC BY 4.0](LICENSE-DATA.md). These licenses do not cover third-party thermal images or pretrained weights, which are not redistributed. Obtain the source images from [Raptor Maps InfraredSolarModules](https://github.com/raptormaps/InfraredSolarModules); the supplied manifests retain image identifiers and MD5 hashes and use relative `images/<metadata_id>.jpg` paths.

**Record scope:** TensorFlow epoch histories were not retained. Per-image test predictions were retained for VGG-19 and ResNet-50, but not the PyTorch models; some PyTorch classification reports are unavailable, and PyTorch confusion matrices are not included. The recorded software and compute environments varied across final runs. Model parameter counts are reported in the paper, but comparable runtime benchmarks were not performed.

This repository remains private while the authors review the materials for public release.
