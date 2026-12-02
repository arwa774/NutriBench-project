# Nutrient estimation from meal descriptions (NLP project)

Goal: estimate the carbs of a meal written in plain English, using a USDA food table instead of letting an LLM guess numbers.

This repo stage does three things, all in one notebook:
1. Downloads and cleans the **NutriBench** meal dataset and splits it into dev (20%) and test (80%).
2. Compares **3 LLMs** (Qwen2.5-7B-Instruct, Qwen3-4B-Instruct-2507, Phi-4-mini-instruct) answering with no retrieval, and picks the best one for the next stage.
3. Cleans the **USDA FNDDS** food data that will be used for RAG.

## Folders
```
notebooks/main.ipynb                              the notebook to run
data/nutribench/                                  train.csv is downloaded here
data/processed/                                   results are saved here
FoodData_Central_survey_food_csv_2024-10-31/      FNDDS data you add (below)
```

## How to run
1. Create a Python environment and start Jupyter (`pip install jupyterlab`), and install PyTorch from https://pytorch.org.
2. Download the FNDDS 2021-2023 **CSV** zip from https://fdc.nal.usda.gov/download-datasets and unzip it in the project root (next to `notebooks/` and `data/`).
3. Make a free Hugging Face token (https://huggingface.co/settings/tokens). The notebook asks you to log in.
4. Open `notebooks/main.ipynb` and run all cells from top to bottom.

No GPU: it still runs but is slow. Set `N_EVAL = 20` in the settings cell for a quick test.

## Results (in `data/processed/`)
- `baseline_comparison.png` and `baseline_results.csv`: the 3 models compared (Acc@7.5, MAE, answer rate); `best_llm.json`: the chosen model.
- `nutribench_dev.csv`, `nutribench_test.csv`: the split (test is not used yet).
- `foods.csv`, `portions.csv`: the cleaned food and portion tables for RAG.

## Data
- NutriBench: https://huggingface.co/datasets/dongx1997/NutriBench (CC BY-NC-SA 4.0)
- USDA FNDDS 2021-2023: public domain. U.S. Department of Agriculture, Agricultural Research Service, 2024, USDA Food and Nutrient Database for Dietary Studies 2021-2023.

Estimates are informational only, not medical advice.
