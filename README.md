# Reliable Regions, Uncertain Boundaries

**A Confidence Audit for Fine-Grained Image Forgery Localization**

Wenchang Lou · Student ID: 2026111200

ARIS-assisted course research on pixel-level tampering localization, confidence, boundary coverage, and evidence-bounded forensic reporting.

## Submission files

- **[English paper PDF — 11 pages](paper.pdf)**: CVPR 2026 format, including experimental tables and supplementary aggregate results.
- **[Complete source code and results](forensics-study-source-and-results.zip)**: 75 files, preserving the executable directory structure, LaTeX source, full numerical records, data splits, provenance and verification scripts.
- [All 90 split/condition/method summaries](summary.csv)
- [Selective reporting summaries](selective_summary.csv)
- [Local validation record](validation.json)

**To run the project, download and extract the source archive, then open `forensics-study/README.md` and follow its reproduction commands.** The archive contains `infer.py`, `evaluate.py`, `report.py`, `validate.py`, `setup_data.py`, `results/`, `paper/`, and the required upstream inference source. Extract it before running: the files shown at this repository's top level are submission previews.

## Actual experiments

The official frozen TruFor model was evaluated on 512 CocoGlide genuine/edited/mask triplets, under native, JPEG90 and JPEG70 conditions: **3,072 GPU forward passes**. A primary 128-source calibration / 384-source test split and four additional source-level splits compare six segmentation recipes and confidence/margin/random selective rankings.

The local audit reconstructed **34,560 localization records**, **34,560 genuine-image false-positive-area records**, and checked **13,824 selective-reporting records**. The full numerical evidence is in the archive, not only the summaries displayed here.

## Findings and scope

- On the native primary split, threshold selection improved edited-image F1 from 36.38% to 57.31%, while genuine-image false-positive area rose from 2.39% to 13.05%.
- At 75% pixel coverage, learned confidence had selected-pixel error 14.80%, versus 13.67% for localization margin; correctly retained foreground recall was 6.50% versus 10.13%.
- Coverage, accuracy, and completeness must be reported together. Retaining more reference-boundary pixels does not mean classifying them correctly.

This is a single-checkpoint, 256x256 generative-edit benchmark audit. It introduces no new backbone or trained multimodal reasoning model. The structured evidence reports describe model-derived region, extent and uncertainty, and explicitly withhold claims about editing intent, tools or semantic object attribution.

## Provenance and research integrity

Upstream model, checkpoint and benchmark: [TruFor](https://github.com/grip-unina/TruFor). Workflow: [ARIS](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep). The official CVPR 2026 style is retained in the source archive. Upstream code copyright notices and dataset license metadata are preserved.

Dataset photos, pretrained weights and large raw inference caches are not uploaded. Verified official-download and reproduction scripts are supplied. Respect upstream nonprofit/research-use conditions and individual image licenses.

AI assisted design, implementation, analysis and writing. An authorized text-only design critique occurred during preparation; subsequent checks were local. No final independent scientific review or ARIS acceptance verdict is claimed.
