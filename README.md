<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/media/banner-light.svg">
    <img alt="Telugu Style Recovery. Sorting Telugu text into nine styles with multilingual transformers." src="docs/media/banner-light.svg" width="880">
  </picture>
</p>

<p align="center">
  <strong>Still Loading@DravidianLangTech 2026: Telugu Prompt-Style Recovery using Multilingual Transformers</strong><br>
  Samonwita Sarker, Isnat Mehrin Sami, Priyontee Mojumder, Arpita Mallik and Hasan Murad<br>
  Department of Computer Science and Engineering, Chittagong University of Engineering &amp; Technology (CUET)
</p>

<p align="center">
  <a href="Still_Loading_Telugu_Prompt_Style_Recovery_using_Multilingual_Transformers__Revised.pdf"><strong>Read the paper (PDF, 5 pages)</strong></a> ·
  <a href="Still_Loading_Telugu_Prompt_Style_Recovery_using_Multilingual_Transformers__Copy_%20(2).zip">LaTeX source</a> ·
  <a href="https://github.com/Priyontee1713/Still-Loading-Prompt-Recovery-for-LLM-in-Telugu">Code</a>
</p>

<p align="center">
  <img alt="Shared task: DravidianLangTech at ACL 2026" src="https://img.shields.io/badge/shared%20task-DravidianLangTech%20%40%20ACL%202026-15181c?style=flat-square">
  <img alt="Leaderboard: 7th place" src="https://img.shields.io/badge/leaderboard-7th-7c3aed?style=flat-square">
  <img alt="Template: ACL LaTeX" src="https://img.shields.io/badge/template-ACL%20LaTeX-15181c?style=flat-square">
</p>

This repository holds the paper and its LaTeX source. The training code is in a [separate repository](https://github.com/Priyontee1713/Still-Loading-Prompt-Recovery-for-LLM-in-Telugu).

## The task

Each example is a Telugu transcript passage and a rewritten version of it. The task is to say which of nine styles the rewrite was aimed at: Formal, Informal, Optimistic, Pessimistic, Humorous, Serious, Inspiring, Authoritative or Persuasive. The data has 3,000 training, 300 development and 301 test examples, with roughly equal numbers of each style.

## Our approach

- **Turbo Sandwich input.** Instead of feeding the whole rewrite to the model, a word-level diff (Python's `difflib`) finds what was added or changed, and the input becomes `Delta: {added text} | Context: {surrounding text}`. This points the encoder at the edits that carry the style.
- **Focal loss** with γ = 3 and square-root-dampened class weights, so training concentrates on the pairs the model confuses.
- **MuRIL** (`google/muril-base-cased`) as the submitted model, fine-tuned for 15 epochs. The paper also compares XLM-RoBERTa, mBERT, IndicBERTv2 and DistilBERT.

<p align="center">
  <img alt="The pipelines compared: the dataset is split, then MuRIL gets Turbo Sandwich input with focal loss; XLM-R and mBERT get two-column input with cross-entropy and label smoothing and their logits are averaged; IndicBERTv2 gets direct input with standard cross-entropy." src="docs/media/turbo-sandwich.webp" width="880">
</p>

## Results

Our MuRIL submission placed **7th** on the official leaderboard with a macro-F1 of 0.1703. After the test labels were released, we evaluated more models on the same test set:

| Model | Accuracy | Macro-F1 |
|---|---|---|
| IndicBERTv2 | 0.310 | **0.300** |
| mBERT | 0.242 | 0.249 |
| MuRIL (after small changes to the diff thresholds) | 0.209 | 0.207 |
| MuRIL (as submitted) | 0.176 | 0.170 |
| DistilBERT | 0.130 | 0.129 |

IndicBERTv2 would have been the better submission.

On the development set, both ideas helped MuRIL, and together they helped most:

| Input | Loss | Dev macro-F1 |
|---|---|---|
| Original and rewrite joined with `[SEP]` | Cross-entropy | 0.142 |
| Original and rewrite joined with `[SEP]` | Focal loss | 0.159 |
| Turbo Sandwich | Cross-entropy | 0.167 |
| Turbo Sandwich | Focal loss | 0.189 |

<p align="center">
  <img alt="Confusion matrix for MuRIL on the test set. Inspiring and Optimistic are predicted most often for each other, and Authoritative is predicted as Formal more often than as Authoritative." src="docs/media/confusion-matrix.webp" width="560">
</p>

Styles that use the same words are the hardest to tell apart. Authoritative and Formal both use polite imperative verb forms in Telugu, and Serious and Pessimistic both use low-valence vocabulary.

## Files

| File | Contents |
|---|---|
| `…__Revised.pdf` | The revised paper |
| `…__Copy_ (2).zip` | The LaTeX source in the ACL template (`latex/acl_latex.tex`), with the bibliography and figures |
