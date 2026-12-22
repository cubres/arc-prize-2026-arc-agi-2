# Solving ARC-AGI-2 puzzles

Experiments for ARC Prize 2026, ARC-AGI-2: infer the rule behind a few grid examples and apply it to a new grid. The repository covers test-time training, small symbolic solvers and runtime studies, with negative results kept.

## Results

- Best recorded official score: **31.11**. It is a credited rerun of a public recipe, used as a control, not a method of ours.
- Our connected-object selector solved 4 of 200 public training tasks against 2 for an owned baseline, with no losses. Its effect next to the neural solver is not measured. [Report](object-selection-2026-10-12/README.md).

![Measured object-rule screen](object-selection-2026-10-12/measured-object-screen.svg)

## What is here

| Folder | Contents |
|---|---|
| [object-selection-2026-10-12/](object-selection-2026-10-12/README.md) | The connected-object selector |
| [proposal-origin-support-2026-10-14/](proposal-origin-support-2026-10-14/README.md) | Does a copied proposal change the chosen answer |
| [official-submissions/](official-submissions) | Submission records |
| [experiments/](experiments), [tools/](tools) | Experiment reports and reusable tools |
| [datasets/](datasets) | Dataset cards |
| [journal/](journal) | Strategy notes and lessons |

Working log: the other dated folders, and [docs/LOG.md](docs/LOG.md).

## How to run

Each folder has its own README. For example:

```bash
cd object-selection-2026-10-12
python -B invented_controls.py
python -B adapter_controls.py
python -B make_plot.py
```

## Credits and licence

The 31.11 run reuses [koushikrudra's](https://www.kaggle.com/koushikrudra) recipe "failed-in-aimo" V1 (Apache-2.0), from the public NVARC line, with the model `sorokin/qwen3_4b_grids15_sft139`. [What was changed](official-submissions/2026-10-08-v12-credited-rerun/README.md).

[Apache-2.0](LICENSE). Some folders carry their own licence or notice file.
