**Subject:** Signature verification with a vision-language model: reproduction results and request for feedback

Hi all,

Below is a short summary of an internal experiment on handwritten signature verification. We'd value your feedback, and support for taking it further.

## What we did

We reproduced a recent paper, *DualSigVL* (Huang, Jiang & Xie, JKSU-CIS 2026). It checks whether a questioned signature is genuine or forged by comparing it with a known genuine reference of the same writer, using a vision-language model (VLM).

**The paper's approach:**

1. **Verification as a question to the model.** The VLM is shown the signature pair and asked "Genuine or Forged?". The score comes from the model's confidence in the first token of its answer, so no separate classifier is needed.
2. **Two experts, each a LoRA adapter on the same frozen VLM:**
   - **E1 (appearance):** sees the two raw signature images.
   - **E2 (structure):** sees 8 handcrafted feature maps (HOG, SIFT, FAST, Canny for each signature), which highlight stroke direction, keypoints and edges.
3. **Fusion (DECA-MoE):** a small neural network (about 3,800 parameters) calibrates each expert's confidence, then learns how much to trust each one for every pair.

The idea is that the two views fail on different pairs, so combining them should beat either one alone.

**Our reproduction:**

- **Model used:** Qwen3-VL-2B with both LoRA experts, following the paper's setup.
- **Compute:** a single free Colab T4 GPU. That is why we used the 2B model.
- **Data:** the public BHSig-B dataset only (Bengali signatures, 100 writers, split so test writers are never seen in training). **No company data was used.**
- **Fusion:** we compared the paper's fusion network with a simple average of the two expert scores.

## Key results

240 test pairs, writers unseen in training.

| Model | Accuracy | FAR (forgeries accepted) |
|---|---|---|
| Base model, no fine-tuning | 50.0% | ~100% |
| E1 (raw images) | 88.3% | 7.5% |
| E2 (feature maps) | 90.4% | 9.2% |
| **Average of E1 + E2** | **91.7%** | **5.8%** |
| Paper's learned fusion (DECA-MoE) | 90.2% | 10.8–15% |

## Main findings

1. **LoRA fine-tuning works.** The base model alone is at chance. Two cheap adapters (about 140 MB each) reach about 90%.
2. **Simple averaging beat the paper's learned fusion.** With our small validation set, the fusion network collapsed onto one expert.
3. **Model size is a limit we've hit.** We used the 2B model because of free Colab constraints (T4 GPU, fp16, small image resolution). A larger vision-language model at higher image resolution is likely to capture finer stroke detail, and it may cope better with other scripts and with photos.

## Where your support would help

- **Review the method:** the shortcut issue and how we evaluate. Is this the right way to measure?
- **Compute suggestions:** GPU capacity on Azure for retraining, and for scaling to larger models (Qwen3-VL-8B or similar).
- **Data:** how to evaluate on our own signatures safely (privacy, labelling, a secure environment).
- **Reducing FAR to ~0%:** We'd value your advice on how to get there while keeping FRR low.
- **Alternatives:** are there Azure-native or other approaches you'd recommend over this one? Are there approaches you've seen work for high-stakes verification like this?

I've attached the link to the findings report and a step-by-step guide, including code, notebooks and the trained adapters.

**Link:** [add link]

We would really appreciate your inputs on this.

Best regards,
[Your name]
[Title, Company]
