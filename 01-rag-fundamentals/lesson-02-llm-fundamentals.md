
# Lesson 2 – LLM Fundamentals

## 1. What is an LLM?

LLM stands for Large Language Model.

An LLM is an AI model trained on large amounts of text data to understand and generate human-like language.

Examples:
- GPT
- Gemini
- Llama
- Claude

## 2. Tokenization and Tokens

Tokenization is the process of converting text into smaller units called tokens.

A token can represent:
- A complete word
- Part of a word
- Punctuation
- Other text units

The model processes tokens as numerical token IDs.

Why is tokenization important?
- Determines token usage.
- Affects API costs.
- Affects context-window capacity.

## 3. Context Window

A context window is the maximum amount of token information an LLM can consider in a single interaction.

It may include:
- User input
- System instructions
- Conversation history
- Retrieved documents
- Generated output budget

RAG helps manage context limits by retrieving relevant document chunks instead of sending entire documents.

## 4. Next-Token Prediction

LLMs generate text using autoregressive generation.

Process:
1. Receive input.
2. Process the preceding context.
3. Calculate probabilities for possible next tokens.
4. Select a token.
5. Add it to the sequence.
6. Repeat until generation is complete.

## 5. Transformer Architecture

Transformer is a neural network architecture used by many modern LLMs.

Important concepts:

### Embeddings
Embeddings are numerical representations of information in a multidimensional vector space.

Similar semantic information can have similar vector representations.

Note: Internal token embeddings and external RAG embeddings serve related but different purposes.

### Attention Mechanism
Attention helps the Transformer process relationships between tokens.

Attention operates inside the model.

### RAG Retrieval
RAG retrieval searches external information sources for relevant document chunks.

Important distinction:
- Attention: Internal model mechanism.
- Retrieval: External information search.

## 6. Model Parameters

Two categories of parameters:

### Learned model parameters
- Weights
- Biases

These are numerical values adjusted during model training.

### Inference parameters
These are runtime settings that control generation.

Examples:
- Temperature
- Maximum output tokens
- Top-p
- Top-k (where supported)

## 7. Temperature

Temperature controls randomness in next-token selection.

### Low temperature
- More predictable output.
- More consistent responses.
- Less variation.

### High temperature
- More varied output.
- More creative responses.
- Less predictable choices.

Examples:
- HR policy chatbot: Relatively low temperature.
- Creative story generator: Relatively high temperature.

Important:
Low temperature does not guarantee factual correctness or eliminate hallucinations.

## 8. Limitations of LLMs

### 8.1 Hallucinations
Generating information that sounds convincing but is false, inaccurate or unsupported.

### 8.2 Knowledge Cutoff
Built-in training knowledge may not include information created after the training period.

RAG can provide newer external information.

### 8.3 Limited Context Window
An LLM has a maximum token capacity for an interaction.

RAG helps by retrieving relevant chunks rather than entire documents.

### 8.4 Lack of Private Data Access
An ordinary LLM does not automatically access confidential company documents or databases.

Authorised integrations can provide access to relevant information.

### 8.5 Outdated Information
The model may provide older information if newer updates are unavailable to it.

RAG can retrieve updated documents if they have been ingested and indexed.

### 8.6 AI Bias
AI bias occurs when a system produces systematically unfair or prejudiced outputs.

### 8.7 Inconsistent Responses
An LLM may produce different responses to the same question due to model variability, temperature, context or retrieval differences.

## 9. How RAG Works – HR Policy Example

Employee asks a question.

### Document ingestion pipeline
1. Collect HR policy documents.
2. Extract text.
3. Split documents into chunks.
4. Generate embeddings.
5. Store embeddings and document chunks in a vector database.

### Query pipeline
1. Employee asks a question.
2. Convert the question into an embedding.
3. Search the vector database.
4. Retrieve relevant HR policy chunks.
5. Build a prompt using the question and retrieved context.
6. Send the prompt to the LLM.
7. Generate the answer.
8. Return the answer to the employee.

## 10. Important Interview Questions

**Q1. What is an LLM?**

An LLM is a Large Language Model trained on large amounts of text data to understand and generate human-like language.

**Q2. What is tokenization?**

Tokenization converts text into smaller units called tokens, which are then represented as numerical IDs for model processing.

**Q3. What is a context window?**

It is the maximum amount of token information a model can consider in a single interaction.

**Q4. How does an LLM generate text?**

It predicts the next token based on preceding context, selects a token and repeats the process using autoregressive generation.

**Q5. What is Transformer attention?**

It is a mechanism that helps the model process relationships between tokens.

**Q6. What are embeddings?**

Embeddings are numerical vector representations of information.

**Q7. What is the difference between attention and retrieval?**

Attention operates inside the model, whereas RAG retrieval searches external sources for relevant information.

**Q8. What is temperature?**

Temperature controls randomness in next-token selection during generation.

**Q9. Does low temperature eliminate hallucinations?**

No. It may make output more predictable but does not guarantee factual accuracy.

**Q10. Why can RAG hallucinate?**

Retrieval may return incorrect information, or the LLM may misinterpret or generate unsupported information beyond the retrieved context.

**Q11. Can RAG help with information after an LLM's training cutoff?**

Yes. It can retrieve newer information from external sources, provided that information is available and indexed.

**Q12. What are the main stages of a RAG application?**

Document ingestion, chunking, embeddings, vector storage, retrieval, prompt construction and generation.

## 11. Key Takeaways

- LLMs generate text through next-token prediction.
- Tokenization converts text into tokens.
- Context windows limit the amount of information processed.
- Transformers use attention mechanisms.
- Embeddings represent information as vectors.
- Temperature controls generation randomness.
- LLMs have limitations such as hallucinations and outdated knowledge.
- RAG connects LLMs with external information sources.
- RAG reduces hallucinations but does not eliminate them.

## Lesson Status

Completed – Lesson 2: LLM Fundamentals.
