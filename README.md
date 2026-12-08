# Context-Aware Classification of Indicators of Compromise in Threat Reports

Course project for **Deep Learning in Cybersecurity**


## Team

- Student 1: Sardarbek Abdurasulov
- Student 2: Nazar Tleubayev

## Problem

Regex tools extract IPs, domains, URLs and hashes from threat reports, but not all of them are indicators of compromise (IoC). Some are benign mentions. We classify each one as **IoC** or **benign** using its surrounding text.

## Research question

Does a context-aware neural model outperform regex rules and TF-IDF on reports from unseen vendors or later dates?

## Data

|Source|Use|Labels|
|---|---|---|
|[ORKL](https://orkl.eu) (~500 reports planned)|train, validation, own test|weak rules + manual|
|[PRISM](https://github.com/EvanFr/LANCE) (50 reports)|final external test only|manual, by its authors|

Rules:

- Split by report, never by sentence.
- Exclude PRISM reports from train, validation and own test.
- Do not give the model the clue used to create a weak label.

## Models

- Baselines: regex rules, TF-IDF + logistic regression
- Neural: CNN, compact Transformer

## Evaluation

- PR-AUC, F1, precision, recall, false positive rate, computational cost
- At least 3 random seeds
- Ablation: without context / with masked indicator
- Distribution shift: unseen vendors or later dates
- Error analysis

## Plan

- [ ] Get topic approval
- [ ] Get consent for overlap with the diploma project
- [ ] Check PRISM format
- [ ] Download a sample of 20 ORKL reports
- [ ] Extract indicators with context
- [ ] Trial labeling of 100 examples
- [ ] Build dataset and dataset card
- [ ] Train baselines
- [ ] Train neural models
- [ ] Ablation and distribution shift tests
- [ ] Report, model card, slides

## Results

To be added.

