Hey team 👋 I finished a reproduction of the DualSigVL paper (Qwen3-VL + 2 LoRA experts for signature verification) on BHSig-B. Everything's in this folder: <link>

Start here: 00_STEP_BY_STEP_GUIDE.pdf (how to rerun it), then findings/DualSigVL_findings_report.pdf

TL;DR
• E1 (raw images) 88.3%, E2 (feature maps) 90.4%, simple average of both 91.7%
• The paper's DECA-MoE fusion didn't beat plain averaging (90.2%); too little data to train it
• ⚠ Big catch: in this version of BHSig-B, image size alone predicts the label at 94%, so the experts may be partly cheating. A fix is planned (retrain on a fixed canvas).

Notebooks, adapters, code and a Streamlit demo are all in the folder. Happy to walk anyone through it 🙌
