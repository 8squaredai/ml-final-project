# Correcting Self-Reported BMI for Program Eligibility

Capstone project by **Ramin Reza Abri** and **Aileen Maren Ausprung** for
AI and Machine Learning S1 at IE NYC.

This research and education project uses public NHANES data to estimate
measured BMI from information available at intake. It compares that estimate
with a BMI eligibility line and sends uncertain cases to a real measurement.
It is not medical advice, does not prescribe treatment, and must never be used
to automatically reject a person.

## Project status and headline result

Complete pipeline, one-time later-round test done (2026-12-10). On 6,083
adults from NHANES 2021–2023, trusting self-reported BMI (B0) puts 8.66% of
people on the wrong side of BMI 30; adding the average reporting error (B1,
+0.81 BMI units) cuts this to 7.30%; the cross-validation-selected linear model
reached 7.35%. It missed the 10% improvement over B1 that we set in advance
(first in our 11 November proposal), so **the project recommends B1**, plus a
real measurement for the most uncertain applicants (measuring 10% leaves 3.65%
errors). In practice: add 0.81 to the self-reported BMI and measure everyone who
reports a BMI of 28.3–30.1. B1 beats B0 by more than chance (cluster-bootstrap
95% interval 0.9–1.8 percentage points); the model and B1 cannot be told apart.
Numbers come from `results/summary.json` and `results/tables/`.

Final version: tag `v1.0`.

## Repository map

```text
notebooks/01_data.ipynb                   download (SHA-256 checked), join, clean, cleaning log
notebooks/02_experiments_and_test.ipynb   baselines, experiments, selection, one-time 2021-23 test
notebooks/03_demo.ipynb                   intake demo (fixed examples, boundary checks, input form)
AI_USE.md                                 how we used AI and how we checked it
results/tables/, results/figures/         every reported number and chart
data/checksums.sha256                     fingerprints of the six NHANES files
data/raw/, data/processed/                downloaded and cleaned data (not committed)
```

The stakeholder, decision, data provenance and evaluation contract are written
out in sections 1–3 of the final PDF, which we submit on Blackboard.

## Environment setup

Use Python 3.9. From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install -r requirements.txt
```

## Data access

No account or registration is needed. Notebook 01 downloads six public-use
NHANES files (about 13.5 MB) from the CDC:

| Round | Files | Role |
|---|---|---|
| 2017–March 2020 | `P_DEMO`, `P_BMX`, `P_WHQ` | development (cross-validation) |
| Aug 2021–Aug 2023 | `DEMO_L`, `BMX_L`, `WHQ_L` | one-time final test |

URLs follow `https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/<2017|2021>/DataFiles/<FILE>.xpt`.
Every file is checked against `data/checksums.sha256`; the notebook stops if a
file differs. The download uses the `certifi` certificates from
`requirements.txt`, because the python.org Python for macOS has none of its own
(HTTPS verification stays on).

## Rebuild everything (one command)

```bash
python3 -m nbconvert --to notebook --execute --inplace notebooks/01_data.ipynb notebooks/02_experiments_and_test.ipynb notebooks/03_demo.ipynb
```

Or open the notebooks in Jupyter or Colab and run all cells of 01, 02 and 03
in order. Seeds are fixed (`SEED = 0`). On our laptop the full run took
under a minute after the download. Outputs: tables in `results/tables/`,
figures in `results/figures/`, `results/selection.json`, `results/summary.json`,
and `results/recommended_model.json`. Every number and chart in the final PDF
comes from these files.

## Demo

Open `notebooks/03_demo.ipynb` and run all cells. It shows fixed examples (the
fallback demo), runs boundary checks, and offers an input form for height,
weight, age, sex and pregnancy. People under 18, people who are or may be
pregnant, and heights or weights outside the NHANES answer ranges get a message
instead of an estimate. Output for everyone else: the
estimated measured BMI with an 80% range, the probability that measured BMI is
30 or more, and "meets the line", "below the line (offer a measurement)" or
"verify with a real measurement". Research and education only; adults 18+, not
pregnant, US population.

## Running in Google Colab

```python
!git clone https://github.com/8squaredai/ml-final-project project
%cd project
```

Then open and run the notebooks in order (the settings cell detects the
project folder).

## How the project developed

We developed the project locally and put it on GitHub once it was finished,
so the history starts with the finished package. It began as a GLP-1
weight-loss idea that we dropped because only trial averages are public (see
`AI_USE.md`, entry 2), and moved to NHANES, where both self-reported and
measured height and weight exist for the same people. We did not recreate or
backdate commits.

## Evaluation contract

- Development uses five grouped folds on the 2017–March 2020 round. The group
  is the survey cluster (`SDMVSTRA` together with `SDMVPSU`).
- The main metric is the share placed on the wrong side of BMI 30, split into
  wrongly excluded and wrongly included cases.
- Baseline B0 trusts self-reported BMI. Baseline B1 learns the average reporting
  error inside each training fold and applies it only to that fold's validation
  data.
- The August 2021–August 2023 round is a one-time final test. It must not be
  inspected while developing or choosing the model.
- Only variables known at intake may be model inputs. Measured exam variables
  are targets or evaluation fields only.

The full fixed contract is in section 3 of the final PDF.
