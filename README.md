# AI & LLM Training Exercises

This repository contains the practical exercises completed during Day 01, Day 02, and Day 03 of AI & LLM Training. It covers Python environment setup, Groq API integration, local LLM execution using Ollama, support-ticket classification, prompt engineering, JSON output evaluation, and Retrieval-Augmented Generation (RAG).

## Repository Structure

```text
python-AI-workshop/
│
├── Day1/
│   ├── Groq_Chat/
│   ├── Groq_Demo/
│   ├── Groq_Message_Response/
│   ├── Ollama_windows_setup/
│   └── Request_API/
│
├── Day2/
│   ├── Support-Ticket-Classifier/
│   │   ├── 01_Test-Tickets/
│   │   │   └── test_tickets.md
│   │   │
│   │   ├── 02_Prompt-Comparison/
│   │   │   ├── zero_shot.txt
│   │   │   ├── few_shot.txt
│   │   │   └── comparison_results.md
│   │   │
│   │   └── 03_JSON-Testing/
│   │       ├── json_prompt.json
│   │       ├── json_output.json
│   │       └── validation_results.md
│   │
│   └── 04_Final-Report.md
│
└── Day3/
    └── sessions_3_rag.ipynb
```

---

# DAY 01 – Environment Setup, Groq API & Ollama

This day covers Python environment setup, Groq API integration, and local LLM execution using Ollama.

## 1. Python Environment Setup
- Created and configured a Python virtual environment.
- Installed the required Python packages for API integration.

## 2. Groq API Exercises
- **Groq_Demo:** Tested basic AI prompt execution.
- **Groq_Message_Response:** Practiced system prompts and AI-generated responses.
- **Groq_Chat:** Implemented interactive AI conversations.
- **Request_API:** Tested API requests using Python.

## 3. Local Ollama Setup
- Installed Ollama on Windows.
- Downloaded and ran the Llama 3.2 model locally.
- Tested interactive chat and single-prompt execution.
- Generated responses using the local LLM.
- Tested REST API communication using PowerShell.

## Technologies Used
- Python
- Groq API
- Ollama
- Llama 3.2
- Windows PowerShell
- REST API

## Learning Outcome

Gained practical experience in Python-based AI applications, API integration, prompt execution, and running a local Large Language Model using Ollama.

---

# DAY 02 – Support Ticket Classifier

This day focuses on testing a support-ticket classification model using Zero-Shot, Few-Shot, and JSON prompting techniques.

## 1. Support Ticket Creation
- Created five fictional customer support tickets.
- Assigned expected labels manually before running the model.
- Prepared tickets for classification testing.

## 2. Prompt Comparison
- Created a Zero-Shot prompt without examples.
- Created a Few-Shot prompt with examples.
- Tested both prompts using the same five tickets.
- Compared the classification results and routing accuracy.

## 3. JSON Output Testing
- Converted one prompt into a JSON template.
- Reran all five test tickets using the JSON prompt.
- Checked the validity of the generated JSON responses.
- Calculated the valid JSON response score out of five.

## 4. Final Evaluation
- Submitted both Zero-Shot and Few-Shot prompts.
- Compared both routing scores.
- Calculated the JSON validity score.
- Identified one limitation of the classifier.

## Technologies Used
- Ollama (if used for execution)
- Large Language Model (LLM)
- Prompt Engineering
- JSON

## Learning Outcome

Gained practical experience in support-ticket classification, Zero-Shot and Few-Shot prompting, structured JSON generation, and evaluating LLM classification accuracy and output validity.

---

# DAY 03 – Retrieval-Augmented Generation (RAG)

This day focuses on implementing and evaluating a Retrieval-Augmented Generation (RAG) system using a Large Language Model and document retrieval techniques.

## 1. LLM and Embedding Model Setup
- Loaded the Qwen 1.5B language model.
- Used the MiniLM embedding model for generating text embeddings.
- Prepared policy documents for retrieval and question answering.

## 2. Document Chunking
- Split policy documents into smaller text chunks.
- Prepared policy chunks for efficient information retrieval.

## 3. Retrieval Techniques
- Implemented Keyword Retrieval.
- Implemented Vector Search using embeddings.
- Compared retrieved policy documents using customer support questions.
- Checked whether the expected policy was present in the retrieved results.

## 4. RAG Answer Generation
- Generated answers using retrieved policy information.
- Compared answers from Keyword and Vector Retrieval.
- Examined how retrieved evidence influences LLM responses.

## 5. TOP_K Comparison
- Tested different TOP_K values (1 and 2).
- Enabled evidence display using SHOW_EVIDENCE.
- Compared retrieval results and supporting policy passages.

## 6. More Context Is Not Always Better
- Compared responses using all five policy documents and POL-01 only.
- Examined the effect of additional context on answer generation.
- Observed the limitations of LLM responses even when relevant evidence was retrieved.

## Technologies Used
- Python
- Google Colab
- Qwen 1.5B
- MiniLM
- Sentence Transformers
- Embeddings
- Keyword Retrieval
- Vector Search
- Retrieval-Augmented Generation (RAG)

## Learning Outcome

Gained practical experience in document chunking, text embeddings, keyword-based retrieval, vector search, RAG implementation, evidence-based question answering, and evaluating retrieval and generation limitations.

---

# Overall Learning Outcome

Developed practical knowledge of Artificial Intelligence and Large Language Models through:

- Python environment setup and API integration.
- Running local LLMs using Ollama.
- Prompt engineering and support-ticket classification.
- Zero-Shot and Few-Shot prompt comparison.
- Structured JSON generation and validation.
- Document chunking and text embeddings.
- Keyword Retrieval and Vector Search.
- Retrieval-Augmented Generation (RAG) implementation and evaluation.

**This repository demonstrates hands-on learning and practical experimentation with AI, LLMs, prompt engineering, and RAG techniques.**
