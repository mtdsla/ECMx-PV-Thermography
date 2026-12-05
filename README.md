# ECMx PV Thermography — Supplementary Materials

Private staging repository for the supporting data and code for *CNN Performance Predictability and Data Requirements for Image-Based Photovoltaic Fault Classification* (Asghari, Rostami, Gholami).

[Download the complete supplementary package](ECMx_Supplementary_Public_Package.zip). Extract it to browse the files on GitHub or use the ZIP as a Kaggle dataset upload. The archive contains Supplementary Data S1 (`.xlsx`), training and analysis code, fixed split manifests, seed-level run records, recorded execution environments, and available diagnostic outputs. Its internal README explains the directory structure and setup.

The original 24×40-pixel thermal images and pretrained weights are not redistributed. Obtain the source images from [Raptor Maps InfraredSolarModules](https://github.com/raptormaps/InfraredSolarModules). The published manifests use portable `images/<metadata_id>.jpg` paths and retain image identifiers and MD5 hashes.

**Record scope:** TensorFlow epoch histories were not retained. Per-image test predictions were retained for VGG-19 and ResNet-50, but not the two PyTorch models; some PyTorch classification reports are unavailable, and PyTorch confusion matrices are not included. The environment records reflect the actual final runs, which used different software and compute configurations. Parameter counts are reported in the paper; comparable runtime benchmarks were not performed.

No license has been selected for these materials yet. Keep the repository private until the authors agree on reuse terms and the package is ready for public release.
