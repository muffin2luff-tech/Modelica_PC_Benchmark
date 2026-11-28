# Answers

`answers.jsonl` contains one canonical answer for each of the 593 public
benchmark tasks.

Answers are grounded in the Modelica Language Specification (MLS)
3.7. For applicable connection and equation tasks, OpenModelica 1.27.1 can be
used to reproduce flattened constraints and corroborate independently derived
semantic judgments. The language specification remains the semantic authority,
including for Specification-Boundary Diagnostics where compiler support may be
incomplete.

## Use

Use these records only after collecting a model response. They must not be
included in model-facing prompts or request payloads. The JSON request files in
`benchmark_P1_545/prompts/` and `benchmark_P2_48/prompts/` are the complete
model-facing materials.

## Record fields

- `task_id`: unique benchmark task identifier.
- `collection`: `benchmark_P1_545` or `benchmark_P2_48`.
- `target` and `answer_type`: task response contract.
- `answer`: canonical answer for local evaluation.
