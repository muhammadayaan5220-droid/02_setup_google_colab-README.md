# ☁️ 08: Google Colab Setup for AI Agents

### 🧠 Learning Outcomes
* Understand the Google Colab interface (Cells, Runtime, File System).
* Learn how to **mount Google Drive** to save your agent's data.
* Learn how to install external Python libraries using `pip`.

---

### 🤔 Why This Matters for Agentic AI
Most modern AI Agents rely on huge libraries like `langchain`, `openai`, or `huggingface`. These are not built-in to Python by default. You need to know how to install them in your environment instantly. Colab allows you to test these agents on powerful machines (GPUs) for free.

---

### 🛠️ Key Commands

**1. Installing Libraries**
In Colab, we use the `!` symbol to run terminal commands.
```python
# Installing the OpenAI library for agents
!pip install openai langchain
