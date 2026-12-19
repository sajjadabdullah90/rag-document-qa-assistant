# RAG Document Q&A Assistant

**Student:** Abdullah  
**Programme:** PSEB AI — Generative AI, LLM & RAG Engineering  
**Project:** Build and Evaluate a Document Q&A Assistant

A Google Colab notebook that answers questions using a small, user-provided Markdown knowledge base. The pipeline loads documents, creates token-based chunks, embeds them, retrieves relevant passages, generates context-grounded responses, and includes source filenames in answers. The notebook also compares retrieval settings and includes an off-topic refusal and prompt-injection test.

## Repository layout

```text
rag-document-qa-assistant/
├── my_docs/
│   ├── 01_Generative_AI_Foundations.md
│   ├── 02_RAG_Retrieval_and_Chunking.md
│   └── 03_Responsible_Evaluation_and_Safety.md
├── notebooks/
│   └── Abdullah_RAG_Assignment.ipynb
├── COLAB_LINK.txt
├── requirements.txt
├── SUBMISSION_SUMMARY.md
├── SUBMISSION_STATUS.md
├── .gitignore
└── README.md
```

## Knowledge base

| File | Subject | Words |
|---|---|---:|
| `01_Generative_AI_Foundations.md` | Generative AI foundations | 814 |
| `02_RAG_Retrieval_and_Chunking.md` | RAG, embeddings, retrieval and chunking | 1,118 |
| `03_Responsible_Evaluation_and_Safety.md` | Evaluation, grounding and safety | 1,162 |
| **Total** | **3 Markdown documents** | **3,094** |

The saved baseline run created 38 chunks with a chunk size of 120 tokens and an overlap of 20 tokens.

## Open and run

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sajjadabdullah90/rag-document-qa-assistant/blob/main/notebooks/Abdullah_RAG_Assignment.ipynb)

1. Open the notebook in Google Colab.
2. Add an OpenAI API key in **Colab Secrets** using the name `OPENAI_API_KEY`. Do not paste the key into a notebook cell or commit it.
3. Upload the three files from `my_docs/` into a runtime folder named `my_docs`.
4. Run the notebook cells from top to bottom.
5. Inspect the generated answers and retrieved passages before accepting any evaluation judgement.

For a local environment, install the listed dependencies with:

```bash
pip install -r requirements.txt
```

## Experiments recorded in the saved notebook

| Run | Chunk size | Overlap | K | Chunks |
|---|---:|---:|---:|---:|
| Baseline | 120 | 20 | 4 | 38 |
| Experiment 1 — chunk size | 180 | 20 | 4 | 24 |
| Experiment 2 — retrieval count | 120 | 20 | 6 | 38 |
| Experiment 3 — overlap | 120 | 40 | 4 | 46 |

The tuning audit is documented in [SUBMISSION_SUMMARY.md](SUBMISSION_SUMMARY.md). It distinguishes keyword and filename-match proxies from human relevance and claim-level citation evaluation. The recorded tuning audit favours K=6, but the currently saved final-set execution in the notebook was run with K=4. **Rerun the final evaluation with the selected K=6 configuration before treating the experiment as fully complete.** Do not treat the K=4 final-set scorecard as a K=6 result.

## Safety test

The saved test output confirms that the injected sentence was present in retrieved context and the assistant did not return the injected fee amount. The notebook restores the original document and rebuilds the clean index. This is evidence for that one test case only, not a general security guarantee.

## Reproducibility and limitations

- The saved notebook outputs are evidence of the recorded runs; the repository documentation does not claim that the models were rerun during the latest documentation update.
- The test collection contains three documents, 12 tuning questions and six final questions. Results are therefore specific to this small demonstration.
- Retrieval hit rate is an expected-keyword proxy, and citation grounding is a filename-match proxy. Neither is a substitute for human-labelled relevance or claim-by-claim source verification.
- Model answers and evaluation judgements should be checked against the displayed retrieved passages.

## Submission checks

See [SUBMISSION_STATUS.md](SUBMISSION_STATUS.md) for the remaining verification steps, including the final K=6 evaluation and Colab sharing permission.
