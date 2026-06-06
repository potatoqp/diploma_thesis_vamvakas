This project is my diploma thesis to graduate from CEID Upatras. The point of the project was to create a verified dataset of questions and answers, using techniques like query expansion and Retrieval-Augmented Generation, to avoid the common and serious problem of hallucinations in LLMs. The final product is an interactive quiz app with questions produced from the developed pipeline, that the user can answer. The answers are graded based on their similarity (using common evaluation metrics) to the answers that the model gave. What is achieved is a complete set of verified questions and verified answers. The point this project proves is that we should  not blidly trust the LLM to produce questions based on given passages, because there is always the danger of hallucinations. It is important to verify both the questions and the answers to make sure that the final dataset is valid, and grounded to the facts presented in the passages that were used to create the questions and produce their answers. Only then will we be able to truly automate, without risks, a Q/A system using LLMs.

This work is evaluated, using mainly human evaluation and some similarity metrics. Some questions whose answers were not in the original passages are rejected by the pipeline and some others whose answers were not easy to identify were also rejected. The final result is a dataset that is clear of hallucinations and cotains 100% real questions and answers that anyone can find in said passages.




# Requirements:

python

ollama (ollama pull llama3.1)

pip install rank_bm25 nltk, pandas, requests, streamlit


# Run commands:

python scripts/gen_questions_ollama.py --input data/raw/cf_passages.csv --input-col passage --model llama3.1 --out data/processed/cf_drafts.jsonl --num 2

python scripts/bm25_retrieval.py --passages data/raw/cf_passages.csv --drafts data/processed/cf_drafts.jsonl --out data/processed/cf_drafts_with_ctx.jsonl --k 5

python scripts/ground_questions.py --in data/processed/cf_drafts_with_ctx.jsonl --out data/processed/cf_grounded.jsonl --model llama3.1 --maxctx 5

python scripts/prune_answers.py --in data/processed/cf_grounded.jsonl --out data/processed/cf_grounded_pruned.jsonl --model llama3.1 --max_chars 140 --checkpoint 10

python scripts/salvage_unanswerablev4.py --in data/processed/cf_grounded_pruned.jsonl --passages data/raw/cf_passages.csv --out data/final/cf_grounded_pruned_salvagedv4.jsonl --max_chars 140 --topn 4 --checkpoint 10

python evaluation/evaluate_qas.py --human evaluation/my-evaluations.txt --model data/final/cf_grounded_pruned_salvagedv4.jsonl --out evaluation/qa_eval_metrics.csv

streamlit run app/quiz_gen.py   
