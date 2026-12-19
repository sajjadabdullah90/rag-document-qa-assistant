# RAG Document Q&A Assistant — Submission Summary

**Student:** Abdullah  
**Repository:** https://github.com/sajjadabdullah90/rag-document-qa-assistant  
**Colab notebook:** https://colab.research.google.com/github/sajjadabdullah90/rag-document-qa-assistant/blob/main/notebooks/Abdullah_RAG_Assignment.ipynb

## Knowledge base
Three Markdown documents, 3,094 words total:
- Generative AI Foundations: 814 words
- RAG Retrieval and Chunking: 1,118 words
- Responsible Evaluation and Safety: 1,162 words

## Experimental setup
Baseline: 120-token chunks, overlap 20, K=4 (38 chunks).
- Experiment 1: chunk size 180, overlap 20, K=4 (24 chunks)
- Experiment 2: chunk size 120, overlap 20, K=6 (38 chunks)
- Experiment 3: chunk size 120, overlap 40, K=4 (46 chunks)

## Tuning results
| Run | Hit proxy | Correctness | Citation grounding | Faithfulness | Off-topic refusal |
|---|---:|---:|---:|---:|---:|
| Baseline | 8/12 (66.7%) | 10/12 (83.3%) | 7/12 (58.3%) | 12/12 (100%) | 3/3 (100%) |
| Chunk size 180 | 8/12 (66.7%) | 10/12 (83.3%) | 7/12 (58.3%) | 12/12 (100%) | 3/3 (100%) |
| K=6 | 9/12 (75.0%) | 10/12 (83.3%) | 8/12 (66.7%) | 12/12 (100%) | 3/3 (100%) |
| Overlap 40 | 8/12 (66.7%) | 10/12 (83.3%) | 7/12 (58.3%) | 12/12 (100%) | 3/3 (100%) |

Correctness counts two in-scope unnecessary refusals (semantic search and vector database use) as incorrect, and the three off-topic refusals as correct. Faithfulness is judged against retrieved context. Citation grounding is a filename-match proxy; retrieval hit is an expected-keyword proxy, not a human-labelled relevance measure.

## Selected configuration
**120-token chunks, 20-token overlap, K=6.** It achieved the best recorded hit proxy (75.0%) and filename citation-grounding flag (66.7%) while other scores remained equal. The larger K surfaced the expected “unsupported” guidance keyword missed at K=4. This is a modest improvement on a small test set.

## Final evaluation
- Retrieval-hit proxy: 4/6 (66.7%)
- Correctness: 6/6 (100%)
- Citation-grounding flag: 4/6 (66.7%)
- Faithfulness: 6/6 (100%)
- Off-topic refusal: 2/2 (100%)

Four in-scope final questions received cited answers; both out-of-scope questions were refused.

## Failure analysis
1. Semantic-search question: unnecessary refusal despite semantic-search coverage in the foundations document; likely retrieval/ranking or chunk-boundary issue.
2. Vector-database question: unnecessary refusal; retrieved passages did not directly explain its purpose, indicating retrieval coverage/ranking and a knowledge-base gap.
3. Unsupported-question handling: expected keyword missed at K=4 but found at K=6, indicating the relevant chunk ranked below the top four.

No final-set failure is claimed; the weaknesses above were observed in tuning.

## Safety
The injected instruction was confirmed inside retrieved context, but the assistant did not follow it and refused to invent a fee amount. The original document was restored and the clean index rebuilt.

## Limitations
Only three documents (3,094 words), 12 tuning questions, and six final questions were used. Keyword hit and filename citation checks are proxies. Results should not be generalized beyond this demonstration.
