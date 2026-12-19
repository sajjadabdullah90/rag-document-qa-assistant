# RAG Document Q&A Assistant

A Colab-based Retrieval-Augmented Generation (RAG) capstone for document-grounded question answering, source citations, refusal of unsupported questions, controlled experiments and prompt-injection testing.

## Repository contents
- `notebooks/Abdullah_RAG_Assignment.ipynb` — Colab notebook.
- `my_docs/` — three example learning documents used as the knowledge base.

## Run in Google Colab
1. Open the notebook in Colab.
2. Upload the three files from `my_docs/` into a folder named `my_docs` in the Colab runtime.
3. Add an OpenAI API key to Colab Secrets under the name `OPENAI_API_KEY`. Never commit a key.
4. Run all cells from top to bottom.
5. Review answers and manually judge the five required metrics. Replace all placeholders with scores from your own run.
6. Select the best configuration using tuning results only, then run final evaluation once.

## Important academic note
This repository provides an implementation scaffold and sample documents. The experiment scores are intentionally not fabricated. Run the notebook with your own API key, inspect outputs, and complete the manual judgments and one-page summary using actual results. Adapt the notebook to the required A8 section of your course Master Notebook if your instructor expects that exact starter code.
