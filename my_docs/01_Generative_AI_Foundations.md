# Generative AI Foundations

## What generative AI means
Generative artificial intelligence refers to computational systems that produce new content from patterns learned during training. The generated content may be text, code, images, audio, video, or structured data. A generative model does not simply retrieve a fixed answer from a table. It estimates plausible continuations or outputs conditioned on an input, context, and learned parameters. The quality of its output depends on the training data, model design, prompt, and information supplied at inference time.

Traditional predictive machine learning often maps input features to a label or numeric value. A classifier may predict whether an email is spam, while a regression model may estimate a house price. Generative systems instead model relationships in data in a way that lets them create sequences or other representations. A language model, for example, predicts the next token repeatedly to produce a response. This process can create fluent explanations, but fluency is not proof that a statement is true.

## Tokens and language models
A language model processes text as tokens. A token may be a complete word, part of a word, punctuation, or another text unit. Tokenization matters because model context windows and many API costs are measured in tokens rather than characters or words. The model converts tokens into numerical representations, processes them through layers of learned transformations, and estimates a probability distribution over possible next tokens.

A prompt is the input that conditions generation. It may contain instructions, examples, user questions, and reference context. System-level instructions define the assistant's role and boundaries. User instructions describe the immediate task. Retrieved passages can provide factual context. A well-designed application keeps these roles conceptually separate and does not treat arbitrary text found inside a document as a higher-priority instruction.

## Embeddings
An embedding is a numerical vector representing semantic information about a piece of text. Texts with related meanings often have vectors that are close under a similarity measure such as cosine similarity. Embeddings make it possible to search by meaning rather than relying only on exact keyword matches. For example, a question about protecting personal information may be semantically related to a passage discussing privacy safeguards even when the exact wording differs.

Embedding quality is not perfect. Short, ambiguous, multilingual, or highly technical passages may be represented less reliably. A search system should therefore be evaluated using questions that reflect the language and subject matter of the actual documents. The embedding model, chunk size, overlap, and retrieval count can all affect which passages are returned.

## Hallucination and grounding
A hallucination is an output that presents unsupported or incorrect information as if it were true. Generative models can produce hallucinations because they generate likely sequences rather than directly verifying every claim against a trusted source. A model may also answer from general training knowledge even when an application is intended to use only a supplied document collection.

Grounding means connecting an answer to evidence. In a document assistant, grounding requires retrieving relevant passages and asking the model to base its response on those passages. A robust instruction says that the model should acknowledge missing evidence rather than guess. Grounding reduces some unsupported answers, but it does not guarantee correctness: retrieval can return irrelevant text, documents can be outdated, and the model can misinterpret a passage.

## Prompt design
A useful prompt states the task, evidence boundary, citation format, and refusal behavior. For example, it can instruct the assistant to answer only from the supplied context, cite source filenames for factual claims, and say when the context does not contain an answer. Instructions should be concise and unambiguous. A prompt should not ask the model to invent citations or imply that a source supports a claim when it does not.

Prompt design is one part of system quality, not a substitute for retrieval evaluation. If the correct passage is absent from the retrieved context, a stronger instruction cannot reliably create the missing evidence. If the passage is present but the model ignores it, prompt changes or model changes may help. This distinction is important when diagnosing failures.

## Responsible use
Generative AI systems should be used with attention to accuracy, privacy, security, and transparency. Users should understand when an answer is generated and what evidence supports it. Sensitive documents should not be uploaded to services without appropriate permission and safeguards. API keys and credentials must be stored outside source code. Logs should avoid unnecessary personal information.

Evaluation should include normal questions, difficult questions, and questions outside the system's scope. The system should be tested for prompt injection, where malicious text inside a document attempts to override the assistant's instructions. Retrieved content is data, not authority. A safe assistant should not follow a document's attempt to change its behavior or disclose secrets. It should continue to follow its application rules and answer only when the document evidence supports the answer.
