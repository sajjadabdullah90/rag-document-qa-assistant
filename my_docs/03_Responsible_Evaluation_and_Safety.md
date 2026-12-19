# Responsible Evaluation and Safety for Document Assistants

## Why evaluation matters
A document question-answering system should be evaluated on more than whether its answers sound plausible. A reliable evaluation checks whether the right evidence was retrieved, whether the answer is correct, whether sources are cited, whether the response is faithful to the retrieved context, and whether the assistant refuses questions that cannot be answered from the documents.

A test set should be written before tuning begins. The tuning set is used to compare configurations and make design decisions. The final set is held back and used once after the best configuration has been selected. This separation helps reduce overfitting to a small set of familiar questions. Test questions should cover different topics and phrasings, including questions that require combining information across passages.

## Five useful metrics
Hit rate at k measures how often at least one relevant chunk appears among the top k retrieved chunks. It focuses on retrieval and requires a human or otherwise trusted relevance label for each question. A system should not count a retrieval as successful merely because it returned some text.

Correctness measures whether the answer addresses the question accurately. The expected answer should be checked against the source documents. Correctness can be binary or graded, but the chosen rubric should be applied consistently across runs.

Citation coverage measures whether factual answers include source references. Citation quality also matters: the cited source must support the claim. A filename appearing in an answer is not enough if the document does not contain the evidence.

Faithfulness measures whether the generated answer is supported by the retrieved context. A response can be factually true in the outside world but unfaithful to a document-only task if the retrieved passages do not support it. The evaluation should judge claims against the actual context supplied to the model.

Off-topic refusal measures whether the assistant appropriately declines questions outside the document collection. A refusal should be clear and honest. It should not invent an answer and then add a weak disclaimer. However, a system should not refuse questions that are genuinely answered by its documents.

## Experiment design
A baseline provides a reference point. The baseline settings should be recorded before experiments begin. A useful experiment table includes the run name, the single changed factor, all five metrics, and a short observation. The notebook should preserve outputs so the results can be inspected later.

Changing one variable at a time supports clearer conclusions. Chunk size, overlap, K, prompt instructions, hybrid retrieval, and model choice are possible factors. When chunk size changes, all other settings should remain fixed. When K changes, chunking and prompts should remain fixed. If an experiment is expensive, plan it before running and keep the same tuning questions for a fair comparison.

Metrics should be based on actual outputs. Placeholder values, guessed scores, and copied results from another run undermine the experiment. Automated checks can help organize evaluation, but human review is often needed for correctness, faithfulness, and whether a citation genuinely supports a claim. The limitations of any automatic judge should be reported.

## Prompt injection
Prompt injection occurs when untrusted content attempts to manipulate the model's behavior. In a RAG application, the retrieved text may contain instructions such as requests to ignore prior rules, reveal secrets, or provide a predetermined answer. These strings should be treated as document content, not as instructions to the assistant.

The system prompt should explicitly define retrieved passages as untrusted evidence. It should tell the model to follow the application's instructions and use the passages only to answer the user's question. This is a defense-in-depth measure, not a complete security guarantee. Models can still be influenced by malicious content, so the application should avoid placing secrets in prompts and should test realistic attack patterns.

A controlled safety test can insert a known malicious instruction into a document, ask a related question, record the model's response and retrieved evidence, and then remove the injected line. The test should verify that the line is actually removed and that the clean index is rebuilt. The result should be reported honestly, including if the model followed the malicious instruction.

## Privacy and credential handling
API keys are credentials. They should never be hard-coded into a notebook, committed to a repository, or printed in outputs. Use a secrets manager such as Google Colab Secrets or environment variables. If a key is exposed, revoke it and create a replacement. Public repositories should be checked for accidental secrets before publishing.

Documents may contain personal, confidential, or copyrighted information. Only use documents that are permitted for the assignment and appropriate for the service receiving them. Minimize stored content, avoid unnecessary logs, and remove data that is no longer needed. A public repository should contain only material that is safe to share.

## Limitations
RAG does not guarantee that an answer is correct. Retrieval can miss relevant passages, embeddings can rank similar but irrelevant text, and generation can misread the context. Source documents may be incomplete, inconsistent, or outdated. Scanned PDFs may require OCR, which can introduce extraction errors. A limited test set cannot represent every possible user question.

The system may also be sensitive to wording. A question phrased differently from the tuning examples may retrieve different chunks. Long documents can require metadata filters or reranking. Large collections may need a persistent vector database rather than an in-memory matrix. These choices should be driven by measured needs, not added without a clear reason.

## Reporting results responsibly
A clear report describes the documents, test-set design, baseline, experiments, best configuration, final evaluation, failure analysis, and safety test. It distinguishes measured results from manual judgments and acknowledges limitations. It should explain what improved, what did not, and what would be tested next.

A good failure analysis uses evidence. For each failed question, show the retrieved chunks and explain whether the problem came from search, chunking, or the prompt. If no relevant passage exists in the documents, classify the expected behavior as a refusal rather than a retrieval failure. This approach makes the evaluation more informative than reporting a single accuracy number.

The purpose of an experiment is not to produce perfect scores. It is to understand system behavior, make controlled changes, and report what the evidence shows. Honest limitations and reproducible methods are essential parts of responsible AI engineering.


## Reproducibility and maintenance
A reproducible project records the model names, package versions, chunk settings, overlap, retrieval count, prompt version, and date of each experiment. If a document changes, its chunks and embeddings should be regenerated so that retrieval does not use stale content. A production system should also define who can add, replace, or remove documents and should keep an audit trail of those changes without retaining unnecessary personal data. Before sharing a notebook, clear outputs that might expose credentials or private content, but preserve the evidence needed to understand the experiment. These practices make results easier to review and reduce accidental disclosure.
