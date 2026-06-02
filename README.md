# CW1

Latex : https://www.overleaf.com/1461148334cggnxpfcdcvc#c89542

In this coursework, I implemented a model for breast tissue density prediction from digital screening mammography data. Mammograms are X‑ray images acquired as part of regular breast cancer screening programmes. Breast tissue density is an important risk factor and is categorised into four classes according to the BI‑RADS (Breast Imaging Reporting and Data System) standard:

- Class A – Almost entirely fatty: The breast is composed mostly of fatty tissue with minimal fibroglandular density.
- Class B – Scattered areas of fibroglandular density: There are some dense areas, but most of the tissue is still fatty.
- Class C – Heterogeneously dense: Many areas of dense tissue are present, which may obscure small masses.
- Class D – Extremely dense: The breast is composed predominantly of dense tissue, making mammographic interpretation and cancer detection more challenging.

The task is to develop and evaluate a predictive model capable of automatically assigning these density categories from mammographic images.

The project is divided in the following parts:

* **Part A**: Data augmentation pipeline within the `MammoDataset` class.
* **Part B**: Impletation of a model for image classification within the `MammoNet` class.
* **Part C**: Subgroup performance analysis.
* **Part D**: Inspection the trained model by analysing feature embeddings.
