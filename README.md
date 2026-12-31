# AI Research Intelligence Agent for Business Insight Translation
 
---
 
### 👥 **Team Members**
 
| Name             | GitHub Handle   | Contribution                                                                 |
|------------------|-----------------|------------------------------------------------------------------------------|
| Sidney Wai       | @sidesbutgithub | Backend, Data Preparation, Pipeline Engineering                              |
| Caitlyn Kim      | @caitlynahrikim | Exploratory Data Analysis (EDA), Dataset Documentation, Prompt Engineering   |
| Arjun Haldiya    | @ArjunHaldiya   | Model Development, Prompt Engineering                                        |
| Chris Baffour    | @ChrisBaffour   | Frontend, Ideation                                                           |
 
---
 
## 🎯 **Project Highlights**
 
- Developed a Retrieval Augmented Generation (RAG) tool using Langchain and Streamlit to synthesize business insights from AI research papers
- Found the right evidence in the top 5 results for all 15 benchmark questions, with a 0.90 MRR (Mean Reciprocal Rank)
- Summarized paper insights with citations to allow for human-in-loop review and accountability
- Generated actionable business plans to inform business decisions at KPMG
- Made chain components fully interchangeable to allow for easy scaling or adaptation as specific business needs vary
 
---
 
## 👩🏽‍💻 **Setup and Installation**
 
### 1. Installation
Clone the repository
```
git clone https://github.com/caitlynahrikim/Break-Through-Tech-KPMG-1A.git KPMG-AI-Agent
```
### 2. Install dependencies
Create and activate virtual environment to store dependencies (activate command may differ with python version)  
You will have to reactivate the virtual environment whenever you want to run the project
```
python -m venv ./.venv

# Mac or Linux
source ./.venv/bin/activate

# Windows (Git Bash)
source ./.venv/Scripts/activate
```
Install project dependencies
```
pip install -r requirements.txt
```

### 3. Download the research papers
The papers belong to their authors, so they are not included in this repo. Download these five PDFs and save them in a folder named `data` in the root of the project. Keep the arXiv ID at the start of each file name (e.g. `2608.20316v1.pdf`).

