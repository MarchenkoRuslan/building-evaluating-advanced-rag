# Building and Evaluating Advanced RAG Applications

Completed notebook work for the [DeepLearning.AI course](https://www.deeplearning.ai/short-courses/building-evaluating-advanced-rag/). All four lessons contain saved execution outputs from the hosted course labs. Open the notebooks to inspect the responses and evaluation tables; no local Python installation or live dashboard is needed to review them.

| Notebook | Saved evidence |
| --- | --- |
| [1. Advanced RAG pipeline](./L1-Advanced_RAG_Pipeline.ipynb) | Baseline, sentence-window, and auto-merging queries; original TruLens snapshots preserved. |
| [2. RAG triad of metrics](./L2-RAG_Triad_of_metrics.ipynb) | All three metrics populated for all 11 questions, with full responses and a final leaderboard. |
| [3. Sentence-window retrieval](./L3-Sentence_window_retrieval.ipynb) | Parsing, context replacement, reranking, and a saved window-size comparison: 1 question per engine, 2 fully scored records. |
| [4. Auto-merging retrieval](./L4-Auto-merging_Retrieval.ipynb) | Hierarchical retrieval and a saved two-level/three-level comparison: 24 questions per engine, 48 fully scored records. |

## Observed results

The following are the original Lesson 1 snapshots, not a new pooled benchmark:

| Lesson 1 engine (10 questions + 1 own) | Answer Relevance | Context Relevance | Groundedness |
| --- | --- | --- | --- |
| Sentence window | 0.925 | 0.560 | 0.801 |
| Auto-merging | 0.917 | 0.717 | 0.850 |

Final, complete evaluations for Lessons 2-4:

| Lesson / configuration | Questions per engine | Answer Relevance | Context Relevance | Groundedness |
| --- | ---: | ---: | ---: | ---: |
| L2: sentence window | 11 | 0.936364 | 0.713636 | 0.875076 |
| L3: window size 1 | 1 | 1.000000 | 0.300000 | 0.571429 |
| L3: window size 3 | 1 | 1.000000 | 1.000000 | 0.950000 |
| L4: two levels `[2048, 512]` | 24 | 0.987500 | 0.453472 | 0.834492 |
| L4: three levels `[2048, 512, 128]` | 24 | 0.987500 | 0.386250 | 0.832446 |

### Conclusions and limitations

- **L1:** The saved auto-merging snapshot has higher context relevance and groundedness than sentence-window retrieval, with slightly lower answer relevance. These snapshots alone do not establish a general winner.
- **L2:** High answer relevance does not imply that every claim is grounded or that every retrieved passage is relevant. The triad measures distinct aspects of the pipeline.
- **L3:** Window size 3 supplied more relevant context and better grounding on the classroom's single evaluation question. This is a demonstration, not enough evidence to choose a production setting.
- **L4:** On the same 24 questions, both hierarchies have equal mean answer relevance. Two levels have higher context relevance and very similar groundedness. Three levels have a lower TruLens-reported mean `total_cost` per record (0.002142 versus 0.003960); this is not a statement about total billed evaluation costs.
- Question sets differ between lessons. Do not compare their averages as a controlled cross-lesson benchmark. LLM-based judgments are estimates and may vary between runs.

## Evaluation completeness

The final cells in Lessons 2-4 wait up to five minutes for asynchronous feedback. They verify the exact question multiset for each engine, reject missing or duplicate runs, require all three scores, and check that every score is between 0 and 1. Missing feedback raises an explicit error rather than producing a misleading final average.

Successful checks are saved in the notebooks: **11 records** in L2, **2 records** in L3, and **48 records** in L4. Earlier tables are intermediate snapshots; the final section is the authoritative comparison. Optional dashboard cells are not required for the static results; they were skipped in the new L3 run.

## Running the notebooks

Use the course classroom, which supplies the helpers, data, and lesson environment. No new local environment is required.

1. Use the lesson's existing Jupyter kernel. These notebooks use the course-era `llama_index.ServiceContext` and `trulens_eval` APIs, not the latest package APIs.
2. Keep the notebook in its lesson directory alongside the following classroom inputs. They are deliberately not redistributed in this repository:

   | Input to place beside the notebooks | Used by |
   | --- | --- |
   | `utils.py` (the course helper) | All four lessons |
   | `eBook-How-to-Build-a-Career-in-AI.pdf` | All four lessons |
   | `eval_questions.txt` | Lessons 1 and 2 |
   | `generated_questions.text` (not `.txt`) | Lessons 3 and 4 |

3. Use the classroom's configured model access. The code requests `gpt-3.5-turbo`, `BAAI/bge-small-en-v1.5` embeddings, and `BAAI/bge-reranker-base`. Never paste a key into a notebook. Running evaluation again makes additional model calls.
4. For a fresh run, execute the lesson from top to bottom, including its final completeness check. The lessons call `reset_database()`, so save any results you need before restarting an evaluation. If you only need to refresh completed feedback, rerun the final check in the existing session **without resetting the database or rerunning the query loop**.
5. Save and download the notebook with outputs. A hosted dashboard URL is temporary and is not a substitute for saved tables.

## Submission

This repository contains the four executed notebooks and this README. Course inputs, generated indexes, credentials, and TruLens databases are excluded from Git. Share only material you are permitted to redistribute.

**Submission URL:** https://github.com/MarchenkoRuslan/building-evaluating-advanced-rag

Open the notebook links above to review the saved outputs. Publication of these materials does not itself grant course approval.
