
This project was developed as my diploma thesis for the Department of Computer Engineering & Informatics (CEID) at the University of Patras.

The goal of this thesis is to create a **verified Question & Answer dataset** using techniques such as:

* Query Expansion
* Retrieval-Augmented Generation (RAG)
* Context grounding
* Answer verification and pruning

The project addresses one of the most serious problems in Large Language Models (LLMs): **hallucinations**.

---

# Overview

Modern LLMs can generate convincing questions and answers from text passages, but they are not always factually correct. Even when the generated content appears realistic, there is always a risk that:

* the question is not truly grounded in the source passage,
* the answer cannot actually be found in the original text,
* or the model invents information entirely.

This project demonstrates that we should **not blindly trust LLM-generated datasets** without verification.

To solve this problem, this pipeline verifies **both the generated questions and their answers** before including them in the final dataset.

The result is a fully grounded and validated Q/A dataset where every accepted question and answer pair can be traced back to the original passages.

---

# What This Project Does

The pipeline:

1. Generates draft questions using an LLM
2. Retrieves relevant context passages using BM25 retrieval
3. Grounds and validates generated questions against retrieved context
4. Removes weak or hallucinated answers
5. Attempts to salvage partially valid questions
6. Produces a final verified dataset of grounded Q/A pairs

Something imporant to note, is that the dataset used to generate the questions is of a common theme (medical data). The BM25 retrieval searches for relevant passages in all of the data and not only the passage used to generate the draft question. This ensures that a broader knowledge base is used to answer a question.

The project also includes an interactive quiz application where users can answer generated questions.

User answers are evaluated using similarity-based metrics against the verified model-generated answers.

---

# Key Contribution

The main contribution of this work is proving that:

> Automatic Q/A generation systems must verify both questions and answers in order to avoid hallucinations and ensure factual grounding.

Without verification, generated datasets may contain fabricated or misleading information.

With the proposed pipeline, the final dataset contains:

* grounded questions,
* verified answers,
* and no hallucinated content.

Some generated questions are rejected because:

* their answers do not exist in the original passages,
* or the answers are too ambiguous or difficult to identify reliably.

This filtering process improves the final dataset quality significantly.

---

# Evaluation

The system is evaluated using:

* Human evaluation
* Similarity metrics for answer comparison

The evaluation demonstrates that the final dataset consists entirely of real, grounded, and verifiable Q/A pairs derived from the source passages.

---

# Tech Stack

* Python
* Ollama
* Llama 3.1
* BM25 Retrieval
* Streamlit

---

# Requirements

## Install Python Dependencies

```bash
pip install rank_bm25 nltk pandas requests streamlit
```

## Install Ollama

Download and install Ollama from:

```bash
https://ollama.com
```

Then pull the required model:

```bash
ollama pull llama3.1
```

---

# Pipeline Execution

## 1. Generate Draft Questions From Given Dataset

```bash
python scripts/gen_questions_ollama.py \
  --input data/raw/cf_passages.csv \
  --input-col passage \
  --model llama3.1 \
  --out data/processed/cf_drafts.jsonl \
  --num 2
```

## 2. Retrieve Relevant Context with BM25

```bash
python scripts/bm25_retrieval.py \
  --passages data/raw/cf_passages.csv \
  --drafts data/processed/cf_drafts.jsonl \
  --out data/processed/cf_drafts_with_ctx.jsonl \
  --k 5
```

## 3. Ground and Verify Questions

```bash
python scripts/ground_questions.py \
  --in data/processed/cf_drafts_with_ctx.jsonl \
  --out data/processed/cf_grounded.jsonl \
  --model llama3.1 \
  --maxctx 5
```

## 4. Prune Long Answers

```bash
python scripts/prune_answers.py \
  --in data/processed/cf_grounded.jsonl \
  --out data/processed/cf_grounded_pruned.jsonl \
  --model llama3.1 \
  --max_chars 140 \
  --checkpoint 10
```

## 5. Salvage Recoverable Questions (which previous steps might have missed)

```bash
python scripts/salvage_unanswerablev4.py \
  --in data/processed/cf_grounded_pruned.jsonl \
  --passages data/raw/cf_passages.csv \
  --out data/final/cf_grounded_pruned_salvagedv4.jsonl \
  --max_chars 140 \
  --topn 4 \
  --checkpoint 10
```

## 6. Evaluate Results

```bash
python evaluation/evaluate_qas.py \
  --human evaluation/my-evaluations.txt \
  --model data/final/cf_grounded_pruned_salvagedv4.jsonl \
  --out evaluation/qa_eval_metrics.csv
```

---

# Running the Quiz Application

Launch the Streamlit quiz interface:

```bash
streamlit run app/quiz_gen.py
```

---

# Final Result

The final output of this project is:

* A verified Q/A dataset
* Grounded question-answer pairs
* Reduced hallucination risk
* An automated evaluation pipeline
* An interactive quiz application

This work demonstrates that reliable automated Q/A generation is possible only when verification and grounding are treated as core components of the pipeline.

---
  
