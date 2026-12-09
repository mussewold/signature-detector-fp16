Hey, worth a look: DualSigVL (Huang, Jiang, Xie, JKSU-CIS 2026). https://doi.org/10.1007/s44443-026-01106-6

It treats offline signature verification as a visual question: two signature images plus a prompt go into Qwen3-VL, and the model answers "Genuine" or "Forged".

Key ideas:
- Two LoRA experts share one frozen Qwen3-VL. One sees the raw images; the other sees HOG/SIFT/FAST/Canny feature maps.
- Confidence from the first-token logits: a softmax over the scores for the "same" and "different" tokens. This needs open weights; you can't do it through closed APIs.
- DECA-MoE fusion: each expert's scores get a learned temperature, then 8 hand-built features feed per-pair expert weights, plus a correction from a gating network (MLP).

Reported accuracy: 100% CEDAR, 98.3% BHSig-B, 98.7% BHSig-H, 96.4% ChiSig. Read these with caution: the test sets are small (CEDAR ≈ 130–145 pairs), they use one fixed split, and most baseline numbers are copied from other papers' protocols.

Code is MIT-licensed: https://github.com/BEFINE-code/DualsigVL. No trained weights are released, so you'd have to train your own.
