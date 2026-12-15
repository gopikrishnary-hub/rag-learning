# Lesson 1 – Introduction to RAG

## 1. What is an LLM?

LLM stands for Large Language Model.

An LLM is an AI model trained on large amounts of text data to understand and generate human-like language.

Examples:
- GPT
- Claude
- Gemini
- Llama

## 2. Limitations of an LLM

A normal LLM does not automatically have access to private company documents.

For example, an LLM may not know a company's internal annual leave policy.

LLMs can also generate incorrect or unsupported information. This is called hallucination.

## 3. What is RAG?

RAG stands for Retrieval-Augmented Generation.

RAG is an AI technique that retrieves relevant information from external knowledge sources and provides that information to an LLM as context to generate an answer.

## 4. Three components of RAG

- Retrieval: Finding relevant information.
- Augmented: Adding retrieved information to the LLM's context.
- Generation: Generating the final answer.

## 5. Why do we need RAG?

RAG helps LLM applications access external information such as:
- Company PDFs
- Technical documentation
- Employee policies
- Product manuals

It helps provide more accurate and contextually relevant answers.

RAG can reduce hallucinations but cannot eliminate them completely.

## 6. Basic RAG Architecture

Documents → Document Processing → Chunking → Embeddings → Vector Database → Retriever → LLM → Final Answer

## 7. Real-world Example

Consider a company leave policy PDF.

The document says:

"Employees are eligible for 18 days of annual leave per calendar year."

An employee asks:

"How many annual leaves am I eligible for?"

The RAG application retrieves the relevant information from the document and provides it to the LLM.

The LLM generates the answer:

"You are eligible for 18 days of annual leave per calendar year."

## 8. Document Updating

If the company changes the annual leave policy from 18 days to 24 days:

1. HR updates the source document.
2. The RAG ingestion process processes the updated document.
3. The old index is updated or replaced.
4. The retriever retrieves the new information.
5. The LLM generates an answer using the updated information.

This process is called document re-indexing or index updating.

## 9. Important Interview Points

1. RAG stands for Retrieval-Augmented Generation.
2. RAG combines information retrieval with LLM generation.
3. RAG provides external knowledge as context.
4. RAG is useful for private and frequently updated information.
5. RAG reduces hallucinations but does not eliminate them.

## 10. What I Learned

I understood the basic purpose of RAG, the limitations of normal LLMs, hallucinations, basic RAG architecture and how updated company documents can be used in a RAG application.
