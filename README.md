# Can a model that knows only the damped oscillator predict a playground swing?

**Question:** Can a model that learns only from the damped oscillator, with no measured data, predict the position over time for an engineer designing and testing a playground swing to within 2 cm?

**Author:** Darragh Breheny O'Donovan, [YOUR STUDENT NUMBER] · The Evolution of Machine Learning and AI, SETU

## The law

In plain words: a swing pulled back and let go swings back and forth, and slowly dies away. The pull back towards the middle grows with how far the swing is from the middle. The damping (air and the chains) slows it, in proportion to its speed. The heavier the rider, the harder it is to speed up or slow down.

The equation is that of a damped oscillator:

m · x'' + c · x' + k · x = 0

I wrote it as two connected things, the position x (metres) and the speed v (metres per second):

- dx/dt = v
- dv/dt = −(c · v + k · x) / m

| Number | Value | Where it comes from |
|---|---|---|
| m, mass of rider and seat | 50 kg | My assumption (a typical rider and seat) |
| c, damping from air and chains | 2 kg per second | My assumption (light damping) |
| L, chain length | 2.5 m | My assumption (suggested by my lecturer) |
| k, spring-like constant | 196 N per metre | Derived: k = m × g ÷ L = 50 × 9.81 ÷ 2.5 = 196.2, rounded to 196 |
| Start | x = 1.0 m, v = 0 m/s | My scenario: pulled back 1 m, let go from rest |
| Time looked at | 0 to 30 seconds | My scenario |

With these numbers the swing has a period of about 3.2 seconds and loses energy slowly: after 15 seconds the swing still reaches about 0.7 m from the middle.

**What the law leaves out:** air drag that changes with speed, friction in the chain joints, the rider moving, and swings above small angles (1 m on a 2.5 m chain is about 24 degrees).

## How to run it

1. Open each notebook in `notebooks/` in Google Colab (File → Upload notebook), or run them locally with Python 3.
2. Run the cells from the top. In the notebooks from Week 8 on, run Step 0, then the extra cell directly under it (the training fix from my lecturer, "Cell A"), then my law cell, then the cells below. Run Cell A again after any rerun of Step 0.
3. The random seed is fixed (`seed=0` in the training code, and fixed seeds in the example-learner and the tests), so the results repeat. Training times vary a little from run to run.
4. The pictures and tables from the final run are in `report_pack/` (the contents of `report_pack.zip`).

| Notebook | What it does |
|---|---|
| `notebooks/capstone_step1.ipynb` | My law, its numbers, its start, and its answer sheet made two ways (exact formula and solver, which agree to about 10⁻⁷) |
| `notebooks/capstone_step2.ipynb` | The model that learns my law with no data |
| `notebooks/capstone_step3.ipynb` | The comparison with the example-learner |
| `notebooks/capstone_step4.ipynb` | The three checks |
| `notebooks/capstone_step5.ipynb` | The report pack: every result rebuilt in one run, and the language model comparison |

## Results

| | My model | Example-learner (best) |
|---|---|---|
| Error against the answer sheet | 0.0058 (biggest, over 30 s) | 1.55 (64 noisy examples) |
| Time per answer | about 89 µs | about 3.3 µs |
| Size (numbers) | 23,720 | 1,186 |

The error is the biggest difference from the answer sheet over the 30 seconds, for position (m) and speed (m/s). The times are from my Week 9 run; a standard solver took about 117 µs in the same run, so my model is not faster than the solver. My model has more numbers than the example-learner because the law is learned in 20 short time windows of 1,186 numbers each.

**Success test:** at 15 seconds the model says −0.1173 m and the answer sheet says −0.1163 m, a difference of 0.0010 m, inside the 2 cm I allowed. It passed.

**Outside the range of the examples:** with examples only in the first 18 seconds, the model that learns from the law still had an error of 0.0058, and the example-learner's was 3.97.

**Third racer, a language model (llama3.2:1b, about 1.3 GB, run in Ollama):** asked my success-test question three times, it answered 403.09, 0.0284 and 1.875 m (the answer sheet says −0.1163 m). The biggest error was about 403 m, and the answers took 39, 58 and 62 seconds (average 52.96 s). Its working did not follow my equation.

**Answer to my question:** [TO CONFIRM, MY WORDING: With no measured data, a model that learned only the damped oscillator reproduced what the law says to within 0.0058 at its worst over 30 seconds and within 0.001 m (1 mm) at the 15 second check, against 1.55 for the best example-learner, though it shows what the law predicts and not what a real swing does.]

**Smallest model that passes my success test:** [TO UPDATE after my lecturer replies about the check time. At the moment a width of 16 (6,760 numbers) passes and a width of 8 (2,120 numbers) does not. The smaller number of bits reported by the tool is not reliable, because my check time falls exactly on the edge between two windows.]

## Checks

| Check | Result |
|---|---|
| New points | Biggest error 0.0114 at the checking points, 0.0114 at 1,000 new points |
| Must always be true | Holds at 100.0% of 2,000 moments (the swing never goes further than the 1 m it was pulled back) |
| 20% wrong-law test (c changed by 20%) | The position at 15 seconds moves by 0.00402, but the height of the swings at 15 seconds falls from about 0.74 m to 0.70 m (my lecturer's figures: about 4 cm, twice my 2 cm tolerance). The model's own score did not warn us |

**What the law leaves out:** air drag that changes with speed, friction in the chain joints, the rider moving, and swings above small angles (1 m on a 2.5 m chain is about 24 degrees).

## Limits

- **The law is a simplification.** It treats the swing as a spring, which is only accurate for small angles. At 1 m on a 2.5 m chain the swing is at about 24 degrees. It also leaves out the things listed above.
- **The numbers are assumptions.** The mass, the damping and the chain length are my own choices. The model follows whatever law it is given. When I changed c by 20%, the position at 15 seconds moved by only 0.004 m, but that is because the swing is passing close to the middle then. The height of the swings changed by about 4 cm, and the model's own score (its loss) did not change enough to warn me.
- **No real swing was measured.** The answer sheet is the law's own solution, so the model has been checked against the law, not against a real swing.
- **The new-points error is partly the answer sheet.** The answer sheet has 300 points joined by straight lines, so a point between them is read along a straight line, which adds to the error. The model's own error at the points themselves is the 0.0058 above.
- **The success test is one point, and a gentle one.** It checks the position at 15 seconds only, when the swing is near the middle and moving fastest, so it is strict about timing but hardly sees the height of the swing. My model learns the law in 20 windows, each starting from where the previous one ended, so a small error early on is carried forward.
- **Only 0 to 30 seconds was tested.** Nothing is claimed beyond that.
- **The race is not equal in size.** My model has 23,720 numbers and the example-learner has 1,186.

## How I used AI tools

See [AI_USE_LOG.md](AI_USE_LOG.md).
