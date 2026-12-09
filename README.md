Hey, worth a look: DualSigVL (Huang, Jiang, Xie, JKSU-CIS 2026). https://doi.org/10.1007/s44443-026-01106-6

It treats offline signature verification as a visual question: two signature images plus a prompt go into Qwen3-VL, and the model answers "Genuine" or "Forged".

Key ideas:
- Two LoRA experts share one frozen Qwen3-VL. One sees the raw images; the other sees HOG/SIFT/FAST/Canny feature maps.
- Confidence trick: instead of reading the model's text answer, they peek at its first-token scores for "same" vs "different" and turn those into a 0–1 confidence. Needs open weights, so you can't do it with closed APIs.
- DECA-MoE fusion: each expert's confidence gets rescaled first, then a small network decides per signature pair how much to trust each expert, and a second network adds a small correction on top.
Reported accuracy: 100% CEDAR, 98.3% BHSig-B, 98.7% BHSig-H, 96.4% ChiSig. Read these with caution: the test sets are small (CEDAR ≈ 130–145 pairs), they use one fixed split, and most baseline numbers are copied from other papers' protocols.

Code is MIT-licensed: https://github.com/BEFINE-code/DualsigVL. No trained weights are released, so you'd have to train your own.
