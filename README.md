# PairAD

**PairAD: Target-Adaptive Selection and Contextual Grounding of Semantic Transitions for Medical Anomaly Detection and Localization**

Jian Li, Huadong Tang, Shan An, Chao Zhang, Fuxin Liang, and Sai Ho Ling

Accepted to the AAAI 2027 Main Technical Track.

PairAD detects anomalies in medical images and localizes the regions that support each prediction. It describes a finding as a change between two appearances, such as a smooth boundary becoming irregular. The difference between their text embeddings provides a direction for image-level scoring. To localize the change, PairAD measures how attention between the global image token and individual patches responds to that transition in a frozen vision transformer. This lets patches with similar local appearances receive different scores depending on their anatomical context.

We evaluate PairAD on six BMAD datasets spanning brain MRI, liver CT, chest X-ray, retinal OCT, and histopathology. In the zero-shot setting, PairAD uses six fixed transition prototypes and first sees target images at test time. In the unsupervised target adaptation setting, it selects transitions from a pool of 64 using 32 unlabeled target validation images. The few-shot model uses the selected transitions and four labeled target images per class.

## Code availability

The implementation will be released in this repository.