- [Pandora's AI Model Routing Box](https://arxiv.org/pdf/2608.20316v1)
- [AI4AI-Bench](https://arxiv.org/pdf/2608.20318v1)
- [Inducing Task Models from Computer-Use Traces](https://arxiv.org/pdf/2608.20319v1)
- [An Agentic Approach for Active Data Collection](https://arxiv.org/pdf/2608.20320v1)
- [G-CARL](https://arxiv.org/pdf/2608.20331v1)

### 4. Setting up environment variables
Create a file named `.env`, add a Google API key in the file as `GOOGLE_API_KEY=<your api key>`

### 5. Running the web app
The project has been designed to run locally on a uvicorn server using streamlit, run the following command in terminal from root dir of project.
```
streamlit run notebooks/app.py
```

### 6. Running evaluation pipeline (Optional)
Run these commands from the root directory of the project. Results are saved in the `eval/` folder.
 
**Retrieval** (fast, no LLM needed):
```
python notebooks/evaluate.py retrieval
```
**Generation** (slower, uses a small local model through [Ollama](https://ollama.com)):
```
ollama pull qwen2.5:3b
python notebooks/evaluate.py generation
```
Saved answers in `eval/cache.json` are reused. Delete that file if you want to generate new ones.
 
---
 
## 🏗️ **Project Overview**
 
### About the program
This project was built for the Fall 2026 Break Through Tech AI Studio, where student teams work with a host company on a real AI problem. Our host company was KPMG, which provides audit, tax, and advisory services.
 
### Objective and scope
KPMG asked us to build a tool that finds relevant AI research, summarizes it, and explains what it could mean for a business. A user types a question in plain English and gets back:
 
- A short technical summary with citations
- A business brief covering what it is, why it matters, business implications, risks and limits, and a suggested next step
- A list of the papers used, so a person can check the answer
 
This is a prototype. It uses only public research, and its answers should be reviewed by a person before they are used for decisions or shared with clients.
 
### Why it matters
New AI research comes out faster than most teams can read it, and papers are often written for other researchers. This makes it hard for business teams to know which findings matter to them. Our tool is meant to shorten the first step of finding and understanding a paper, while keeping the sources visible so people can decide what to trust.
 
![Screenshot of the web app showing a business brief next to its sources](docs/image.png)
  
---
 
## 📊 **Data Exploration**
 
### Dataset
 
| | |
|---|---|
| **Origin** | 5 arXiv research preprints (IDs 2608.20316v1 to 2608.20331v1) provided by KPMG. We chose to prove the method on a small corpus first, then scale. |
| **Format and size** | PDF, 13.6 MB, 104 pages, about 382,000 characters (about 60,000 words) |
| **Type** | Unstructured scientific text: abstracts, methods, results, equations, tables |
| **Topics** | Model routing, agent benchmarking, task-model induction, travel behavior modeling, medical reward learning |
| **Scope** | Public research only. No PII, client, or internal data. |
 
<img width="1760" height="704" alt="corpus_profile" src="https://github.com/user-attachments/assets/9b119b0e-2776-4af5-8a72-e0ada75d044d" />
 
### Preprocessing approach
 
- **Parsing and metadata:** We extract text page by page, so every chunk keeps its paper ID and page number for citations such as `[2608.20316v1 p.3]`. We also checked the average length of standard research sections (Methods, Results, Limitations) to guide chunk design.
- **Fixing vanishing spaces:** The default PDF extraction merged adjacent words in several papers. Loosening the word-spacing setting (`x_tolerance` from 3 to 1.5) restored normal spacing.
- **Chunking:** Final setting: fixed 1,000-character chunks with 200 overlap, which gives 499 chunks (485 before the spacing fix). We also tried section-aware splitting on common headings (Introduction, Conclusion) and sentence-based splitting. Neither beat fixed windows, and 500-character chunks were clearly worse (MRR 0.74 vs 0.90).
- **Indexing:** Chunks are embedded with `all-MiniLM-L6-v2` and stored in ChromaDB, which also keeps the metadata tags.
 
<img width="1200" height="704" alt="extraction_fix" src="https://github.com/user-attachments/assets/6d10a96d-4d6f-4678-a918-26ed60fab45e" />
 
 
### Insights from EDA
 
- **Unstructured text is messy:** Word merging varied a lot by paper, with average token length as high as 9.3 characters before the fix, against about 5 afterward.
- **Cleaner text helped generation:** Mean LLM-judge faithfulness rose from 2.93 to 3.93 (1 to 5) after the fix. This comes from a small, noisy judge and a single run, so treat it as encouraging, not confirmed.
- **Papers are uneven in length:** They range from 9 pages (65 chunks) to 28 pages (121 chunks), so some papers contribute far more chunks to the index.
- **The papers are topically distinct:** The right paper is easy to find, so document-level recall hit 100% for every configuration. A stricter chunk-level check (the passage must come from the right paper and contain a key phrase) was needed to compare settings.
 
 
### Challenges and assumptions
 
- **Small corpus:** Five papers means results are indicative, not statistically robust. Scaling is listed under Next Steps.
- **Topic coverage:** Some of our 25 persona questions (for example RAG chunking and reranking) fall outside the five papers' topics, so we expect the tool to correctly answer "Not found" for them.
- **Text only:** Equations, tables, and figures are flattened to plain text.
- **Preprints:** arXiv papers are not necessarily peer reviewed, so findings should be framed as early research.
 
*Reproduce with `notebooks/data_ingestion.py`. Full details are in [`docs/evaluation_findings.md`](docs/evaluation_findings.md).*
 
---
 
## 🧠 **Model Development**
 
### How it works
 
1. **Find:** The user's question is compared with every chunk of text, and the 20 closest matches are pulled from ChromaDB.
2. **Rerank:** A second model reads the question next to each match and keeps the best 4.
3. **Summarize:** An LLM writes a technical summary using only those 4 chunks. If they don't answer the question, it is told to reply "Not found in the provided sources."
4. **Translate:** The LLM rewrites the summary as a business brief.
 
### Models used
 
| Step | Model | Why we chose it |
|---|---|---|
| **Embeddings** | `all-MiniLM-L6-v2` | Tied with `bge-small-en-v1.5` once reranking was added |
| **Reranking** | `ms-marco-MiniLM-L-6-v2` | Gave the biggest improvement in our retrieval tests |
| **Writing (web app)** | Gemini 3.5 Flash-Lite | Runs through an API, so users don't need to host a model |
| **Writing (evaluation)** | `qwen2.5:3b` | Small, free, and runs locally, so tests are easy to repeat |
 
We did not train or fine-tune any models. We improved the tool by testing different settings and prompts. The temperature is set to 0.1 to keep answers focused and consistent.
 
### Prompt versions
We wrote three prompts for the business brief:
 
- **v1 (plain):** Rewrites the summary for a non-technical reader
- **v2 (advisor):** Acts as a KPMG technology advisor and fills in five set sections. This is the default in the app.
- **v3 (example):** Same as v2, plus one sample answer to copy the style from
 
### How we tested
Our benchmark has 18 questions: 15 about the five papers (3 per paper) and 3 unrelated ones that the tool should refuse to answer. Our starting point was MiniLM with no reranking.
 
| Metric | What it tells us |
|---|---|
| **Evidence@k** | How often the top k chunks include one from the right paper that contains a key phrase |
| **MRR** | How close to the top the first useful chunk is (1.0 means always first) |
| **Citation validity** | How many citations point to a page that was actually retrieved |
| **Faithfulness (1 to 5)** | How well the summary is supported by the retrieved text, scored by an LLM |
 
---
 
## 📈 **Results & Key Findings**
 
### Finding the right text
 
| Setup (15 questions) | Evidence@1 | Evidence@5 | MRR |
|---|---|---|---|
| MiniLM (starting point) | 0.67 | 0.93 | 0.76 |
| bge-small | 0.73 | 0.93 | 0.83 |
| MiniLM + reranking | 0.87 | 1.00 | 0.93 |
| bge-small + reranking | 0.87 | 1.00 | 0.93 |
| **MiniLM + reranking, after the text spacing fix (final)** | **0.80** | **1.00** | **0.90** |
 
- **Reranking helped the most.** It raised MRR from 0.76 to 0.93.
- **The final setup scored slightly lower than before the spacing fix.** The difference is one question out of 15. We kept the fix because the text was cleaner and the summaries scored higher.
 
### Writing the answer
 
| Check | Result |
|---|---|
| Top chunk came from the right paper | 15 of 15 |
| Unrelated questions correctly refused | 3 of 3 |
| Average faithfulness score | 3.93 out of 5 |
| Summaries scoring 4 or higher | 10 of 15 |
| Citation validity in summaries | 0.88 |
 
### Comparing the business prompts
 
| Prompt | Briefs with a citation, before | Briefs with a citation, after | Sections completed, after |
|---|---|---|---|
| v1 (plain) | 40% | 93% | Not applicable |
| v2 (advisor) | 0% | 100% | 93% |
| v3 (example) | 100% | 100% | 99% |
 
"Before" and "after" refer to our citation fix. At first, v2 ignored the instruction to cite its sources. We fixed this by giving the prompt a list of allowed citations, retrying once if none were used, and adding a sources line as a backup.
 
### What we learned
 
- **A citation does not prove a claim is true.** It shows where to look, and a few citations pointed to pages that were not actually retrieved.
- **Risks need human review.** The small model sometimes made up general risks that were not in the paper.
- **Results varied by paper.** Average faithfulness ranged from 2.67 (model routing) to 5.00 (task-model induction), with only 3 questions per paper.
 
### Limits of our evaluation
 
- **The web app was not scored separately.** These results come from our evaluation pipeline, which uses `qwen2.5:3b`. The web app uses Gemini and splits and cites text slightly differently, so its results may differ.
- **The faithfulness score is a rough signal.** The same small model wrote and graded the summaries.
- **We don't have human ratings yet.** Accuracy, clarity, and business usefulness still need to be scored by people.
 
---
 
## 🚀 **Next Steps**
 
 
Future iterations of our RAG prototype can be developed in the following areas to build on our current prototype and prepare it for wider enterprise deployment at KPMG:
 
- **Scale to More Sources:** Increase the number of papers in the knowledge base from the initial 5 arXiv papers to larger research repositories, internal KPMG whitepapers, and automated feeds of newly published AI literature.
- **Additional User Personas & Prompt Variants:** Add custom prompt templates and output formats for various KPMG user personas (e.g., tax, audit, risk & compliance, sector-specific consulting teams).
- **Automated Critic Loops:** Add a second LLM to review the briefing that has been generated and provide the user with feedback on whether it is accurate, complete, and follows KPMG guidelines.
- **More Advanced Generation Models & Deployment Options:** Compare larger frontier models with smaller local models, and explore the tradeoff between cloud deployment and self-hosted deployment, considering inference speed, cost, and enterprise data privacy.
- **Frontend & Feedback Integration:** Integrate the Human-in-the-Loop review sliders from the Streamlit dashboard with persistent storage (`results.csv`) for continued evaluation tracking, and display complete retrieved chunk excerpts within the audit trail expanders.
 
---
 
## 📝 **License**
 
The original code and documentation in this repository are licensed under the [MIT License](LICENSE).
 
The license does not cover third-party materials:
- The arXiv papers used in this project are not included in this repo. They belong to their authors and keep their original licenses.
- The project materials in `resources/`, `Challenge-Project-Overview.md`, and `Getting-Started-for-Fellows.md` belong to their respective owners.
- KPMG and Break Through Tech names and logos may not be used without permission.
 
---
 
## ☺️ **Acknowledgements**
 
Thank you to our challenge advisor, Christopher Jambor, and studio coach, Alexandra Ladyzhensky, throughout this project! We are truly grateful to have been given this opportunity!
 
