# From Prompting to Agents: Evaluating LLM Pipelines

This project evaluates and compares three LLM pipelines: **Direct Invocation**, **RAG**, and **Agentic** workflows, using the SQUAD 2.0 dataset.

## 📊 Key Findings (from Report)
* **Direct API:** Cheapest (~612 tokens/query) but highly unreliable (high variance).
* **RAG & Agent:** Higher cost (~1600 tokens/query) but established a consistent "performance floor."
* **Conclusion:** For extractive Q&A, RAG performs identically to Agents but with less complexity.

## 🚀 How to Run
1.  **Clone the repo:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/LLM-Pipeline-Evaluation.git](https://github.com/YOUR_USERNAME/LLM-Pipeline-Evaluation.git)
    ```
2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
3.  **Setup Environment:**
    Create a `.env` file with your OpenAI and Pinecone keys:
    ```env
    OPENAI_API_KEY="..."
    PINECONE_API_KEY="..."
    ```
4.  **Download Data:**
    Download `train-v2.0.json` from [SQUAD Explorer](https://rajpurkar.github.io/SQuAD-explorer/) and place it in the root folder.
5.  **Run:**
    ```bash
    python main.py
    ```

## 🛠️ Tech Stack
* **LangChain** (Orchestration)
* **Pinecone** (Vector Database)
* **OpenAI GPT-4** (LLM)

## 📊 Key Results & Findings

Our experiments revealed a clear trade-off between **cost** and **consistency**.

### 1. Cost vs. Reliability
* **Direct API:** Most cost-effective (~612 tokens/query) but highly unreliable. It produced both the highest and lowest quality answers (High Variance).
* **RAG & Agents:** ~3x higher cost (~1600 tokens/query) due to context retrieval. However, this established a "performance floor," virtually eliminating hallucinations and poor-quality answers.

### 2. Token Consumption
| Pipeline | Avg Generation Tokens | Avg Verification Tokens | **Total Avg Tokens** |
| :--- | :--- | :--- | :--- |
| **Direct API** | ~200 | ~412 | **~612** |
| **RAG** | ~700 | ~900 | **~1626** |
| **Agent** | ~700 | ~850 | **~1550** |

*Observation: The verification step often consumes more tokens than the answer generation itself.*

### 3. Latency
* **Direct API:** Erratic (ranged from <2s to >6s).
* **RAG/Agent:** Consistent (clustered between 2s - 5s).

### 4. Conclusion
For straightforward extractive Question-Answering tasks (like SQUAD 2.0), **Agentic pipelines provided no significant performance benefit over RAG**, despite the added complexity. Both achieved the same high consistency for roughly the same cost.
