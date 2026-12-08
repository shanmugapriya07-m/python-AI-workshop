# DAY 03 – Retrieval-Augmented Generation (RAG)

## Overview
This project demonstrates the implementation of Retrieval-Augmented Generation (RAG) using a Large Language Model (LLM).

The practical explores how an LLM retrieves relevant information from policy documents and generates answers based on the retrieved context.

## Technologies Used
- Python
- Google Colab / Jupyter Notebook
- Hugging Face Transformers
- Qwen 2.5 Instruct LLM
- Sentence Transformers
- MiniLM Embedding Model

## Practical Exercises

### 1. Load the LLM
- Load the Qwen 2.5 Instruct model.
- Generate responses using the language model.

### 2. No RAG – What Did the Bot Assume?
- Observe how the model answers without retrieving policy information.

### 3. Chunk the Policy
- Split policy documents into smaller chunks.
- Keep important rules and conditions together.

### 4. Compare Retrieval Methods
- Keyword-based retrieval.
- Vector-based retrieval using MiniLM embeddings.
- Compare retrieved policy passages.

### 5. Compare Answers
- Generate answers using different retrieved evidence.
- Compare keyword and vector retrieval results.

### 6. Change TOP_K
- Experiment with TOP_K = 1 and TOP_K = 2.
- Enable SHOW_EVIDENCE to display retrieved policy passages.
- Compare how the amount of retrieved context affects answers.

### 7. More Context Is Not Always Better
- Compare answers using all five policies and POL-01 only.
- Observe how additional or incorrect context can affect LLM responses.

## Key Learnings
- Understanding the basic RAG workflow.
- Understanding document chunking and embeddings.
- Difference between keyword and vector retrieval.
- Importance of relevant context in answer generation.
- Understanding the limitations of LLM responses.

## File Structure
```text
DAY-03/
│
├── README.md
└── sessions_3_rag.ipynb
```

## How to Run
1. Open the notebook in Google Colab.
2. Run the cells in sequential order.
3. Install the required libraries when prompted.
4. Load the Qwen and MiniLM models.
5. Execute the practical exercises and observe the outputs.

## Conclusion
This practical helped in understanding how Retrieval-Augmented Generation combines information retrieval with LLM-based answer generation and why relevant evidence is important for producing reliable responses.