# [Your project title]

**Question:** Can a model that learns only from [your law], with no measured data, [predict what] for [which person] to within [number]?

**Author:** [Name], [student number] · The Evolution of Machine Learning and AI, SETU

## The law

[The law in plain words, then the equation. What it leaves out.]

## How to run it

1. Open each notebook in `notebooks/` in Google Colab (File → Upload notebook), or run them locally with Python 3.
2. Run the cells from the top. The random seed is fixed in the first cell, so the results repeat.
3. Pictures and tables are saved in `results/`.

| Notebook | What it does |
|---|---|
| `notebooks/capstone_step1.ipynb` | My law, its numbers, its start, its answer sheet |
| `notebooks/capstone_step2.ipynb` | The model that learns my law with no data |
| `notebooks/capstone_step3.ipynb` | The comparison with the example-learner |
| `notebooks/capstone_step4.ipynb` | The three checks |

## Results

| | My model | Example-learner (best) |
|---|---|---|
| Error against the answer sheet | | |
| Time per answer | | |
| Size (numbers) | | |

**Answer to my question:** [one sentence, with a number]

**Smallest model that passes my success test:** [size]

## Checks

| Check | Result |
|---|---|
| New points | Biggest error 0.0114 at the checking points, 0.0114 at 1,000 new points |
| Must always be true | Holds at 100.0% of 2,000 moments |
| 20% wrong-law test | The answer moves by 0.00402; the model's own score did not warn us |

**What the law leaves out:** PROPOSED WORDING TO AGREE: air that changes with speed, friction in the chain joints, the rider moving, and swings above small angles (1 m on a 2.5 m chain is about 24 degrees).

## Limits

[What the law leaves out; what the checks showed.]

## How I used AI tools

See [AI_USE_LOG.md](AI_USE_LOG.md).
