# SQA3D

| Field | Value |
| --- | --- |
| Domain | Situated 3D question answering |
| Modality | ScanNet scenes + situation text + QA |
| Task format | Open-ended situated QA |
| Spatial focus | Egocentric reference frames, situated object search, direction reasoning |
| Answer type | Short natural-language answers |
| Metrics | EM-1, EM-R1 |
| Size / splits | ScanNet-based; our SpatioLM setup uses 3,519 test rows |
| License / access | To verify |
| Official links | [Project](https://sqa3d.github.io/), [GitHub](https://github.com/SilongYong/SQA3D) |

## Summary

SQA3D extends 3D QA with situated context. A model must answer according to where the agent is and what the agent is facing, not just according to a global scene description.

## Data Format

Each row contains scene-level QA plus a situation field:

```json
{
  "question_id": 220602000017,
  "scene_id": "scene0702_00",
  "question": "Which direction should I go if I want to use soap?",
  "situation": "I am sitting on the toilet with a toilet paper roll to my left.",
  "answers": ["right"]
}
```

## Evaluation

The standard evaluation uses exact-match style metrics after answer normalization.

## Spatial Intelligence Relevance

SQA3D is valuable for embodied spatial intelligence because the answer depends on agent-centric references such as left, right, front, and relative location.

## Caveats

Prompt formatting matters: omitting the situation can change the task into ordinary scene QA and produce misleading results.

