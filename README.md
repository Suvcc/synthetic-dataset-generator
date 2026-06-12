# Synthetic Dataset Generator

A Gradio-based synthetic dataset generator that uses open-source Hugging Face models to:

1. Suggest dataset columns based on a user description.
2. Let the user edit or add columns.
3. Generate a synthetic dataset in CSV format.
4. Preview and download the generated dataset.

## Features

- Open-source LLM based generation
- Editable column confirmation step
- CSV validation
- Gradio interface
- Download generated dataset as CSV

## Models Used

- Qwen/Qwen2.5-1.5B-Instruct for column generation
- meta-llama/Llama-3.2-3B-Instruct for dataset generation

## Recommended Usage

This project is designed to run in Google Colab because the models benefit from GPU acceleration.

## Local Setup with uv

```bash
git clone https://github.com/YOUR_USERNAME/synthetic-data-gen.git
cd synthetic-data-gen
uv sync
uv run jupyter lab