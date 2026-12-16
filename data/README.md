# Project data

| Folder | File | Rows | Use | Source | Notes |
|---|---|---|---|---|---|
| 1_language_id | franco_lid_words.csv | 29,810 tokens | word-level LID | github.com/HaifaCLG/Arabizi (Shehadi & Wintner, WANLP 2022) | Tags mapped: Arabizi+Arabic -> Arabic; French, Shared, Other -> Other. No license stated. Cite the paper. |
| 2_sentiment | SESA-CSD_Train/Test.csv | 800 / 200 | sentiment | downloaded by the team | Arabic-English, no Franco. |
| 2_sentiment | franco_egyptian_synthetic.csv | 666 | sentiment on Franco | github.com/nancyahmed114/Egyptian-Arabizi-Sentiment-Analysis | LLM-generated. No license found. Repo README says 519 rows; the file has 666. Disclose in the report. |
| 3_franco_normalization | train.tsv / test.tsv | 8,562 / 76 | Franco -> Arabic pairs | github.com/BackendNeuron/egyptian-arabizi-franco (MIT) | Mix of hand-written, template and generated spelling variants; single words and phrases. |
| 4_self_annotated | sentences.csv, tokens.csv | empty | required by the project | the team | Fill in by hand. |
