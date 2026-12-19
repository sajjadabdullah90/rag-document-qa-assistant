# Submission Status

This checklist reflects the files and saved notebook outputs currently in the repository. It does not mark a step complete unless there is supporting evidence.

## Present in the repository

- [x] Three Markdown knowledge-base documents are included (3,094 words total).
- [x] Notebook contains the document-loading, chunking, embedding, retrieval and answer-generation workflow.
- [x] Baseline and three one-factor experiments have saved outputs.
- [x] Tuning set has 12 questions, including three off-topic questions.
- [x] Final set has six questions, including two off-topic questions.
- [x] Saved prompt-injection output shows the injected text in retrieved context and shows that the assistant did not return the injected fee claim.
- [x] The notebook's safety-test code restores the original document and rebuilds the clean index.
- [x] A results summary and repository instructions are included.

## Required before final submission

- [ ] Set the final configuration to the tuning-selected 120-token chunk size, 20-token overlap and K=6.
- [ ] Rerun the final question set once with that exact configuration. The current saved final-set output is K=4, so its metrics cannot be labelled as K=6 results.
- [ ] Save the new final-set outputs and update the final scorecard in the notebook and summary.
- [ ] Verify the Colab notebook is shared as **Anyone with the link — Viewer**.
- [ ] Export the notebook with visible outputs and create the required one-page A4 PDF summary.
- [ ] Create the submission ZIP using the instructor's required naming format.

## Evaluation notes

The recorded hit rate uses expected-keyword matching, and citation grounding uses a filename-match check. These are transparent proxies, not human-labelled retrieval relevance or claim-by-claim citation verification. The manual correctness and faithfulness judgements are based on saved outputs and should be explainable from the retrieved passages. The results are limited to three documents, 12 tuning questions and six final questions.
