<h1 align="center">
  <img src="assets/cover.png" alt="PairAD. A smooth contour becomes irregular along one edge." width="100%">
</h1>

<p align="center">
  <strong>Target-Adaptive Selection and Contextual Grounding of Semantic Transitions<br>
  for Medical Anomaly Detection and Localization</strong>
</p>

<p align="center">
  <a href="https://openreview.net/profile?id=~Jian_Li45">Jian Li</a> ·
  <a href="https://openreview.net/profile?id=~Huadong_Tang1">Huadong Tang</a> ·
  <a href="https://openreview.net/profile?id=~Shan_An1">Shan An</a> ·
  <a href="https://openreview.net/profile?id=~Chao_Zhang73">Chao Zhang</a> ·
  <a href="https://openreview.net/profile?id=~Fuxin_Liang1">Fuxin Liang</a> ·
  <a href="https://openreview.net/profile?id=~Sai_Ho_Ling1">Sai Ho Ling</a><br>
  <strong>AAAI 2027</strong> · Main Technical Track
</p>

<p align="center">
  <a href="#localization-examples">Localization examples</a> ·
  <a href="#method">Method</a> ·
  <a href="#evaluation">Evaluation</a> ·
  <a href="#code-availability">Code availability</a>
</p>

PairAD examines a single medical image using pairs of descriptions such as *smooth margin → irregular margin*. It scores the image for signs of abnormality and produces a map of the regions that support the prediction.

## Localization examples

[![Brain MRI, liver CT, and retinal OCT examples with reference lesions in red and anomaly maps from four methods. PairAD appears in the rightmost column.](assets/localization.png)](assets/localization.png)

The left column marks the reference lesion in red. MVFA-AD, MadCLIP, and VisualAD appear in the middle. The right column shows PairAD with the bank selected from 32 unlabeled target validation images. On the liver CT example, its strongest response falls on the annotated lesion at the lower edge of the liver.

## Method

**Select the transitions.** PairAD starts with 64 expected–suspicious pairs describing changes in morphology, texture, boundary, distribution, signal, and structure. When unlabeled target images are available, it selects at most one supported transition per family.

**Score the image and locate the evidence.** The direction between each pair's text embeddings supplies evidence for image-level detection. To localize a finding, PairAD measures how the transition changes attention between the global image token and individual patches in a frozen vision transformer. Two patches with similar textures can therefore receive different scores in different anatomical contexts.

[![PairAD architecture. The upper panel selects a compact transition bank. The lower panel shows the image recognition and spatial grounding branches at four transformer depths.](assets/method.png)](assets/method.png)

## Evaluation

We evaluate on six BMAD datasets spanning brain MRI, liver CT, chest X-ray, retinal OCT, and histopathology. For zero-shot evaluation and unsupervised target adaptation, we train on the five non-target datasets.

| Setting | Use of target images |
| --- | --- |
| Zero-shot | Six fixed transition prototypes, one per family. The model first sees target images at test time. |
| Unsupervised target adaptation | PairAD uses 32 unlabeled images from the target validation split to select its transition bank. Model parameters stay fixed during selection. |
| Few-shot | A separate model uses the same selected bank and trains on four labeled target support images per class. |

## Code availability

The implementation will be released in this repository.
