# 🛡️ AI Content Safety Analyzer using LangGraph

An AI-powered content moderation system built using **LangGraph, LangChain, and Groq LLM** that evaluates text for potential safety and originality risks.

The project uses a parallel execution workflow to analyze different aspects of a given text simultaneously and generate individual safety scores.

## 🚀 Features

- **Toxicity Detection:** Identifies profanity, aggression, hate speech, and toxic language.
- **Copyright Risk Analysis:** Evaluates content for potential plagiarism, lack of originality, and trademark-related risks.
- **Cultural Sensitivity Analysis:** Detects potentially offensive cultural, regional, and political references.
- **Parallel Execution:** Uses LangGraph to execute all three analysis nodes simultaneously.
- **Scoring System:** Assigns a risk score between 0 and 100 for each category.
- **State Management:** Uses TypedDict and custom reducers to merge results from parallel nodes into a shared state.

## 🛠️ Tech Stack

- Python
- LangGraph
- LangChain
- Groq API
- LLM (GPT-OSS-20B)
- Python-dotenv

## ⚙️ How It Works

The project follows a parallel workflow using LangGraph.

1. **Input:** User provides a text or script for analysis.
2. **Parallel Processing:** Three independent nodes analyze the input:
   - Toxicity Node
   - Copyright Check Node
   - Cultural Sensitivity Node
3. **LLM Analysis:** Each node sends a specific prompt to the Groq-hosted model.
4. **Score Generation:** Each node generates a risk score between 0 and 100.
5. **State Merging:** A custom reducer merges all individual scores into a single dictionary.
6. **Final Output:** The combined safety scores are returned.

## 📂 Project Structure

```text
AI-Content-Safety-Analyzer/
│
├── main.py
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

## 📦 Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd AI-Content-Safety-Analyzer
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

**3. Activate the environment**

Windows:

```bash
venv\Scripts\activate
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Configure API Key**

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_groq_api_key
```

**6. Run the project**

```bash
python main.py
```

## 📊 Sample Output

For the provided sample script, the application generates a dictionary containing three scores:

```python
{
    "toxicity_level": 75,
    "copyright_risk": 60,
    "cultural_insensitivity": 20
}
```

*Note: These are illustrative values, not actual execution results.*

## 🧠 Key Concepts Learned

- Building parallel workflows with LangGraph.
- Understanding StateGraph, START, and END.
- Working with TypedDict for state definition.
- Using Annotated and custom reducers.
- Managing shared state across parallel nodes.
- Integrating Groq LLM with LangChain.
- Designing specialized prompts for different AI evaluation tasks.

## 🔮 Future Improvements

- Add a final report generation node.
- Introduce a weighted overall safety score.
- Build a Streamlit interface for user interaction.
- Add detailed explanations behind each score.
- Implement structured output validation.
- Improve copyright analysis with source comparison.

---

**Built with Python, LangGraph, and Groq LLM.**
