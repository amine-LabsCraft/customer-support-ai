<p align="center">
  <img src="docs/images/hero.svg" alt="Customer Support FAQ Chatbot: a question comes in, two of 200 FAQs are retrieved, the bot answers" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white" alt="Python 3.11">
  <img src="https://img.shields.io/badge/LangChain-Framework-green" alt="LangChain">
  <img src="https://img.shields.io/badge/OpenAI-GPT--3.5-black" alt="OpenAI GPT-3.5">
  <img src="https://img.shields.io/badge/FAISS-Vector%20Database-orange" alt="FAISS vector database">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-red" alt="MIT License"></a>
</p>

<p align="center">
  <a href="#-overview">Overview</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-ask-the-bot">Ask the bot</a> ·
  <a href="#-look-under-the-hood">Under the hood</a> ·
  <a href="#-installation">Installation</a> ·
  <a href="#-usage">Usage</a> ·
  <a href="#-author">Author</a>
</p>

# 🤖 Customer Support FAQ Chatbot (RAG)

> A Retrieval-Augmented Generation (RAG) chatbot built with **LangChain**, **OpenAI**, **FAISS**, and **Hugging Face Datasets** to answer customer support questions using semantic search.

### Where to start?

| You want to… | Go straight to |
|---|---|
| 👀 get the idea in one picture | [How it works](#-how-it-works) |
| 💬 see what the bot knows | [Ask the bot](#-ask-the-bot) |
| 🧩 test your RAG reflexes | [Look under the hood](#-look-under-the-hood) |
| 🚀 run it on your machine | [Installation](#-installation) |

## 📖 Overview

A language model alone answers from memory, and it can make things up. This chatbot checks first: it searches a vector database for the most relevant FAQ entries, then hands them to the model as context for its answer.

- Loads a FAQ dataset from Hugging Face and turns each entry into a LangChain document
- Creates semantic embeddings with OpenAI and stores them in FAISS
- Retrieves the two closest entries for every question
- Writes the answer with GPT-3.5 Turbo, based on those entries
- Keeps the conversation history, so follow-up questions make sense

## 🧠 How It Works

<p align="center">
  <img src="FLOW.png" alt="RAG flow: FAQ dataset, documents, embeddings, FAISS, retriever, GPT-3.5 Turbo, answer, with conversation memory" width="85%">
</p>

| Step | What happens | In the code |
|:---:|---|---|
| 1 | Load the 200 FAQs from Hugging Face | [line 5](cust_supp.py#L5) |
| 2 | Turn each FAQ into a LangChain `Document` | [lines 28–33](cust_supp.py#L28-L33) |
| 3 | Embed them with OpenAI and store them in FAISS | [lines 62–70](cust_supp.py#L62-L70) |
| 4 | Retrieve the two closest FAQs | [line 75](cust_supp.py#L75) |
| 5 | Let GPT-3.5 Turbo write the answer from them | [line 91](cust_supp.py#L91) |
| 6 | Remember the exchange for the next question | [line 109](cust_supp.py#L109) |

<details>
<summary><b>See the full project poster (in French)</b></summary>

<p align="center">
  <img src="customer_RAG.png" alt="Project poster in French: overview, features, architecture, installation and usage" width="90%">
</p>

</details>

## 💬 Ask the Bot

Here are three questions from its FAQ. Guess the store's policy, then open the answer.

<details>
<summary><b>What payment methods do you accept?</b></summary>

> We accept major credit cards, debit cards, and PayPal as payment methods for online orders.

</details>

<details>
<summary><b>Can I cancel my order?</b></summary>

> You can cancel your order if it has not been shipped yet. Please contact our customer support team with your order details, and we will assist you with the cancellation process.

</details>

<details>
<summary><b>How can I track my order?</b></summary>

> You can track your order by logging into your account and navigating to the 'Order History' section. There, you will find the tracking information for your shipment.

</details>

These are the FAQ entries themselves. The bot rephrases them, so its wording can vary.

## 🧩 Look Under the Hood

Three questions about the code. Think first, then click.

**1. The off-topic question.** You ask about the weather, which is not in the FAQ. What does the retriever return?

<details>
<summary><b>Show the answer</b></summary>

> Two FAQs, as always. It returns the two closest entries, even when neither is truly relevant, because the script sets no minimum score. The model then has to notice that they don't help. → [line 75](cust_supp.py#L75)

</details>

**2. The skipped step.** The script does not embed the 200 FAQs when you run it. Why not?

<details>
<summary><b>Show the answer</b></summary>

> The repository already contains the index, in `vector_db/`. If that folder exists, the script loads it. If you delete it, the script builds a new one. Only load an index you trust: opening it relies on Python's pickle format, which can run code. → [lines 62–70](cust_supp.py#L62-L70)

</details>

**3. The vague follow-up.** You ask about refunds, then type "and how long does it take?". How can the bot know what "it" is?

<details>
<summary><b>Show the answer</b></summary>

> The script sends the past exchanges along with each question. LangChain uses them to rewrite the follow-up as a complete question, then searches the FAQ. → [lines 103–109](cust_supp.py#L103-L109)

</details>

## 🔧 Technologies

| Tool | Its job here |
|---|---|
| **Python** | Runs the whole pipeline |
| **LangChain** | Connects documents, retriever, model and memory |
| **OpenAI API** | Creates the embeddings and writes the answers |
| **FAISS** | Stores the vectors and finds the closest ones |
| **Hugging Face Datasets** | Provides the [customer support FAQ](https://huggingface.co/datasets/MakTek/Customer_support_faqs_dataset) |
| **python-dotenv** | Reads the API key from `.env` |

## 📂 Project Structure

```text
customer-support-ai/
│
├── cust_supp.py        # The chatbot
├── vector_db/          # FAISS index, ready to use
├── requirements.txt    # Dependencies
├── .env.example        # Template for your API key
├── FLOW.png            # RAG flow diagram
├── customer_RAG.png    # Project poster
├── docs/images/        # README visuals
├── LICENSE
└── README.md
```

## 🚀 Installation

**1. Clone the repository**

```bash
git clone https://github.com/amine-LabsCraft/customer-support-ai.git
cd customer-support-ai
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

**3. Activate it**

Windows:
```bash
venv\Scripts\activate
```

Linux / macOS:
```bash
source venv/bin/activate
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Add your OpenAI key**

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
```

## 💻 Usage

Run the chatbot:

```bash
python cust_supp.py
```

Then ask your question. Type `quit`, `q` or `bye` to leave.

```text
You: What payment methods do you accept?
Bot: We accept major credit cards, debit cards, and PayPal.
You: quit
Bot: bye
```

## 🚧 Future Improvements

- [ ] Streamlit Web Interface
- [ ] FastAPI REST API
- [ ] Docker Support
- [ ] ChromaDB Integration
- [ ] Pinecone Integration
- [ ] Hybrid Search
- [ ] Re-ranking Models
- [ ] Source Citation
- [ ] GPT-4.1 / GPT-5 Support
- [ ] Multi-user Sessions

## 👋 Author

<p align="center">
  <img src="docs/images/signature.svg" alt="End of the chat. Who built this? Amine Ait Ali, Data and AI Engineer. Can I reuse it? Yes, MIT License. Quit. Bye." width="100%">
</p>

<p align="center">
  <a href="https://github.com/amine-LabsCraft"><img src="docs/images/card_github.svg" alt="Amine Ait Ali on GitHub" width="32%"></a>
  <a href="https://amine-aitali-5752.netlify.app/"><img src="docs/images/card_portfolio.svg" alt="Amine Ait Ali's portfolio" width="32%"></a>
  <a href="LICENSE"><img src="docs/images/card_license.svg" alt="MIT License" width="32%"></a>
</p>

<p align="center">
  <b>Amine Ait Ali</b>: <a href="https://github.com/amine-LabsCraft">GitHub</a>, <a href="https://amine-aitali-5752.netlify.app/">portfolio</a><br>
  Released under the <a href="LICENSE">MIT License</a>
</p>

<p align="center">
  <sub>If this repository helped you, a ⭐ on GitHub is always welcome.</sub>
</p>
