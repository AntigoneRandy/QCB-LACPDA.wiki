# Paper Updates

**Purifying Quantization-conditioned Backdoors via Layer-wise Activation Correction with Distribution Approximation**  
*ICML 2024 · PMLR 235: 27439–27456*

*Updated December 2026*

Following a self-review of the published paper, we have prepared an [updated version of the paper](https://raw.githubusercontent.com/wiki/AntigoneRandy/QCB-LACPDA/paper/LAC-ICML2024-revised.pdf) to correct a figure assembly error, several derived metric entries, and minor textual details. All reported BA and ASR results of our method remain unchanged, and the main conclusions of the paper are unaffected.

### 1. Figure 4(b) (t-SNE Visualization)

Figure 4 was composed using a powerpoint template containing placeholder subfigures from an earlier layout. During assembly, the two t-SNE panels in Figure 4(b) were inadvertently left unreplaced. We have re-run the experiment under the paper's setting (PQBackdoor, CIFAR-10, ResNet-18) and replaced them with the resulting t-SNE visualizations. Consistent with the discussion in the text, poisoned samples form a separate cluster without defense and disperse into their true classes after applying our defense.

### 2. DER Values (Tables 2 and 6)

DER is a derived metric computed directly from BA and ASR. We corrected some arithmetic errors in the DER entries of Table 6 and one formatting error in Table 2 (FT-SAM, Tiny-ImageNet, 4-bit PQBackdoor: 0.50 → 50.00). All updated DER values were recomputed directly from the BA and ASR reported in the same tables, which remain unchanged, and the conclusions of Section 5.4 are unaffected.

### 3. Clarifications and Minor Edits

We added several clarifications for completeness and reproducibility: noting in Section 5.1 that the attacked models and baseline results (except FT-SAM) are shared with our prior work [1], correcting experimental details (VGG-16 in Section 5/Table 3 and 400 first-stage epochs on Tiny-ImageNet in Appendix B), and stating the assumptions in Theorem 4.1 explicitly. We also refined phrasing in Section 5.2 and fixed minor typos, notation, and formatting throughout the paper.

---

We apologize for any inconvenience or confusion these errors may have caused. For questions, please contact the corresponding authors.

[1] *Nearest is Not Dearest: Towards Practical Defense against Quantization-conditioned Backdoor Attacks.* In CVPR, 2024.

LACPDA Authors
