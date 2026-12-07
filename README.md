# When Does a 3D Generation Comparison Count?
### Classifying Model Comparisons over a Family of Evaluation Protocols

**Pengtao Huang** — Xiamen University

📄 [Paper (PDF)](paper.pdf) · Preprint, December 2026

## Abstract
When one image-to-3D model beats another by a few percent in Chamfer distance or F-score, is that comparison supported, practically negligible, or unresolved? Evaluation protocols differ in normalization, alignment, sampling and thresholds: in a census of 30 open-source projects, only 2 release code that recomputes their reported geometric numbers, and 70% of relevant evaluation choices are incompletely documented or contradictory. We introduce a pre-registered procedure that classifies the evidence for every model pair, per metric, within a declared family of comparable protocols and practical margins (robust ordering, practical equivalence, excluded advantage, supported reversal, or unresolved), using simultaneous intervals and replication across generation seeds. On 200 Google Scanned Objects and five generators, both seed analyses supported 1 robust ordering and 3 excluded advantages under Chamfer distance and 2 excluded advantages under F-score. No reversal was supported within the headline family, which at this sample size is not evidence that none exists. Most other pairs stayed unresolved; post hoc, interval width alone blocked the nearest conclusion in 8 of 10 Chamfer and 13 of 15 F-score cases. Which conclusions are reachable depends on the declared family: in a family widened, on 32 objects, to protocols that skip normalization or alignment, every supported reversal had one direction witnessed only by protocols without scale normalization. Published directions for three claim groups held in both seed analyses for only 1 of 19 distinct tests, and no primary resolution carried over to 97 OmniObject3D scans. The harness and a one-line evaluation signature will be released.

## Code and data
The evaluation harness, analysis scripts, per-object scores and census data will be released in this repository.

## Citation
```bibtex
@misc{huang2026when,
  title  = {When Does a 3D Generation Comparison Count? Classifying Model Comparisons over a Family of Evaluation Protocols},
  author = {Huang, Pengtao},
  year   = {2026},
  note   = {Preprint},
  url    = {https://github.com/huangpengtao00-dotcom/when-does-3d-comparison-count}
}
```
