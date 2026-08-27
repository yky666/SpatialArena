# DA-2K

| Field | Value |
| --- | --- |
| Domain | Spatial perception and depth awareness |
| Modality | Image-based depth QA / annotations |
| Task format | Depth-related QA |
| Spatial focus | Depth ordering, distance, transparent and reflective surfaces, indoor/outdoor scenes |
| Answer type | Usually discrete answer or short answer depending on harness |
| Metrics | Accuracy / benchmark average score |
| Size / splits | 2k+ samples |
| License / access | To verify |
| Official links | [SpatioLM depth data](https://huggingface.co/datasets/edatai/spatiolm-depth) |

## Summary

DA-2K is used in SpatioLM-style spatial perception evaluation. It focuses on depth awareness rather than general scene QA.

## Data Format

The benchmark should be treated as annotated visual QA data, not as images alone. Samples include image references, prompts, and depth-related ground truth.

## Evaluation

Evaluation is usually reported as average accuracy or category-wise accuracy across scene and material subsets.

## Spatial Intelligence Relevance

DA-2K is useful for evaluating metric and ordinal depth perception, including hard cases such as reflective and transparent objects.

## Caveats

Confirm the exact release and task YAML before comparing numbers with a paper, because small preprocessing differences can affect aggregate scores.

