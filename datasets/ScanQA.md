# ScanQA

| Field | Value |
| --- | --- |
| Domain | 3D indoor scene question answering |
| Modality | ScanNet scenes + language QA; commonly adapted to point cloud, RGB-D, or video-frame inputs |
| Task format | Open-ended QA |
| Spatial focus | Object attributes, scene semantics, object relations, spatial scene understanding |
| Answer type | Short natural-language answers, often multiple references |
| Metrics | BLEU-1, BLEU-4, METEOR, ROUGE-L, CIDEr |
| Size / splits | ScanNet-based QA dataset; exact split counts depend on release and evaluation setup |
| License / access | To verify |
| Official links | [GitHub](https://github.com/ATR-DBI/ScanQA), [Paper](https://arxiv.org/abs/2112.10482) |

## Summary

ScanQA evaluates open-ended question answering over 3D indoor scenes. It is useful for studying how models connect 3D scene perception with natural-language answers.

## Data Format

The dataset is not pure video. A typical evaluation row contains a scene identifier, a question, and one or more valid reference answers:

```json
{
  "question_id": "val-scene0011-0",
  "scene_id": "scene0011_00",
  "question": "What color is the chair in the kitchen?",
  "situation": "",
  "answers": ["dark brown", "brown"]
}
```

## Evaluation

Evaluation usually treats model output as a generated answer and compares it with references using captioning-style language metrics. This makes ScanQA sensitive to wording and answer normalization.

## Spatial Intelligence Relevance

ScanQA is more semantic than metric: it probes whether a model can use 3D scene context to answer questions about objects, attributes, and relations.

## Caveats

Official test annotations may not always include public answers. Some reproduction pipelines use validation split as a measurable test set.

