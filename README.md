# SpatialArena

A curated index of datasets, benchmarks, and evaluation resources for spatial intelligence.

This repository focuses on metadata, task definitions, evaluation dimensions, and official download entry points. It does not host raw videos, images, point clouds, scans, or model weights.

## Scope

Spatial intelligence is used here in a broad but practical sense: the ability of an AI system to perceive, localize, reason about, remember, and act within 2D, 3D, egocentric, allocentric, embodied, or multi-view spaces.

The index emphasizes resources useful for:

- visual-spatial reasoning in VLMs and MLLMs
- 3D scene question answering
- embodied spatial understanding
- metric estimation, depth, distance, size, direction, and counting
- multi-view and video-based spatial localization
- spatial benchmarks connected to robotics, navigation, and manipulation

## Dataset Index

| Dataset / Benchmark | Date | Primary Domain | Modality | Task Format | Spatial Focus | Metrics / Evaluation | Size / Split | Entry |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [VSI-Bench](datasets/VSI-Bench.md) | 2024-12 | Indoor 3D / Embodied VLM | egocentric video + QA | open numeric QA + multiple choice | object count, size, distance, direction, route planning, appearance order | exact match, mean relative accuracy | 5k+ QA pairs; 288+ videos reported | [HF](https://huggingface.co/datasets/nyu-visionx/VSI-Bench) |
| [ScanQA](datasets/ScanQA.md) | 2021-12 | Indoor 3D QA | ScanNet scenes + QA | open-ended QA | object attribute, scene semantics, object relations | BLEU, METEOR, ROUGE-L, CIDEr | ScanNet-based QA | [Project](https://github.com/ATR-DBI/ScanQA) |
| [SQA3D](datasets/SQA3D.md) | 2022-10 | Situated 3D QA | ScanNet scenes + situated QA | open-ended situated QA | egocentric reference frame, situated reasoning, object search | EM-1, EM-R1 | ScanNet-based QA | [Project](https://sqa3d.github.io/) |
| [DA-2K](datasets/DA-2K.md) | 2024 | Depth / Spatial Perception | image + QA / depth annotation | depth awareness QA | relative depth, absolute depth, transparent/reflective cases | accuracy / average score | 2k+ samples | [HF](https://huggingface.co/datasets/edatai/spatiolm-depth) |
| [ViewSpatial-Bench](datasets/ViewSpatial-Bench.md) | 2025-05 | Multi-perspective VLM | image + QA | multiple choice | camera and human-perspective spatial localization | accuracy | 5,700+ samples | [Project](https://zju-real.github.io/ViewSpatial-Page/) |
| [CV-Bench](datasets/CV-Bench.md) | 2024 | 2D/3D visual reasoning | image + QA | multiple choice | 2D relation, 3D relation, counting | accuracy | 2,638 test samples in our setup | [HF](https://huggingface.co/datasets/nyu-visionx/CV-Bench) |
| [SpatialBench](datasets/SpatialBench.md) | 2025 | VLM spatial reasoning | image / QA | QA benchmark | metric depth, spatial relation, embodied reasoning | benchmark-specific | test-only benchmark | [Project](https://spatialbench.github.io/) |
| [Space3D-Bench](datasets/Space3D-Bench.md) | 2024-08 | Indoor 3D QA | Replica 3D scenes + QA | open-ended QA | taxonomy-balanced indoor spatial questions | VLM-assisted grading / accuracy | 1,000 QA pairs | [arXiv](https://arxiv.org/abs/2408.16662) |
| [SpatialVLM](datasets/SpatialVLM.md) | 2024 | Spatial VLM training / evaluation | image + spatial QA | QA / instruction tuning | quantitative 3D relationships, depth, size, distance | task-specific | dataset + model resources | [Project](https://spatial-vlm.github.io/) |
| [SpatialRGPT](datasets/SpatialRGPT.md) | 2024 | Grounded spatial reasoning | image + region prompts | region-grounded QA | 2D/3D region-level spatial relations | task-specific | dataset / benchmark resources | [Project](https://anjiecheng.me/SpatialRGPT/) |
| [SR-3D-Bench](datasets/SR-3D-Bench.md) | 2026 | Region-aware 3D reasoning | single-view / multi-view + marked regions | region-grounded QA | spatial regions, geometry, semantics | benchmark-specific | to verify | [GitHub](https://github.com/AnjieCheng/SR-3D) |
| [InternSpatial](datasets/InternSpatial.md) | 2025-06 | Spatial VLM training / benchmark | single-view + multi-view QA | 19 instruction formats | broad spatial reasoning, rotation angle prediction | InternSpatial-Bench | 12M QA pairs reported | [arXiv](https://arxiv.org/abs/2506.18385) |
| [MMSI-Bench](datasets/MMSI-Bench.md) | 2025 | Multi-image spatial intelligence | multi-image + QA | benchmark QA | cross-image spatial reasoning | benchmark-specific | to verify | [Awesome VSR](https://github.com/SIBench/Awesome-Visual-Spatial-Reasoning) |
| [NuScenes-SpatialQA](datasets/NuScenes-SpatialQA.md) | 2025-04 | Autonomous driving | NuScenes + generated QA | qualitative and quantitative QA | driving-scene spatial understanding and reasoning | task-specific | large-scale QA benchmark | [arXiv](https://arxiv.org/abs/2504.03164) |
| [OpenEQA](datasets/OpenEQA.md) | 2024 | Embodied QA | real/sim environments + questions | open vocabulary QA | environment understanding, navigation-relevant memory | LLM match / human evaluation | 1,600+ questions reported | [Project](https://open-eqa.github.io/) |
| [MP3D-EQA / EmbodiedQA](datasets/EmbodiedQA.md) | 2018 | Embodied navigation QA | Matterport3D / SUNCG + QA | navigation + QA | navigation, object localization, environment QA | QA accuracy, navigation metrics | benchmark-specific | [Project](https://embodiedqa.org/) |
| [ALFRED](datasets/ALFRED.md) | 2020 | Embodied household tasks | egocentric vision + language + actions | instruction following | object localization, spatial planning, manipulation | task success, goal-condition success | 25k+ language directives reported | [Project](https://askforalfred.com/) |
| [R2R / RxR](datasets/R2R-RxR.md) | 2018 / 2020 | Vision-language navigation | panoramic indoor trajectories + language | route following | instruction-grounded navigation | SR, SPL, nDTW, SDTW | Matterport3D-based | [R2R](https://bringmeaspoon.org/) |
| [Habitat-Matterport 3D / HM3D](datasets/HM3D.md) | 2021 | Embodied AI simulation | 3D scans | simulation asset | navigation, mapping, spatial memory | simulator task metrics | 1k+ scenes reported | [Project](https://aihabitat.org/datasets/hm3d/) |
| [ScanNet / ScanNet++](datasets/ScanNet.md) | 2017 / 2023 | 3D scene understanding | RGB-D video, mesh, pose, labels | scene dataset | geometry, semantics, 3D grounding | task-specific | large indoor scan corpora | [ScanNet](http://www.scan-net.org/) |
| [ARKitScenes](datasets/ARKitScenes.md) | 2021 | 3D indoor scenes | RGB-D video, camera poses, meshes | scene dataset | mobile 3D reconstruction, layout, depth | task-specific | 5k+ captures reported | [Project](https://github.com/apple/ARKitScenes) |
| [ScanRefer](datasets/ScanRefer.md) | 2020 | 3D visual grounding | ScanNet + referring expressions | grounding | object localization from language | Acc@IoU | 51k descriptions reported | [Project](https://daveredrum.github.io/ScanRefer/) |
| [ReferIt3D / Nr3D / Sr3D](datasets/ReferIt3D.md) | 2020 | 3D referring expression | ScanNet objects + language | grounding / reference resolution | object disambiguation, spatial language | accuracy | 40k+ utterances reported | [Project](https://referit3d.github.io/) |
| [SUN RGB-D](datasets/SUN-RGBD.md) | 2015 | Indoor scene understanding | RGB-D image + 3D boxes | detection / scene understanding | depth, layout, objects | task-specific | 10k+ RGB-D images reported | [Project](https://rgbd.cs.princeton.edu/) |
| [NYU Depth V2](datasets/NYU-Depth-V2.md) | 2012 | Indoor depth | RGB-D images | depth estimation | metric depth | AbsRel, RMSE, delta accuracy | 1,449 labeled pairs reported | [Project](https://cs.nyu.edu/~silberman/datasets/nyu_depth_v2.html) |
| [KITTI Depth / Odometry](datasets/KITTI.md) | 2012 | Driving / depth / geometry | stereo, LiDAR, camera poses | depth, odometry, detection | outdoor metric depth and spatial geometry | task-specific | benchmark-specific | [Project](https://www.cvlibs.net/datasets/kitti/) |

## Taxonomy

| Dimension | Values |
| --- | --- |
| Spatial primitive | depth, distance, size, count, direction, relation, layout, route, pose, region, affordance |
| Visual modality | single image, multi-image, egocentric video, RGB-D, point cloud, mesh, panorama, simulator scene |
| Answer format | multiple choice, short answer, numeric answer, free-form answer, grounding box/mask, trajectory/action |
| Reference frame | camera-centric, human/agent-centric, object-centric, world/allocentric, multi-view |
| Data role | evaluation benchmark, training dataset, simulator asset, scene corpus, auxiliary perception benchmark |
| Evaluation style | exact match, language metric, numeric tolerance, relative accuracy, grounding IoU, navigation success, task success |

## What To Record For Each Dataset

Each dataset card should capture:

- official name and links
- paper / project / code / data entry points
- date and maintainer
- modality and input assets
- annotation fields
- task type and prompt style
- answer type
- metrics
- size and split details
- license / access restrictions
- relevance to spatial intelligence
- known caveats
- local reproduction notes if used in our experiments

## Repository Policy

- This repository records metadata and access instructions only.
- Raw datasets, model checkpoints, generated evaluation outputs, and large binary files should not be committed.
- Use `To verify` when an item is not confirmed from an official source.
- Prefer official project pages, papers, Hugging Face repositories, GitHub repositories, or benchmark documentation.
- Contributor attribution in this repository is restricted to `yky666`.

## Contributor

- yky666
