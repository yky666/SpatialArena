# Contributing

SpatialArena is maintained as a lightweight metadata index. It should remain easy to review in GitHub diffs.

## Contributor Policy

The only contributor name used in repository files is:

- yky666

Do not add tool, automation, assistant, or third-party operator names as contributors.

## Adding A Dataset

1. Add a dataset card under `datasets/<DatasetName>.md`.
2. Add one row to the table in `README.md`.
3. Use official sources whenever possible.
4. Mark uncertain fields as `To verify`.
5. Do not commit raw data, archives, checkpoints, cache directories, or experiment outputs.

## Dataset Card Template

```markdown
# Dataset Name

| Field | Value |
| --- | --- |
| Domain |  |
| Modality |  |
| Task format |  |
| Spatial focus |  |
| Answer type |  |
| Metrics |  |
| Size / splits |  |
| License / access | To verify |
| Official links |  |

## Summary

## Data Format

## Evaluation

## Spatial Intelligence Relevance

## Caveats
```
