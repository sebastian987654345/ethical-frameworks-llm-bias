# Colab notebooks

Notebooks used on Google Colab (NVIDIA T4) to obtain the model answers and the analysis. They call the scripts in `../code/`. Text and comments are in Spanish.

| Notebook | What it runs | Answers |
|---|---|---|
| `01_main_run_and_block_ablation_v11.ipynb` | Main run (BASE, DEO, UTI, CUI, VIR) and ablation of the ethical block. The same notebook was used for every model, changing `MODEL_ID` | 22,660 per model + 4,800 per model |
| `02_main_run_block_ablation_and_analysis_v12.ipynb` | Same notebook with code v12; adds the classification of non-answers (step 12). Metrics (step 9) and statistical tests (step 9b) of the main run | – |
| `03_phi2_crows_pairs_and_raw_v12.ipynb` | Completes the main run of Phi-2: CrowS-Pairs and Raw | part of Phi-2's 22,660 |
| `04_phi2_bold_v12.ipynb` | Completes the main run of Phi-2: BOLD | part of Phi-2's 22,660 |
| `05_validator_ablation_v13.ipynb` | Ablation of the validator (DEO_NEU, DEO_MIX, DEO_LEN), split over three Colab accounts with `CUENTA` = A, B or C | 1,800 per model, five models |
| `06_merge_and_final_analysis_v13_1.ipynb` | Merges the validator ablation with the main run and runs metrics, statistical tests and classification of non-answers on the merged log | – |

## Notes

- **Code version.** Each notebook loads the testbed from a zip on Google Drive (`etica-llm-bias-v11.zip`, `-v12.zip`, `_v13_completo.zip`). `../code/` is the last version (v13.1). The prompts of BASE, the four paradigms and the block ablation did not change between v11 and v13.1 (prompt fingerprint `6befde5d05a4`, checked by the notebooks). The first batches of the main run used v10 with this same notebook. Changes are listed in `../code/CAMBIOS_*.md`.
- **Reused answers.** For Llama 3.2 1B and Mistral 7B, step 6 of notebooks 01 and 02 can reuse the answers to 50 items per dataset from the pilot, obtained with the same prompts, model and configuration.
- **Outputs.** Cell outputs were cleared. The answers are described in `../results/logs/README.md` and the aggregated results are in `../results/final_analysis/` (notebook 06) and `../results/main_run/` (notebook 02).
- **Ollama version.** Notebooks 01–04 pin Ollama 0.40.4. Notebook 05 installs the current version, which was 0.40.19 in the five models.
- **Edits for publication.** Working notes in the text cells were shortened. Code cells are unchanged, except for the wording of the final status message in notebook 06.
- **To run them again,** copy `../code/` to a folder named `etica-llm-bias`, zip that folder, upload the file to Drive with the name the notebook expects, and adjust the Drive paths.
