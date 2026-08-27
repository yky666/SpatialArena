# ViewSpatial-Bench

| Field | Value |
| --- | --- |
| Domain | Multi-perspective spatial localization for VLMs |
| Modality | Images + multiple-choice QA |
| Task format | Multiple choice |
| Spatial focus | Camera perspective and human perspective spatial localization |
| Answer type | Option letter / option text |
| Metrics | Accuracy |
| Size / splits | 5,700+ curated samples reported |
| License / access | To verify |
| Official links | [Project](https://zju-real.github.io/ViewSpatial-Page/), [arXiv](https://arxiv.org/abs/2505.21500) |

## Summary

ViewSpatial-Bench evaluates whether models can reason about spatial relations from different viewpoints. It highlights the gap between camera-centric reasoning and human/allocentric perspective reasoning.

## Data Format

In our local SpatioLM setup, each row contains a question type, one or more image paths, a question, an answer, and multiple choices:

```json
{
  "question_type": "Camera perspective - Relative Direction",
  "image_path": ["ViewSpatial-Bench/scannetv2_val/scene0011_00/original_images/280.jpg"],
  "question": "Could you tell me the location of the counter in comparison to the refrigerator?",
  "answer": "A. right",
  "choices": "A. right\nB. front-up\nC. back-left\nD. front"
}
```

## Evaluation

Accuracy is the primary metric.

## Spatial Intelligence Relevance

This benchmark is valuable for studying reference-frame transfer and multi-perspective localization.

## Caveats

The benchmark is image-based rather than video-based, so it does not directly test spatial memory over long egocentric trajectories.

