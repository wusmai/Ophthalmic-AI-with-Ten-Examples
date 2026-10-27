# Ophthalmic AI With Ten Examples

### Comparing Multimodal Large Language Models, Vision Foundation Models, and Vision-Language Models

🚧 **Code release coming soon**

This repository accompanies our manuscript:

**Ophthalmic Artificial Intelligence With Just Ten Examples: Comparing Multimodal Large Language Models, Vision Foundation Models, and Vision-Language Models**

## Overview

We present a comprehensive benchmark comparing three families of artificial intelligence models for ophthalmic image interpretation:

- **Multimodal Large Language Models (MLLMs):** Qwen, GLM, and Gemma
- **Vision Foundation Models (VFMs):** DINOv3, RETFound, VisionFM, and OCTCube
- **Vision-Language Models (VLMs):** CLIP, EyeCLIP, and SigLIP2

Our study investigates whether general-purpose MLLMs can perform clinically relevant ophthalmic imaging tasks using only **ten labeled examples per class**, without task-specific parameter updates.

We compare zero-shot inference, few-shot in-context learning, linear probing, and supervised fine-tuning across multiple ophthalmic imaging modalities.

## Benchmark Tasks

The benchmark covers:

| Task | Dataset | Imaging Modality |
|---|---|---|
| Diabetic retinopathy severity grading | IDRiD | Color fundus photography |
| Diabetic macular edema risk grading | IDRiD | Color fundus photography |
| Glaucoma classification and vertical cup-to-disc ratio estimation | REFUGE | Color fundus photography |
| Cross-dataset cup-to-disc ratio estimation | OHTS | Color fundus photography |
| Retinal disease classification | UCSD OCT | Retinal OCT |
| Drusen and double-layer sign localization | Lesion-OCT | Retinal OCT |
| Angle-closure glaucoma and cataract classification | AS-OCT | Anterior-segment OCT |
| Scleral-spur localization | AS-OCT | Anterior-segment OCT |
| Clinical OCT volume classification | WashU-OCT | Volumetric retinal OCT |

## Evaluation Protocol

We evaluate models under several supervision settings:

1. **Zero-shot:** Inference without task-specific labeled examples.
2. **10-shot in-context learning:** MLLMs receive ten labeled examples per class without parameter updates.
3. **10-shot linear probing:** Vision models are adapted using the same number of labeled examples.
4. **Full-data adaptation:** Linear probing and selected fine-tuning strategies using larger training datasets.
5. **Cross-dataset generalization:** Evaluation on independent datasets without target-dataset adaptation.

## Code Availability

Evaluation scripts, model configurations, and documentation are being prepared for public release.

Public datasets will be accessible through their original providers. Institutionally curated datasets may be subject to institutional and patient privacy restrictions.

## Citation

Manuscript in preparation.

**Ophthalmic Artificial Intelligence With Just Ten Examples: Comparing Multimodal Large Language Models, Vision Foundation Models, and Vision-Language Models**

Citation details will be updated upon publication.

## Contact

**Aaron Y. Lee**  
Department of Ophthalmology and Visual Sciences  
Washington University School of Medicine in St. Louis
