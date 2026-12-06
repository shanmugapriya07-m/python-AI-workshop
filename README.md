# AI & LLM Training Exercises

This repository contains the practical exercises completed during Day 01 and Day 02 of AI & LLM Training, covering Python environment setup, Groq API integration, local LLM execution using Ollama, support-ticket classification, prompt comparison, and JSON output evaluation.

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
└── Day2/
    ├── Support-Ticket-Classifier/
    │   ├── 01_Test-Tickets/
    │   │   └── test_tickets.md
    │   │
    │   ├── 02_Prompt-Comparison/
    │   │   ├── zero_shot.txt
    │   │   ├── few_shot.txt
    │   │   └── comparison_results.md
    │   │
    │   └── 03_JSON-Testing/
    │       ├── json_prompt.json
    │       ├── json_output.json
    │       └── validation_results.md
    │
    └── 04_Final-Report.md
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

## Overall Learning Outcome

Developed practical knowledge of AI and Large Language Models through API integration, local model execution, prompt engineering, support-ticket classification, and structured output evaluation.
