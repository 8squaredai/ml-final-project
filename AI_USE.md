# AI Use Record

Team: Ramin Reza Abri and Aileen Maren Ausprung. The only AI system used was
Claude (Anthropic), in the Claude Code desktop app. No other AI tool was used.

Each entry follows the course wording: "I acknowledge the use of [AI system]
to [specific purpose]. Prompts used: [list]. I used the output to
[retained/changed/rejected]..." with the checks and corrections made. We write
"we" because the record covers both team members. Under **Checks** we keep
apart what we checked ourselves and what Claude checked or ran for us.

## Entry 1: Feedback on our idea and matching it to course concepts

We acknowledge the use of Claude (Anthropic, used in the Claude Code desktop
app) to give feedback on our project plan after we moved away from the GLP-1
idea, and to check which course methods fit it.

Prompts used:

- "What do you think of our idea?", with our plan attached.
- For each course topic: which concept from the class slides fits this project
  and why (HomeValue regression and MAE, Week 4 validation and grouped
  cross-validation, Week 5 ridge, Week 6 trees, Weeks 7–8 boosting and model
  selection, Exercise 2 thresholds and capacity, fairness slices).

We used the output to strengthen the case for the methods we had picked from
the slides, and kept them as the plan for the project.

**Checks (ours):** we compared each suggestion with the matching course
presentation and kept only methods taught in class.

## Entry 2: The GLP-1 phase (before the pivot)

We acknowledge the use of Claude (Anthropic, used in the Claude Code desktop
app) to build our first project on GLP-1 trial results: a table of 39 trial
arms from a public trial summary file, a leave-one-trial-out baseline, first
models, a synthetic-patient generator and stress tests (30 November).

Prompts used (paraphrased): review our proposal against the brief; build the
trial table and the baseline; build the synthetic patients and the tests.

We **rejected** this line of work as the basis for the project: public data is
only available as trial averages, and synthetic patients generated from those
averages cannot credibly test a patient-level model; the patient-level model
also failed our 10% rule (+3.1%). Nothing from it is used here.

**Corrections along the way:** a first version stored verification notes
inside a generated table that a rebuild would have wiped (moved to a separate
file); `tabulate` was not installed (replaced by a small table writer, which we
still use); a first generator run crashed on a row-type bug (fixed); some
concerns about trial values came from the AI's memory and were marked
unverified.

## Entry 3: Writing and running the code and experiments

We acknowledge the use of Claude (Anthropic, used in the Claude Code desktop
app) to write and run the code for the data download, cleaning, the two
baselines, the cross-validation experiments, the one-time 2021–2023 test and
the demo, following our plan (10 December).

Prompts used (paraphrased):

- "Run the baseline first."
- "Now run the experiments": model families, extra intake questions, and
  race/ethnicity as an input.
- "Download the six NHANES files." We approved this after Claude listed each
  file, its source and its size.
- "Run the test" (the one-time 2021–2023 test).
- "Okay, we switch": move the demo to B1.
- "We never used .py files in class; we should commit notebooks", after which
  the scripts were converted into the four notebooks.

We reviewed the code and results at each stage before moving on. We
**changed** two things Claude had built: the
pipeline was first written as Python scripts with a `run_all.py` runner, which
we replaced by notebooks to match the course; and the demo was switched from the
selected linear model to B1 because our 10% rule recommended B1.

**Problems found and how they were handled:**

- **Missing weight-history questions.** Claude's check of the CDC codebooks
  found that `WHQ030`, `WHQ040` and `WHD140` do not exist in the 2021–2023 file
  (`WHQ_L`). That input set was made development-only and not selectable, so
  the test could still run with the same inputs in both rounds.
- **SAS near-zero values.** `pandas.read_sas` reads exact zeros in these SAS
  transport files as tiny numbers (5.4 × 10⁻⁷⁹). Claude's cleaning code turns
  any value below 10⁻¹⁰ back into 0. In the final review we counted where this
  happens: the income-to-poverty ratio (`INDFMPIR`; 142 people in 2017–2020,
  100 in 2021–2023), the exam weights (1,260 and 3,073, people without an exam)
  and age 0 (children, removed anyway). For our models the practical effect is
  small, but it keeps zero incomes exactly zero.
- **macOS certificate error.** The first download stopped with
  `CERTIFICATE_VERIFY_FAILED`, because the python.org Python for macOS has no
  CA certificates of its own. Claude used the `certifi` certificate bundle and
  kept HTTPS verification on instead of switching it off. `certifi` was missing
  from `requirements.txt` in our first submitted version; it is now pinned.
- **Demo loading bug.** The pickled model could not be loaded by the demo
  (saved under `__main__`). The demo now reads `results/recommended_model.json`,
  so no pickle is needed.
