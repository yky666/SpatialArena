# VSI-Bench

| Field | Value |
| --- | --- |
| Domain | Indoor 3D spatial reasoning for MLLMs |
| Modality | Egocentric scene video + question-answer metadata |
| Task format | Numeric short answer and multiple choice |
| Spatial focus | Counting, distance, size, direction, route planning, appearance order |
| Answer type | Number, short phrase, option letter |
| Metrics | Exact match for multiple choice; mean relative accuracy for numeric answers |
| Size / splits | 5k+ QA pairs; 288+ real videos reported; our SpatioLM setup uses 5,130 test rows |
| License / access | To verify from official data card |
| Official links | [HF](https://huggingface.co/datasets/nyu-visionx/VSI-Bench), [ModelScope](https://modelscope.cn/datasets/AI-ModelScope/VSI-Bench) |

## Summary

VSI-Bench evaluates whether multimodal models can perceive, remember, and reason over 3D indoor spaces from egocentric video. It is especially useful for measuring spatial reasoning that cannot be solved by ordinary object recognition alone.

## Data Format

The benchmark is not a pure video collection. Each sample links a video scene to semantic QA metadata:

```json
{
  "id": 0,
  "dataset": "arkitscenes",
  "scene_name": "41069025",
  "question_type": "object_counting",
  "question": "How many table(s) are in this room?",
  "ground_truth": "4",
  "options": null
}
```

The visual asset is usually resolved as `<dataset>/<scene_name>.mp4`.

## Evaluation

Multiple-choice question types use exact matching. Numeric-answer question types, such as absolute distance, counting, object size, and room size, use mean relative accuracy over tolerance thresholds.

## Spatial Intelligence Relevance

VSI-Bench is one of the most relevant benchmarks for video-based spatial intelligence because it covers metric estimation, object-level relations, navigation-like route planning, and temporal appearance order within the same scene.

## Caveats

The benchmark depends on correct video path resolution and frame sampling. Results may vary if the evaluation harness changes the visual sampling strategy or prompt template.

