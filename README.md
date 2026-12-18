# Vedliai-student-chatbot-prompts: 
How children talk to educational chatbots – analysis code

Python code for the analyses reported in:

Gulbahar, Y., Azimzade, A., & Stumbrienė, D. *How children talk to educational chatbots: A preliminary descriptive framework for analyzing student–AI prompts in Grades 1–8 informatics education.* Informatics in Education.

## About the study

The study describes how Grade 1–8 learners write prompts to the chatbot of the Vedliai informatics platform in Lithuania. The corpus contains 39,524 student prompts in 10,088 chats from 26 courses, after removing within-chat duplicates from the original 51,935 messages. Prompts are compared across grades and two grade bands (Grades 1–4 and 5–8) along seven research questions. The results form the basis of the Preliminary Descriptive Student–Chatbot Interaction Analysis Framework (PD-SCIAF), which has three dimensions: conversational mechanics, instructional-cognitive alignment and relational-affective posture.

## Contents

| File | Description |
|---|---|
| `Vedliai_prompt_analysis.ipynb` | Data cleaning and all analyses (RQ1–RQ7), figures and appendix tables |
| `README.md` | This file |

The notebook follows the order of the paper:

1. **Data cleaning**: removal of within-chat duplicates; correction of untranslated Lithuanian words; flagging of spam prompts and pasted chatbot refusals; text preprocessing (lowercasing, stopword removal, lemmatization).
2. **RQ1 – Interaction volume and red flags**: prompts and chats per grade; prompts per chat (Kruskal–Wallis, ε²); share of prompts that received the chatbot's refusal reply (chi-square, Cramér's V; chat-level check); red flags by chatbot model (GPT-4o, GPT-4o-mini).
3. **RQ2 – Prompt length**: content words per prompt (Spearman's ρ); check on the original Lithuanian prompts; checks within Scratch I and without Python courses.
4. **RQ3 – Bigrams**: most frequent bigrams overall and by grade, per 1,000 prompts and number of chats.
5. **RQ4 – Bloom's revised taxonomy**: main verb per prompt (spaCy); general and programming-context Bloom dictionaries; agreement with two human coders (Cohen's κ); precision and recall; Bloom levels by grade and course.
6. **RQ5 – Topics**: LDA topic modelling (scikit-learn); choice of the number of topics with c_v coherence (Gensim); grade × topic table.
7. **RQ6 – Emotional expression**: rule-based lexicon of explicit expressions in six families (bonding, praise, play, criticism, offensive language, distress) plus emojis; comparison by grade, grade band, chat and course type.
8. **RQ7 – Relational posture**: five keyword indicators (peer-like address, social framing, utility-like/functional wording, concept/information questions, debugging talk); comparison by grade band and without Python courses.
9. **Appendix tables**: emotional expressions by grade (Table A2), prompt excerpts and examples of refused prompts (Tables A3, A3b), courses by grade (Table A4).

## Data

The interaction logs come from the Vedliai platform and contain prompts written by children. To protect the students, the data are not publicly shared. Requests for data access should be addressed to the corresponding author.

## Requirements

Python 3.13 (Google Colab) with:

- pandas 2.2.3
- numpy 2.4.6
- SciPy 1.16.3
- scikit-learn 1.6.1
- Gensim 4.4.0
- NLTK 3.10.4
- spaCy 3.8.18 (English model `en_core_web_sm`)
- matplotlib, seaborn, openpyxl

## How to run

The data are not included in this repository (see Data). Researchers who receive access to the data, or who want to apply the code to their own chatbot logs, can run the notebook as follows:

1. Open `Vedliai_prompt_analysis.ipynb` in Google Colab.
2. Upload the data file (Excel, sheet `FINAL`) to the Colab session. The code expects one row per student message with the columns `Chat ID`, `Message Date`, `Students Age` (grade), `Question` (original prompt), `Question_eng` (English translation), `Red Flag` (1 = chatbot refusal), `Course Name` and `Model`.
3. Run all cells from the top (**Runtime → Run all**). The cells depend on each other, so they should be run in order.
Random seeds are fixed (e.g., `random_state = 42` for LDA and sampling), and topic coherence is computed with `processes = 1`, so the results are reproducible.

## Citation

If you use this code, please cite the article above.

## Contact

Aydan Azimzade, Teachers College, Columbia University – aa5818@tc.columbia.edu
