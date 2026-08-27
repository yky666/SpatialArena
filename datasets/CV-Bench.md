# CV-Bench

| Field | Value |
| --- | --- |
| Domain | Visual reasoning |
| Modality | Image + multiple-choice QA |
| Task format | Multiple choice |
| Spatial focus | 2D relation, 3D relation, counting |
| Answer type | Option letter |
| Metrics | Accuracy |
| Size / splits | Our SpatioLM setup uses 2,638 test samples |
| License / access | To verify |
| Official links | [HF](https://huggingface.co/datasets/nyu-visionx/CV-Bench) |

## Summary

CV-Bench is a compact visual reasoning benchmark often used as an auxiliary diagnostic for spatial and counting abilities.

## Data Format

Samples contain images, multiple-choice questions, choices, and a ground-truth option. It is not a raw image-only dataset.

## Evaluation

Accuracy is the main metric.

## Spatial Intelligence Relevance

CV-Bench is helpful for quick sanity checks, but it is less directly aligned with full 3D spatial intelligence than video or scene-based benchmarks.

## Caveats

When reproducing SpatioLM, CV-Bench should be treated as an extra check rather than a main paper metric unless explicitly listed in the target paper.

