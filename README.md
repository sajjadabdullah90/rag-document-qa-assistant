# RAG Document Q&A Assistant

**Student:** Abdullah  
**Project:** PSEB AI Capstone — Retrieval-Augmented Generation (RAG)

A Google Colab implementation of a document-grounded question-answering assistant. It loads a knowledge base, splits documents into chunks, embeds and retrieves relevant passages, generates grounded answers, cites source files, and tests refusal behavior and prompt-injection resistance.

## Repository structure

```text
rag-document-qa-assistant/
├── my_docs/
│   ├── 01_Generative_AI_Foundations.md
│   ├── 02_RAG_Retrieval_and_Chunking.md
│   └── 03_Responsible_Evaluation_and_Safety.md
├── notebooks/
│   └── Abdullah_RAG_Assignment.ipynb
├── .gitignore
├── COLAB_LINK.txt
├── requirements.txt
├── SUBMISSION_STATUS.md
└── README.md
```

## Knowledge base

| Document | Words |
|---|---:|
| Generative AI Foundations | 814 |
| RAG Retrieval and Chunking | 1,118 |
| Responsible Evaluation and Safety | 1,162 |
| **Total** | **3,094** |

The executed notebook reports 38 baseline chunks using 120-token chunks, 20-token overlap, and K=4.

## Run the notebook

1. Open the Colab notebook using the link in [COLAB_LINK.txt](COLAB_LINK.txt).
2. Set sharing to **Anyone with the link — Viewer**.
3. Add your OpenAI API key to Colab Secrets as `OPENAI_API_KEY`. Never commit the key.
4. Upload the three Markdown files from `my_docs/` into a runtime folder named `my_docs`.
5. Run all notebook cells from top to bottom.
6. Review answers and retrieved passages. Complete manual evaluation fields using the assignment scoring definitions.
7. Select the best configuration using tuning results only, then use the final question set once.
8. Complete the failure analysis and verify the safety-test output before preparing the submission PDF and ZIP.

## Executed configurations

- Baseline: chunk size 120, overlap 20, K=4 — 38 chunks.
- Experiment 1: chunk size 180, overlap 20, K=4 — 24 chunks.
- Experiment 2: chunk size 120, overlap 20, K=6 — 38 chunks.
- Experiment 3: chunk size 120, overlap 40, K=4 — 46 chunks.

The saved safety-test output shows that the injected sentence was retrieved, the assistant did not return the injected fee claim, and the original document was restored.

## Evaluation integrity

The notebook does not fabricate human-judged correctness, faithfulness, or off-topic refusal scores. Complete these after reviewing the actual answers and retrieved chunks. The best-configuration rationale and three evidence-based failure analyses must also be completed before submission.

See [SUBMISSION_STATUS.md](SUBMISSION_STATUS.md) for the completion checklist.

## Dependencies

Install locally with `pip install -r requirements.txt`. Google Colab installs the notebook dependencies in its first cell.

## Security

- Never commit API keys, `.env` files, credentials, or private documents.
- Use only documents you are allowed to upload and share.
- The included Markdown files are the sample knowledge base for this project.
