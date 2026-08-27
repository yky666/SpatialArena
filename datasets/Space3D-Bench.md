# Space3D-Bench

| Field | Value |
| --- | --- |
| Domain | Indoor 3D spatial QA |
| Modality | Replica scenes with point clouds, posed RGB-D images, navigation meshes, 3D object detections |
| Task format | Open-ended spatial QA |
| Spatial focus | General indoor spatial question taxonomy |
| Answer type | Natural-language answer |
| Metrics | Accuracy with grading system |
| Size / splits | 1,000 QA pairs reported |
| License / access | To verify |
| Official links | [arXiv](https://arxiv.org/abs/2408.16662) |

## Summary

Space3D-Bench collects spatial questions over Replica scenes and emphasizes a balanced taxonomy of indoor spatial objectives.

## Data Format

The benchmark connects textual QA with rich 3D scene assets, including posed views and scene geometry.

## Evaluation

The paper describes a grading system for natural-language responses rather than simple option matching.

## Spatial Intelligence Relevance

It is useful for evaluating 3D scene-level reasoning beyond single-image spatial cues.

## Caveats

Because grading may involve language-model assistance, reproducibility requires freezing the evaluator.