- **Reproducibility gaps in our first submitted version.** The rebuild
  command used `nbconvert`,
  and the demo form used `ipywidgets`, but neither (nor `ipykernel`) was in
  `requirements.txt`, and the PDF showed a different command
  (`python3 -m jupyter nbconvert`) than the README. Fixed and tested
  in a new, empty Python 3.9 environment (Entry 6).

**Checks (Claude, for us):** checked every variable and special code against
the CDC codebooks; stored SHA-256 fingerprints and re-checked them on a second
run; checked that measured BMI equals weight/height² within 0.05; ran the
whole pipeline on synthetic data before the real data was downloaded.

**Checks (ours):** we read the output tables of each stage before approving
the next one, and we checked simple base calculations by hand. We confirmed
that the 2021–2023 round was only evaluated after the model and selection rule
were fixed (see `notebooks/02_experiments_and_test.ipynb`).

## Entry 4: Report text and the PDF notebook

We acknowledge the use of Claude (Anthropic, used in the Claude Code desktop
app) to polish the report text we drafted, to point out points we had missed,
and to build the notebook that turns our text and the result tables into the
final PDF.

Prompts used:

- "Here is our draft of [section]: polish the wording and tell us which
  important points are missing."
- "Build the final package PDF from the result tables and figures, following
  the Blackboard brief."
- "Give me a Markdown file that I can edit, and you put that into the PDF."

We kept the polished wording after checking that it still said what we meant.
We **changed** the first report builder, which kept the text inside Python
code, into one that reads our text from a Markdown file we write in; Ramin
then edited
the interpretation paragraphs there. We added the extra points Claude suggested
only after checking each number against `results/tables/`.

**Checks and corrections:** Claude's own check found and fixed a summary
sentence that hid that the selected model was worse than B1 on the test. We
read the finished PDF section by section before approving it.

## Entry 5: Contribution statements and this record

We acknowledge the use of Claude (Anthropic, used in the Claude Code desktop
app) to turn our spoken summary of who did what into the contribution
statements and this AI-use record.

Prompts used: our summary of the project, from the GLP-1 idea to the final
model, and our corrections to the AI-use entries (for example, that we drafted
the report text first and Claude polished it).

We used the output after both of us read it and corrected the split of work.

## Entry 6: Final review and corrections (10–11 December)

We acknowledge the use of Claude (Anthropic, used in the Claude Code desktop
app) to review our package against the grading rubric, and then to carry out
and check the corrections we decided on.

Prompts used:

- "You are the professor grading the final project of students based on this
  rubric: [GRADING_RUBRIC.md]. Please provide a detailed review."
- Our list of 15 points to fix (dependencies, Git history, the wording of the
  10% rule, B1 error tables, statistical uncertainty, the cross-validation
  result, costs of wrong decisions, missing exam measurements, next steps, this
  record, contributions, code clean-up, PDF layout, final checks and the
  release), with the instructions to verify every claim against our results
  first, not to retune anything on the test data, and not to change our
  evaluation criteria.

**Work done with Claude on our instructions:** checked the numbers in our list
against our results before using them (83 and 3 people between the systems on the test; 4.6% and 6.9%
cross-validation gains over B1; 9.3% vs 23.4% missing exam measurements; the
verify band 0.34–0.66 equals a self-reported BMI of 28.3–30.1); added the B1
recommendation-category and largest-error tables, a paired cluster bootstrap
for B0 vs B1 and model vs B1 (with and without survey weights), the
missing-exam comparison, the demo's pregnancy and input-range checks with
boundary tests, pinned `nbconvert`, `ipykernel`, `ipywidgets` and `certifi`,
removed unused imports and the reference to a data card that never existed,
fixed the PDF layout, and drafted text for the report sections we asked for
("Why we still ran the final test", "Costs of wrong decisions", "Next steps"
and failure pattern 5).

**Our decisions in this review:** we chose which points to fix; we asked for the
original evidence of the 10% rule to be cited and the wording made accurate, so
it now cites our 11 November proposal (section 5) and our 3 December plan and
says "set in advance" instead of "pre-registered", because the rule was never
registered publicly; we ruled out
any change to the model, thresholds, selection rule or test numbers, so the
bootstrap is reporting only; and we decided what goes into the repository. The
old linear-model tables were kept unchanged and the B1 tables added as new
files, so all outputs of our first submitted version can be regenerated byte
for byte. A first automated notebook edit
changed the wrong cells (a heading had the same text as a code comment); it was
caught by checking the cell order, the notebook was restored from the
submitted version and the edit redone.

**Checks (Claude, for us):** re-ran all four notebooks; compared every result
table and figure with the submitted version (identical apart from the new
files and the added
fields in `selection.json` and `recommended_model.json`); installed only
`requirements.txt` into a new Python 3.9 environment and rebuilt the project
from a fresh clone; rendered and looked at every PDF page.
