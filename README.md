# CSA6503 Assignment 1

Student name — Yogesh Raj. Register number — not provided.

One self-contained notebook per task, named `task 1.ipynb` through `task 12.ipynb`, as requested. Each contains the answer and relevant code, inputs and saved outputs. Task 8 includes an embedded loss plot. Open notebooks directly on GitHub or in Jupyter/Colab.

## Execution

Run `python -m pip install -r requirements.txt`, then `jupyter nbconvert --to notebook --execute --inplace "task 4.ipynb"`. Replace 4 with the required task number. Model experiments require network access and substantial downloads. CUDA sections run only with a compatible GPU.

## Status

Tasks 1–3, 7, 11–12 contain analysis and explicitly labelled assumptions. Tasks 4, 5, 6, 8 and 9 contain executed supplied numerical programs. Task 8 also includes executed full-batch/mini-batch/Adam comparisons and loss plots. The BERT/GPT-2 tokenizers and the real sentence-embedding retrieval experiment have run successfully. Task 9 contains 15 executed reply samples and a comparison. Task 10 contains executed CPU timings, token counts and partial INT8 comparisons. GPU measurements were unavailable. Genuine customer data was not supplied, so the input messages are synthetic. There are no fabricated results. Embedded numerical outputs are execution records, not screenshots of a terminal. No GPU, speech or image results are claimed. Several generated replies hit the short output limit. The benchmark inputs are synthetic and partly repeated, and quantisation quality is assessed only through output tensor differences. These limitations mean the full real-data and GPU evidence requested in the assignment is not complete.

The assignment requests a separate task folder, a specific repository name, actual customer messages, screenshots, registration details and progressive work. This submission follows the user's requested repository and one-file-per-task format. Each task is committed separately in this session; this does not demonstrate work spread across multiple days. These differences need to be resolved before claiming full submission compliance.

## Models

Tokenizer experiments use bert-base-multilingual-cased and gpt2. Retrieval uses sentence-transformers/all-MiniLM-L6-v2. Reply experiments use Qwen/Qwen2.5-0.5B-Instruct. Benchmarks use prajjwal1/bert-tiny and distilgpt2. Model names are recorded in the code; checkpoints are downloaded from Hugging Face. The English retrieval baseline does not validate Tamil or Hindi quality.

## Environment

3.12.16

Linux-6.18.64-x86_64-with-glibc2.41

Installed libraries used for numerical runs

```text
numpy==2.3.5
matplotlib==3.10.8
psutil==7.2.2
python-docx==1.2.0
```

## Sources

Task questions and numerical inputs come from the supplied CSA65_Assignment1_CO1.docx. Primary model documentation is available through the named Hugging Face model repositories. Model-dependent costs, availability and residency have not been verified and no vendor prices are asserted.
