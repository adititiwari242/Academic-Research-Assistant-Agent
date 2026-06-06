# Academic Research Assistant Agent

This project implements an Academic Research Assistant Agent using CrewAI and Serper.dev. The system employs multiple AI agents to gather information, generate structured summaries, and verify the accuracy of findings on a given topic.

## Author

**Aditi Tiwari**

---

## 📁 Folder Structure

```
project/
├── .env                      # API keys for OpenAI and Serper.dev
├── research_crew.py          # Main entry point for running the research crew
├── notebook.ipynb            # Jupyter notebook to test the assistant
└── config/
    ├── agents.yaml           # Agent definitions (roles, goals, backstories)
    └── tasks.yaml            # Task flow and dependencies
```

---

## ⚙️ Requirements

Install dependencies:

```bash
pip install -r requirements.txt
```

Example `requirements.txt`:

```
crewai
crewai-tools
openai
python-dotenv
PyYAML
```

---

## 🔐 Environment Setup

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_key_here
SERPER_API_KEY=your_serper_api_key_here
```

---

## 🚀 How to Test

### Option 1: CLI (Python script)

```bash
python research_crew.py
```

### Option 2: Notebook

Open `notebook.ipynb` and run:

```python
from research_crew import run_research

topic = "AI applications in climate change adaptation"
output = run_research(topic)
print(output)
```

---

## ✅ Outputs

- The result will include a fact-checked summary of the given topic based on real-time web search using Serper.dev.
