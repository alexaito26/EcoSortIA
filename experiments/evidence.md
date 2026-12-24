# EcoSort: experimental evidence summary

This summary transcribes aggregate numeric observations from locally retained research artifacts. It excludes images, datasets, checkpoints and local paths. The original artifacts have not been reviewed for redistribution. Hashes identify artifacts but do not independently verify their provenance or grant access.

Four YOLOv8s checkpoints record the following training-time validation metrics. Dataset splits and class vocabularies differ, so the rows are not a controlled comparison on a common test set. The 30-image column is exact class-string agreement for the highest-confidence detection against manually assigned image labels; it is not detection mAP.

| Model | Validation images | Precision | Recall | mAP@0.50 | mAP@0.50:0.95 | Prototype images |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 4,776 | 0.81656 | 0.81673 | 0.86401 | 0.83378 | 13/30 |
| 2 | 4,776 | 0.83349 | 0.80146 | 0.86941 | 0.83851 | 14/30 |
| 3 | 328 | 0.89294 | 0.92531 | 0.94144 | 0.86020 | 14/30 |
| 4 | 1,492 | 0.79262 | 0.77978 | 0.83784 | 0.77834 | 12/30 |

A later Model 2 validation in the notebook, using confidence 0.25 and IoU 0.6, reports precision 0.830, recall 0.805, mAP@0.50 0.804 and mAP@0.50:0.95 0.779. It is a separate evaluation. The exact cause of the difference has not been isolated. Model 4's notebook also contains a separate earlier run; this table refers to the final 100-epoch checkpoint. The small prototype sample and inconsistent label vocabularies limit interpretation.

| Retained source artifact | SHA-256 |
| --- | --- |
| Model 1 notebook | 9e4be4c3605d3c197f957838574f4970774ce145685b6484f2812b428060ca7b |
| Model 2 notebook | 9470a3c137c98c640f2141efaad4b1eb1f7db0d7de24593c165b5b3722744a58 |
| Model 3 notebook | c951e9f033d903db4ccf8d9bd2880b491422d4efe549f2d0ef6801c1212d5121 |
| Model 4 notebook | a151c7620532fd73c195d98e97d0d9b2125113014acb36195094f20479e2add7 |
| 30-image comparison notebook | bed5cfec5b9b3c5d97cb3c7923051a7fbd8282cf6e82363caac72db9e1dfb629 |
| Model 1 checkpoint | de6be8f995bf482760f26f204c56cf382f89ab5722af90c281d794c270b23fb9 |
| Model 2 checkpoint | cfbb12842b25e48d45fe44fc71f352b8cff857525257073334dfb28c47aefc68 |
| Model 3 checkpoint | 77f9f70f4c91ebef7d78196f26876dfa236fd06cb6e5348f721118b2cd427183 |
| Model 4 checkpoint | 1a2858fe0fa6c42521e366ab2cf4b4e0b63d591598bfd82ea58464f9b394607a |

Data licences, split manifests, class definitions, label quality and provenance need independent review before datasets or models can be distributed. In particular, a preprocessing notebook records automatically generated labels including full-image fallback boxes; their use in each experiment has not been established.
