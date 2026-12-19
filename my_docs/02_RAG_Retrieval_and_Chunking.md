# Retrieval-Augmented Generation, Retrieval and Chunking

## What is retrieval-augmented generation?
Retrieval-augmented generation, commonly shortened to RAG, combines information retrieval with a generative language model. Instead of relying only on facts encoded during model training, a RAG application searches a collection of documents for passages relevant to a question. It then supplies those passages to the language model as context. The model generates an answer using the retrieved evidence.

A typical RAG workflow has several stages: document loading, text extraction, cleaning, chunking, embedding, indexing, retrieval, prompt construction, generation, and evaluation. Each stage can introduce errors. A PDF extractor may miss text in a scanned page. A chunking strategy may separate a definition from its explanation. An embedding model may rank a related but incorrect passage highly. A model may then produce an answer that sounds convincing but is not supported by the retrieved text.

## Document preparation
The quality of a RAG system depends heavily on the documents it receives. Files should be relevant, readable, and appropriate to use. Text extraction should preserve headings, paragraphs, lists, and important labels where possible. Repeated headers, footers, navigation text, and corrupted characters can reduce retrieval quality. If a document contains tables, the extraction process should preserve the relationship between column headings and values.

A document collection should be described before evaluation. Useful information includes the filename, word count, file type, and total number of documents. This makes the experiment reproducible and helps identify whether the knowledge base is large enough to cover the questions. Private or restricted material should not be included unless the user has permission and the system has suitable controls.

## Chunking
Chunking divides long documents into smaller text units that can be embedded and retrieved. A language model has a limited context window, and searching an entire long document as one unit may make it difficult to identify the exact evidence needed for a question. Chunks provide a more precise retrieval unit.

Chunk size is a trade-off. Very small chunks may omit surrounding explanation and lose context. Very large chunks may contain several unrelated topics, making similarity scores less focused and consuming more context tokens. A chunk should ideally contain enough information to answer a likely question while remaining focused on one topic.

Overlap repeats a portion of text between adjacent chunks. It can preserve continuity when a relevant definition or explanation crosses a chunk boundary. However, excessive overlap creates duplicate or near-duplicate chunks, increases embedding cost, and may cause retrieval results to contain repeated evidence. The appropriate overlap depends on document structure and the expected questions.

A token-based chunker uses a tokenizer to split text according to token counts. This is more consistent with model context limits than splitting by characters. Chunking should preserve the source filename and, where possible, page or section metadata. That metadata makes citations and failure analysis more useful.

## Embeddings and vector similarity
After chunking, an embedding model converts each chunk into a vector. The application stores the vectors alongside the original text and source metadata. At query time, it embeds the user's question using the same embedding model. The system compares the question vector with stored chunk vectors and ranks chunks by similarity.

Cosine similarity measures the angle between two vectors and is commonly used for semantic retrieval. A higher score generally indicates that two vectors point in a more similar direction. Similarity is a ranking signal, not a guarantee of relevance. The top-ranked chunk may still fail to answer the question. For this reason, retrieval results should be inspected during development and evaluation.

## Top-k retrieval
The parameter K, often written as top-k, controls how many chunks are returned. A small K can omit useful evidence. A large K can introduce irrelevant passages, duplicate information, and distract the language model. K should be selected through controlled evaluation rather than intuition alone.

A retrieval evaluation can use a set of questions with known supporting documents or expected evidence. Hit rate at k measures the proportion of questions for which at least one relevant passage appears among the top k results. The relevance judgment should be made against the actual document collection. Merely returning any chunk does not count as a successful hit.

## Hybrid retrieval
Vector search is useful for semantic similarity, while lexical search is useful when exact terms, identifiers, product codes, or rare names matter. Hybrid retrieval combines both approaches. One method merges rankings from lexical and vector search; another combines normalized scores. Hybrid search can improve recall for exact keywords, but it adds complexity and needs evaluation on the target collection.

## Answer generation and citations
The retrieved chunks are assembled into a context block. The prompt tells the language model to answer from that context, cite source files, and refuse unsupported questions. Citations should point to documents that actually support the claims. A citation to a retrieved but irrelevant document is not meaningful evidence.

A useful answer can be concise and still show its evidence. If the context contains only part of an answer, the assistant should state the limitation rather than fill gaps with assumptions. If several sources disagree, the assistant should describe the conflict and cite both sources instead of silently choosing one.

## Evaluating retrieval and generation separately
RAG quality has at least two distinct dimensions. Retrieval asks whether the system found useful evidence. Generation asks whether the model used that evidence accurately. A correct answer with no source citation may be useful but fails a citation requirement. A fluent answer based on an irrelevant chunk may be unfaithful. A refusal is appropriate when a question is outside the document scope or the evidence is insufficient.

A controlled experiment changes one factor at a time. For example, one run can change chunk size while keeping overlap, K, model, prompt, and test questions constant. A second run can change K only. A third can change overlap only. If several factors change simultaneously, it becomes difficult to attribute an improvement or decline to a particular decision.

## Diagnosing failures
When a question fails, inspect the retrieved chunks before changing the prompt. If the relevant passage is missing from the top-k results, the likely cause is retrieval or chunking. If the relevant passage is present but the generated answer ignores it, the prompt or model behavior may be responsible. If the source document does not contain the requested information, refusal is the correct behavior rather than a system failure.

The best configuration should be selected using the tuning set. A separate final set should be held back until the configuration has been chosen. Repeatedly adjusting the system based on final-set results leaks information from the final evaluation into development and makes the reported score less meaningful.
