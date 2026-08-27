# ScanRefer

| Field | Value |
| --- | --- |
| Domain | 3D visual grounding |
| Modality | ScanNet scenes + referring expressions |
| Task format | Language-to-object grounding |
| Spatial focus | Object localization from spatial language |
| Answer type | 3D object / bounding box |
| Metrics | Acc@IoU thresholds |
| Size / splits | 51k descriptions reported |
| License / access | To verify |
| Official links | [Project](https://daveredrum.github.io/ScanRefer/) |

## Summary

ScanRefer asks models to localize objects in 3D scenes based on natural-language referring expressions.

## Data Format

Samples pair ScanNet objects with language descriptions.

## Evaluation

Grounding is evaluated by 3D IoU between predicted and target object boxes.

## Spatial Intelligence Relevance

It is useful for testing spatial language grounding at the object level.

## Caveats

It evaluates grounding rather than open-ended spatial QA.

