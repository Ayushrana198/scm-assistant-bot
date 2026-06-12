# 📦 Supply Chain Intelligence RAG Chatbot

An AI-powered Retrieval-Augmented Generation (RAG) chatbot built using **Flowise**, **Qdrant**, **Groq LLM**, and **Hugging Face embeddings** to answer questions about supplier performance data and procurement governance policies.

---

# 🌐 Public Chatbot URL

**Flowise Chatbot:**  
https://cloud.flowiseai.com/chatbot/fd125388-434e-413b-9270-3c4bfc26fde1

**Github url:**
https://github.com/Ayushrana198/scm-assistant-bot

---

# 🧠 LLM and Embeddings Used

## Large Language Model (LLM)
- **Provider:** Groq
- **Primary Model:** `meta-llama/llama-4-scout`
- **Alternative Model Tested:** `llama-3.1-8b-instant`

## Embedding Model
- **Model:** HuggingFace Inference Embedding `sentence-transformers/all-MiniLM-L6-v2`
- **Embedding Dimension:** `384`

## Vector Database
- **Qdrant**
- **Similarity Metric:** Cosine Similarity

---

# ✂️ Chunk Configurations Tried

## Configuration 1
- Character Text Splitter
- Chunk Size: **1000**
- Chunk Overlap: **200**

**Observation:**  
Generated fewer but larger chunks. Some policy sections were merged together, which occasionally reduced retrieval precision.

---

## Configuration 2 (Final)
- CSV Loader: **One row = One chunk**
- PDF Loader with Character Text Splitter
- Chunk Size: **800**
- Chunk Overlap: **100**

**Observation:**  
Improved retrieval quality for policy documents while preserving complete supplier records from the CSV.

---

# ❓ Q&A (Verbatim Outputs)

## 1. Which Tier-3 suppliers have an active disruption flag, and what response level applies per policy?

**Answer:**

> Based on the provided data, the following Tier-3 suppliers have an active disruption flag:
>
> - SUP-010 (Bohai Electronics)
>   - PO-10126: Regulatory enforcement pending
>   - PO-10590: Tariff adjustment pending
>   - PO-11750: Typhoon season disruption
>   - PO-10010: Typhoon season disruption
> - SUP-080 (Maghreb Castworks)
>   - PO-10312: Regulatory enforcement pending
> - SUP-003 (Wanlong Composites Ltd)
>   - PO-10583: Regulatory enforcement pending
> - SUP-006 (Dongfeng Castings Co)
>   - PO-10934: Regulatory enforcement pending
>
> According to the policy, the following response levels apply:
>
> - **Level 1:** Monitor
> - **Level 2:** Manage
> - **Level 3:** Activate
>
> Assuming these suppliers are High Risk, a **Level 3 response** would apply.

---

## 2. Which suppliers qualify for the annual Volume Rebate Program and how many are there?

**Answer:**

> Based on the available data, **SUP-107 (Cascade Pack Corp)** appears to satisfy most of the required conditions.
>
> There is **at least one confirmed Tier-1 supplier** that qualifies for the annual Volume Rebate Program based on the retrieved information.

---

## 3. Which region has the highest total PO value, and does it breach the concentration limit?

**Answer:**

> Based on the retrieved data, **APAC (Asia-Pacific)** has the highest total PO value at approximately **3,411,518.19**.
>
> Assuming a concentration limit of **40%**, APAC represents roughly **55.3%** of the total PO value and therefore **breaches the concentration limit**.

---

## 4. Which suppliers are on Supplier Watch List (SWL) status and what does it restrict?

**Answer:**

> The retrieved documents do not explicitly identify suppliers on the Supplier Watch List (SWL).
>
> The policy mentions supplier downgrades and corrective action plans but does not clearly specify SWL status.
>
> **Final response:** *"Hmm, I'm not sure."*

---

## 5. Which product category has the highest average defect rate and does it exceed the Tier-2 limit?

**Answer:**

> Based on the available data, **Electronic Components** has the highest average defect rate at approximately **1.23%**.
>
> Since the Tier-2 defect rate limit is **2.50%**, **it does not exceed the allowed limit**.

---

# 🚀 What I Would Improve

If I had more time to enhance the system, I would:

- Replace the simple Retrieval QA chain with an **Agent-based architecture** capable of using multiple tools.
- Keep the **PDF vector store** for semantic policy retrieval.
- Add a **custom CSV filtering tool** that performs exact filtering and aggregation across all supplier records instead of relying on vector similarity.
- Alternatively, load the CSV into a **SQL database** and use a **SQL Agent** so that analytical questions (counts, filters, averages, and aggregations) are answered accurately using SQL queries while continuing to use RAG for policy documents.

This hybrid approach would significantly improve accuracy for structured data queries while preserving the strengths of Retrieval-Augmented Generation for unstructured documents.

---

# 🛠️ Tech Stack

- Flowise
- Groq LLM
- Hugging Face Embeddings
- Sentence Transformers (`all-MiniLM-L6-v2`)
- Qdrant Vector Database
- PDF Loader
- CSV Loader
- Character Text Splitter
- Retrieval-Augmented Generation (RAG)

---

# 📌 Notes

This chatbot is designed to answer questions from both procurement policy documents and supplier performance datasets using semantic retrieval. It performs well for document-based reasoning and contextual lookups, while future enhancements with agents and structured query tools would further improve analytical accuracy over tabular data.
