# CXR-Audit

Agentic system that checks whether a radiology report is consistent with its chest X-ray, for one finding: **pleural effusion**.
Experimental academic prototype (M1 SDIA, Université Constantine 2). **Not a medical device. Never a diagnosis.**

## How it works
1. **Vision:** two pretrained DenseNet121 models (TorchXRayVision, CheXpert + NIH weights) score "Effusion". Scores in the middle band are "unsure" (abstention). Frozen thresholds: single CNN 0.20 / 0.70, 2-CNN average 0.24 / 0.55.
2. **Text:** a keyword/rule reader and Qwen2.5-7B-Instruct (4-bit) extract the report claim: present, absent, uncertain, mixed or conflict.
3. **MCP + agents:** three MCP servers (vision, text, resources) expose tools to a mono-agent or a 3-agent team (Vision, Text, Synthesis) with guardrails.
4. **Fusion:** verdict is `supported`, `contradicted`, `cannot verify` or `not applicable`.
5. **UI:** Gradio app with verdict, Grad-CAM heatmap and an audit trail of tool calls.

## Repository
| File | Content |
|---|---|
| `mlci-project-v2.ipynb` | Full notebook (data prep, CNNs, NLP, MCP servers, agents, evaluation, Gradio) |
| `docs/CXR_Audit_Project_Presentation.pptx` | 15-slide presentation |
| `docs/CXR_Audit_Explained_From_Zero_Report.pdf` | Beginner-friendly report |

## Run it (Kaggle)
1. Create a Kaggle notebook with a GPU and add the dataset **raddar/chest-xrays-indiana-university**.
2. Upload `mlci-project-v2.ipynb` and run the cells top to bottom (the first cells install dependencies).
3. The MCP servers (`vision_server.py`, `text_server.py`, `resources_server.py`) are written by the notebook to `/kaggle/working`.
4. Paths are Kaggle-specific (`/kaggle/input`, `/kaggle/working`); change them to run locally.

## Run the interface (Gradio demo)
The interface lives in the notebook (sections 9 and 10) and needs a GPU session, because it uses Qwen and the CNNs.
1. Run every cell in order up to and including **section 8** (data, CNNs, Qwen, agents). If the "check whether `agent_generate` exists" cell fails, skip it and run the cell that defines `agent_generate`, then continue.
2. Run **section 9 (Start the MCP Hub)**. It starts the three MCP servers and warms up the tools. Wait for `hub ready` before going on.
3. Run **section 10**, the last Gradio cells. The last cell prints a `Local URL` and a `PUBLIC URL` (`share=True`); open the public link in your browser.
4. In the app:
   - **Patient evidence panel:** upload a frontal chest X-ray (or pick a sample), enter Findings and Impression, optionally tick the Grad-CAM option, then click **Analyse**.
   - **Evidence review panel:** verdict, image and report evidence, scores, Grad-CAM heatmap.
   - **Agent technical audit trail** and **Structured result** tabs: tool calls, blocked calls, timings and raw JSON.
   - Use the example buttons for a matching case and a mismatch case, and the clear button to reset.
5. Keep the notebook session running while you use the app. The public link stops working when the session ends.

Demo tip: for matching cases use the image and report from the same record; for a mismatch, say clearly that they come from different records.

## Evaluation (Indiana University / Open-I)
Labels are **weak labels** built from report text and MeSH tags, not new expert annotation. Validation: 89 images; test: 135 images, scored once with thresholds frozen on validation. Section 7b of the notebook reports AUC, ECE and selective accuracy with 95% bootstrap CIs, calibration fitted on validation only, and a deterministic (no-LLM) baseline. Run it to get the numbers; they are not copied here on purpose.

## Limitations
Small curated samples; synthetic report/image swaps instead of real report errors; CNN scores are not calibrated clinical probabilities; Grad-CAM is not proof of disease; no external or clinical validation; single finding and single dataset.

## Data and credits
Dataset: Indiana University Chest X-ray collection (Open-I). Models: TorchXRayVision, Qwen2.5-7B-Instruct. The dataset is not included in this repository.
