# OmniRAS

**Standardizing Foundation Model Training and Evaluation in Robot-Assisted Surgery**

Leonardo Borgioli\*, Neil Getty\*, Wenli Xiu, Jessica Cassiani, Alvaro Ducas,
Carlos Agustin Orda, Hira Waris, Fangfang Xia, Rick Stevens,
Pier Cristoforo Giulianotti, Miloš Žefran

<sub>\*Equal contribution. University of Illinois Chicago · Argonne National Laboratory ·
Affiliated Hospital of Qingdao University</sub>

📄 [arXiv:2608.31048](https://arxiv.org/abs/2608.31048)

[![Project page](docs/static/badges/project-page.svg)](https://go.uic.edu/omniras)
[![Hugging Face checkpoints](docs/static/badges/checkpoints.svg)][hf-models]
[![Hugging Face datasets](docs/static/badges/datasets.svg)][hf-datasets]

The **[OmniRAS ViT-L (300M) checkpoint][hf-vit-l]**, distilled from OmniRAS-2B, is now available on Hugging Face.

[![OmniRAS model card: pretraining corpus, encoder family, and downstream benchmarks](docs/static/images/omniras_overview.png)](docs/static/figures/2026-12-18/figure1_modelcard_new.pdf)

---

## What this is

OmniRAS is a family of **300M, 1B and 2B V-JEPA-2.1 encoders** for robot-assisted surgery.
We continued pretraining the 1B and 2B models on surgical video and distilled the 2B model into
a 300M-parameter ViT-L. The release includes benchmarks and evaluation protocols.

Three contributions:

1. **Two densely annotated robotic-cholecystectomy datasets** — OmniRAS-PR (phase recognition)
   and a multi-label YT-Chole tool–verb–target task, the first triplet-style annotation defined
   on robotic cholecystectomy — with splits, probe protocols, and an inter-rater study validating
   the shared phase ontology.
2. **A documented pretraining campaign** at up to 256 compute nodes with global batch 6,144 over
   ~2,650 hours of surgical video (51% robotic), with compute and data-composition
   analysis.
3. **A uniform evaluation across six tasks** — triplet, phase, and step recognition, action
   segmentation, and detection — against raw V-JEPA-2.1 and specialized surgical models, under
   frozen-encoder and partial fine-tuning regimes. The main comparison covers 13 encoders,
   six tasks and three seeds for a total of 468 runs.

[Model card (PDF)](docs/static/figures/2026-12-18/figure1_modelcard_new.pdf) ·
[Project video](https://go.uic.edu/omniras#video)

## Results

We fine-tuned the last four blocks (FT4) of OmniRAS 2B and the original Meta V-JEPA-2.1
2B on each task. Scores show mean ± std across three seeds on a 0–100 scale.
Δ is the difference in percentage points.

| Benchmark | Metric | OmniRAS 2B | Meta 2B | Δ |
|---|---|---:|---:|---:|
| SAR-RARP50 | Segmental F₁@10 | **88.76 ± 0.44** | 86.82 ± 0.23 | +1.94 |
| GraSP Phases | Phase mAP | **81.17 ± 0.79** | 75.66 ± 1.83 | +5.51 |
| GraSP Steps | Step mAP | **56.16 ± 1.37** | 52.21 ± 0.71 | +3.95 |
| SARAS-ESAD | Mean AP | **20.35 ± 1.32** | 19.35 ± 3.34 | +1.00 |
| OmniRAS-PR | Phase macro-F₁ | **59.92 ± 2.93** | 55.46 ± 2.41 | +4.46 |
| YT-Chole Triplets | Bound IVT mAP | **28.70 ± 0.89** | 27.49 ± 0.37 | +1.21 |

[Explore all 13 encoders and the additional linear and FT8 probes](https://borgioli.github.io/omniras/#results).

**Specialization has a cost.** With Kinetics-400 rehearsal, OmniRAS reaches 53.82 top-1 / 44.70
macro-F₁ on Something-Something-v2 against 60.27 / 52.58 for the raw Meta 2B initialization.

## Datasets

### OmniRAS-PR — phase recognition

| | |
|---|---|
| Recordings | 51 recordings grouped into 41 private procedures and 9 public reels |
| Annotated video | ~11.1 h |
| Classes | 11 procedural phases |
| Train / validation / test | 11,308 / 2,831 / 2,845 windows |
| Primary metric | Phase macro-F₁ |

### YT-Chole Triplets — multi-label ⟨tool, verb, target⟩

| | |
|---|---|
| Reels | 9 public reels from 10 source batches |
| Video | 6.41 h source, 5.92 h exported |
| Classes | 5 tools · 6 verbs · 12 targets |
| Train / validation / test | 2,992 / 1,110 / 1,131 clips |
| Primary metric | Bound IVT mAP |

Each triplet links a tool to its verb and target, including when several actions occur together.

### Ontology validation

A 10% sample was independently re-annotated for phase by two raters. Mean pairwise Cohen's κ over
all eleven classes is **0.664** at zero boundary tolerance, rising to 0.741 at ±2 s and **0.807** at
±4 s. 82.1% of the residual disagreement involves the five-phase Calot's-triangle cluster, whose
sub-activities are performed concurrently rather than in sequence; pooling it raises the mean to
0.833. The coarser seven-class view is released alongside the full ontology.

For triplets at ±1 s tolerance, Krippendorff's α reaches 0.917 (instrument), 0.666 (verb),
0.693 (target), 0.722 (complete triplet).

## Pretraining

The 36.86 million-sample run produced the OmniRAS 2B checkpoint used across all six tasks.
At the final checkpoint, frozen validation probes reached **74.88 ± 0.88** GraSP phase mAP
and **31.82 ± 0.34** YT-Chole bound IVT mAP across three seeds.

[View all six validation checkpoints and the original development curves](https://borgioli.github.io/omniras/#pretraining).

**Three lessons carried out of the campaign:**

- **L1** — Use complementary probes throughout production training. Pick probes with different
  temporal and semantic requirements in advance; evaluate at fixed checkpoints.
- **L2** — Allocate budget to long runs before allocating it to variants. Clear gains emerged only
  beyond inexpensive screening budgets; a null result at small scale is weak evidence.
- **L3** — Lock reproducibility conventions and diagnostic probes before launch. Checkpoint indexing,
  epoch definitions, data manifests, and probe locations are hard to reconstruct afterwards.

## Inference code

Code, configurations, class mappings, and usage instructions are available in
[`inference/`](https://huggingface.co/BorgioliSITL/OmniRAS/blob/main/inference/README.md) for **OmniRAS-PR phase recognition**,
[**YT-Chole Triplets**](https://huggingface.co/BorgioliSITL/OmniRAS/blob/main/inference/TRIPLETS.md), [**GraSP phase and step**](https://huggingface.co/BorgioliSITL/OmniRAS/blob/main/inference/GRASP.md),
and [**SAR-RARP50 actions**](https://huggingface.co/BorgioliSITL/OmniRAS/blob/main/inference/SAR.md). Follow the task instructions for
checkpoint placement, dataset extraction, and running predictions.

## Release status

| Artifact | Status |
|---|---|
| arXiv preprint | ✅ [arXiv:2608.31048](https://arxiv.org/abs/2608.31048) |
| Journal version | ⏳ Submitted to Medical Image Analysis (MedIA) |
| OmniRAS checkpoints ([300M ViT-L][hf-vit-l], 1B, 2B) | [Request access on Hugging Face][hf-models] |
| OmniRAS-PR | [Request access on Hugging Face][hf-datasets] |
| YT-Chole Triplets | [Request access on Hugging Face][hf-datasets] |
| Inference code, configs, and class mappings | [Available with model access][hf-inference] |

[hf-models]: https://huggingface.co/BorgioliSITL/OmniRAS
[hf-vit-l]: https://huggingface.co/BorgioliSITL/OmniRAS/tree/main/frozen_backbone_300M
[hf-datasets]: https://huggingface.co/datasets/BorgioliSITL/OmniRAS
[hf-inference]: https://huggingface.co/BorgioliSITL/OmniRAS/tree/main/inference

Request access on the corresponding Hugging Face [model][hf-models] or
[dataset][hf-datasets] page. Requests are reviewed manually for each repository.

We are keeping the [Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfXCTF9ISdQ3a_I87wYowRh-0QNLWzCC3ZqQ7wpqbnlgZMN0A/viewform)
available during the transition from Box to Hugging Face. **Box files will no longer
be updated.** Please use Hugging Face for the latest checkpoints and datasets.

## Project page

Live at **<https://go.uic.edu/omniras>**, served by GitHub Pages from `docs/` on `main`.

## License

Copyright (c) 2026 the OmniRAS authors.

The original content of this repository is licensed under
[Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](LICENSE).
Sharing and adaptation, including for noncommercial research, are permitted with
attribution. Commercial use requires separate permission from the rights holders.

The [model release][hf-models] and [dataset release][hf-datasets] also use
CC BY-NC 4.0 for OmniRAS-owned materials. Third-party code, models, and source
footage retain their respective licenses and terms; see each release's license
section for its scope.

## Citation

```bibtex
@article{borgioli2026omniras,
  title   = {OmniRAS: Standardizing Foundation Model Training and
             Evaluation in Robot-Assisted Surgery},
  author  = {Borgioli, Leonardo and Getty, Neil and Xiu, Wenli and
             Cassiani, Jessica and Ducas, Alvaro and Orda, Carlos Agustin and
             Waris, Hira and Xia, Fangfang and Stevens, Rick and
             Giulianotti, Pier Cristoforo and {\v{Z}}efran, Milo{\v{s}}},
  year    = {2026}
}
```

## Acknowledgment

This research used resources of the Argonne Leadership Computing Facility, a U.S. Department of
Energy (DOE) Office of Science user facility at Argonne National Laboratory, operated under
Contract No. DE-AC02-06CH11357. Argonne National Laboratory's contribution is based upon work
supported by Laboratory Directed Research and Development (LDRD) funding from Argonne National
Laboratory, provided by the Director, Office of Science, of the U.S. Department of Energy under
Contract No. DE-AC02-06CH11357, through the Convergence Intelligence Seed Funding Program at the
George Crabtree Institute for Discovery (Project No. 2026-0568).
