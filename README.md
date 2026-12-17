# Adversarial transfer on CIFAR-10

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22737839.svg)](https://doi.org/10.5281/zenodo.22737839)

The preprint *Conditioning and Directionality in Adversarial Transfer on CIFAR-10* is on [ResearchGate](https://www.researchgate.net/publication/389746996_Conditioning_and_Directionality_in_Adversarial_Transfer_on_CIFAR-10), with its code and manuscript archived as release [v1.0.3](https://doi.org/10.5281/zenodo.22825172). The manuscript in `paper/` is a later working revision, *What transfer rates do not tell you: conditioning practice in adversarial transfer evaluation*.

**Status: working survey revision. The first-pass evidence audit of all 80 papers is complete and frozen, but it is non-blind; a valid blind reliability assessment is still outstanding. The historical CIFAR-10 records are retained.**

The earlier code evaluated ImageNet classifiers against CIFAR-10 labels and called unconditional target error a transfer success rate. Those results do not establish adversarial transfer. The previous claims of approximately 90% clean accuracy and near-100% transfer are not supported by the released artifacts. See [the audit](docs/AUDIT.md).

- [Revised paper (PDF)](paper/main.pdf)
- [Complete editable LaTeX manuscript](paper/main.tex)
- [Experiment and submission requirements](docs/EXPERIMENTS.md)
- [Validation record](docs/VALIDATION.md)
- [Archived release and reproducibility snapshot](https://doi.org/10.5281/zenodo.22737839)

## Repository layout

| Path | Contents |
|---|---|
| `transferlab/` | Installable Python package: CIFAR-10 training, attacks, evaluation, metrics and reports |
| `tests/` | Package tests (run in CI) |
| `scripts/` | Release-archive builder; `legacy/` holds compatibility wrappers for the original script names |
| `results/` | Aggregate outputs: `study/` (tables and figures used by the paper) and `pilot/` (execution-pilot record) |
| `survey/` | 80-paper survey: corpus, coding scheme, frozen evidence reviews, bounds, blind-recode packet and reruns of released code. See [its README](survey/README.md) |
| `paper/` | Manuscript sources and PDFs (`tmlr/` for the TMLR submission); `archive/original/` holds the superseded original paper |
| `docs/` | Audit, experiment, validation, running and submission notes, plus [remaining work](docs/REMAINING_WORK.md) |

## What changed

The code trains ten-class CIFAR-10 models, selects checkpoints on a held-out validation split, and places normalization inside each differentiable model. Attacks operate on raw pixels in `[0,1]`. FGSM, PGD, identity, and random-noise controls share the same evaluation pipeline. Each source attack is reused across every target. Outputs include checkpoint hashes, test indices, actual predictions, norm checks, denominators, and Wilson intervals. The revised manuscript reports the completed three-seed, full-test $L_\infty$ study; the [small real-data pilot](docs/PILOT.md) remains execution validation only.

The repository contains a frozen 80-paper corpus and a frozen, non-blind first-pass
evidence review of all 80 papers. The historical 20% recode was generated from the
same judgments as the first pass and cannot support kappa; its reliability claim is
withdrawn, and an independent blind recode is outstanding. Released code from eight
papers (ranks 10, 13, 20, 23, 44, 47, 57, 67) has been rerun for selected configurations, with manifests and per-run READMEs;
these are not full-paper replications. Rounding-aware bounds now cover three papers,
which is not a corpus-wide distribution. See [audit progress](survey/evidence_audit/README.md),
[recomputation scope](survey/recomputation/PROVENANCE.md) and
[remaining work](docs/REMAINING_WORK.md).

## Install

Python 3.10–3.12 is required by this pinned environment. Python 3.11 is used in CI. On Windows, use `py -3.12 -m venv .venv` if the default Python is newer.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test]'
python -m pytest -q
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1`. For CPU-only use, install the pinned CPU wheels before installing the project:

```bash
python -m pip install torch==2.6.0 torchvision==0.21.0 --index-url https://download.pytorch.org/whl/cpu
python -m pip install -e '.[test]'
```

For a CUDA machine, install a compatible build of the same PyTorch/torchvision versions. Full multi-seed training and iterative attacks are substantial compute workloads. The completed study used PyTorch 2.6.0+cu124 on an NVIDIA RTX 4070.

## Train

### Run a small execution pilot first

After installation, run:

```bash
python -m transferlab.pilot --output runs/pilot-01
```

This trains all three architectures for two epochs on 2,048 training images, selects checkpoints on 512 validation images, and evaluates 256 test images with clean/noise/FGSM/short PGD controls. It also runs a 32-image zero-budget check and an eight-image, five-step CW wiring check. Reduced subsets preserve the fixed split boundary. These deliberately undertrained checkpoints and weak attacks are **not final empirical evidence**. Each stage writes a log and timing to the output directory; choose a new directory for another run. Add `--device cpu` when CUDA is unavailable.

See [the run guide](docs/RUNNING.md) for Windows setup, measured timings, and the distinction between the pilot and full study, and [the submission critique](docs/SUBMISSION_REVIEW.md) for remaining work.

### Full training

This complete command sequence trains one checkpoint per architecture. It downloads CIFAR-10, uses 45,000 training examples and 5,000 validation examples, and never selects a checkpoint on test performance.

```bash
python -m transferlab.train --architecture resnet18 --seed 0 --output checkpoints/resnet18-0
python -m transferlab.train --architecture vgg16 --seed 0 --output checkpoints/vgg16-0
python -m transferlab.train --architecture mobilenet_v2 --seed 0 --output checkpoints/mobilenet_v2-0
```

Repeat with seeds 1 and 2 for the planned multi-seed study. Output directories must be new, preventing accidental overwrite of existing runs. Training defaults to 200 epochs. A shorter run can test execution but must not be presented as a final benchmark.

## Evaluate and make a table

```bash
python -m transferlab.evaluate --checkpoints checkpoints/resnet18-0/best.pt checkpoints/vgg16-0/best.pt checkpoints/mobilenet_v2-0/best.pt --attacks clean noise fgsm pgd --samples 10000 --seed 0 --epsilon 0.03137254901960784 --steps 40 --step-size 0.00784313725490196 --restarts 5 --output runs/linf-seed0
python -m transferlab.report runs/linf-seed0
python -m transferlab.figure runs/linf-seed0/example.pt --output runs/linf-seed0/example.png
```

For a pilot, use `--samples 1000` and a different output directory. Pilot results are not full-test results. For a zero-budget control, use `--epsilon 0 --attacks clean fgsm pgd`. The paper's completed empirical scope is $L_\infty$; an $L_2$ attack requires a separate protocol and must not be mixed into these tables.

## Aggregate the completed study

After placing the completed run directories under `runs`, verify every prediction checksum and generate the cross-seed publication tables:

```powershell
.\.venv\Scripts\python.exe -m transferlab.study_report --runs runs --output results\study --verify-predictions
```

This reads existing results only. It writes a Markdown summary, a JSON summary, exact seed-level counts, the source-conditioning decomposition, supplementary fixed-checkpoint Wilson intervals, and convergence comparisons under `results\study`. The paper's main cross-seed tables report means and seed ranges. An optional `--lr-matched-run <run-directory>` adds the matched-learning-rate sensitivity comparison.

Create the supplementary budget-sensitivity figure:

```powershell
.\.venv\Scripts\python.exe -m transferlab.study_figure results\study --output results\study\transfer_summary.pdf
```

## Metrics

| Output | Numerator | Denominator |
|---|---|---|
| Source ASR | Source attacked errors among source-clean-correct inputs | Source-clean-correct inputs |
| Pair transfer | Target attacked errors among jointly clean-correct inputs | Source and target jointly clean-correct inputs |
| Conditional transfer | Target attacked errors among jointly clean-correct inputs where the source attack succeeded | Jointly clean-correct inputs where the source attack succeeded |
| Adversarial accuracy | Correct target predictions on attacked inputs | All evaluated inputs |

Rates in JSON are fractions, while generated Markdown tables use percentages. Empty denominators produce JSON `null`, not zero. Diagonal rows are white-box controls. A diagonal conditional-transfer rate of one is a consequence of conditioning, not evidence of black-box transfer. Wilson intervals condition on fixed checkpoints and do not account for training-seed variability.

## Artifact outputs

Each evaluation produces `manifest.json`, `predictions.csv`, `summary.json`, and, when an actual attack is selected, `example.pt`. The report command verifies the prediction checksum, recomputes summary metrics from CSV, and writes `table.md` with counts and norm diagnostics. The manifest is marked complete only after evaluation finishes. Shortened training and subset evaluations are labeled as pilots. The figure command labels the actual source predictions and scales the perturbation explicitly; it does not assume the selected example is successful.

The legacy filenames now delegate to the corrected CLI. For example, `python scripts/legacy/FGSM_transfer.py --help` (with the package installed) describes required checkpoint arguments. Historical results and figures are preserved under `paper/archive/original/` and are not validation evidence.

## Build the paper

```bash
make -C paper
```

A standard LaTeX installation with `pdflatex` is required. The manuscript uses a generic two-column format. Choose a workshop and adapt its official template, anonymization rules, and page limit before submission.

## Licensing

Software source code is released under the MIT License. The manuscript, documentation, and original research artifacts are released under the Creative Commons Attribution 4.0 International License. CIFAR-10, third-party packages, and other externally supplied material retain their original terms. See [LICENSE](LICENSE).

## Citation

For the CIFAR-10 results, cite release `v1.0.3`. Zenodo archives it as *Denominator-Complete Adversarial Transfer Study* under version DOI [10.5281/zenodo.22825172](https://doi.org/10.5281/zenodo.22825172); its manuscript is the preprint *Conditioning and Directionality in Adversarial Transfer on CIFAR-10*. The 80-paper survey was released in `v1.1.0` and `v1.2.0`. The manuscript in `paper/` is a working revision that withdraws their kappa of 1.00 and still reports the `v1.2.0` survey counts, labeled provisional; it is not a new validated release and is not archived on Zenodo. Every archived release, so far `v1.0.0` to `v1.2.0`, is grouped under concept DOI [10.5281/zenodo.22737839](https://doi.org/10.5281/zenodo.22737839), which resolves to the latest archived release, currently `v1.2.0`. The per-example experiment records are deposited separately under concept DOI [10.5281/zenodo.22756878](https://doi.org/10.5281/zenodo.22756878). Machine-readable citation metadata is available in [CITATION.cff](CITATION.cff).

From `v1.0.3` on, each release names its own version in prose and cites the concept DOI, because Zenodo mints a release's version DOI only when it archives that release. An earlier release cited on purpose, such as `v1.0.3` above, is cited by its own version DOI.
