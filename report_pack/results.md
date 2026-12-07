# Can a model that knows only the damped oscillator predict a playground swing?: results

## Table 1 · Results

| Quantity | Value |
|---|---|
| Biggest error against the answer sheet | 0.00579 |
| Success test | passed |
| Training time | 83 s |
| Model size | 23720 numbers |
| Example-learner, 64 examples: biggest error | 1.55 |
| Outside the range: law-learner / example-learner | 0.00579 / 3.97 |
| Smallest model that passes | 6760 numbers at 2 bits = 1690 bytes |
| Language model (llama3.2:1b, about 1.3 GB): its 3 answers | 403.09, 0.0284, 1.875 |
| Language model: biggest error / spread of its answers | 403 / 403 |
| Time per answer: language model / your model | about 52.96 s / 107.9 µs |

## Table 2 · Checks

| Check | Result |
|---|---|
| New points | 0.0114 at the checking points, 0.0114 at 1,000 new points |
| Must always be true | holds at 100.0% of 2,000 moments |
| c changed by 20% | the answer moves by 0.00402; the model's own score did not warn us |

**What the law leaves out:** air drag that changes with speed, friction in the chain joints, the rider moving, and swings above small angles (1 m on a 2.5 m chain is about 24 degrees).
