# Evaluator

This repository contains a lightweight LLM evaluation deliverable for the Snorkel FDE challenge based on the NovaCura Research clinical-trial assistant scenario.

## Contents

- `snorkel_fde_llm_evaluator_notebook.ipynb`: Main notebook with the full evaluator pipeline and client presentation.
- `snorkel_fde_llm_evaluator_dataset_120_rows.csv`: Primary 120-row dataset used by the notebook.
- `snorkel_fde_llm_evaluator_dataset_120_rows (1).csv`: Duplicate dataset copy included with the prompt package.
- `snorkel_fde_llm_evaluator_challenge.md`: Client brief and challenge instructions.
- `Prompt.rtf`: Original prompt document used to define the notebook requirements.

## What The Notebook Does

The notebook implements a multi-stage evaluation pipeline for model outputs:

- Rubric-based rule inference from the client brief
- Deterministic validation for compliance, privacy, formatting, and safety
- Lightweight lexical heuristics such as Jaccard similarity, keyword coverage, prompt relevance, and length ratio
- A local simulated judge that assigns a 1-5 score, confidence, and primary error category
- Dataset-level summaries, including slice analysis by `Use_Case` and `Risk_Tier`
- A concise executive client readout based on observable sample evidence

## Requirements

- Python 3
- `pandas`
- Jupyter Notebook or JupyterLab

The solution does not rely on external APIs or heavyweight ML libraries.

## How To Run

1. Open `snorkel_fde_llm_evaluator_notebook.ipynb` in Jupyter.
2. Make sure the working directory is the repository root.
3. Run the notebook from top to bottom.

The notebook will automatically load:

- `snorkel_fde_llm_evaluator_dataset_120_rows.csv` if present
- `snorkel_fde_llm_evaluator_dataset_120_rows (1).csv` as a fallback
- embedded demo rows only if neither CSV file is available

## Outputs

Running the notebook produces:

- Row-level evaluation results with failed checks, metrics, judge outputs, final score, and pass/fail status
- Dataset-level summary statistics
- Slice-level summaries by `Use_Case` and `Risk_Tier` when those columns are present
- An executive-style client presentation with findings, impact, and next steps

## Notes

- Heuristic similarity metrics in the notebook are explicitly treated as proxies, not semantic proof.
- Major deterministic failures are prioritized over fluency or stylistic quality.
- The included presentation is grounded in the provided 120-row sample and avoids unsupported claims beyond the data.
