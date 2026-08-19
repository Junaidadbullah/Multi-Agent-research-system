# Multi-Agent Research System

A modular and automated Multi-Agent AI system designed to conduct research, gather information, process data, and generate structured insights.

---

##  Features

* **Multi-Agent Architecture**: Dedicated specialized agents for research, data processing, and summarizing.
* **Custom Tools Integration**: Integrated tools for web search, data fetching, and query execution.
* **End-to-End Pipeline**: Streamlined orchestration managing tasks from initial query to final report.
* **Modular & Extensible**: Clean codebase organized for easy expansion and testing.

---

## 📁 Project Structure

```text
├── agents.py           # Core agent definitions and logic
├── pipeline.py         # Multi-agent workflow and orchestration
├── tools.py            # Custom tools and helper functions
├── app.py              # Application entry point
├── requirements.txt    # Project dependencies
└── README.md           # Project documentation

```

---

## 🛠️ Tech Stack

* **Language**: Python 3.10+
* **Frameworks**: LangChain / LangGraph / Agentic AI Workflows
* **Package Management**: `uv` / `pip`

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Junaidadbullah/Multi-Agent-research-system.git
cd Multi-Agent-research-system

```

### 2. Set Up Virtual Environment

**Using `uv`:**

```bash
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

```

**Using standard `venv`:**

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
# or using uv:
uv pip install -r requirements.txt

```

### 4. Set Up Environment Variables

Create a `.env` file in the root directory:

```env
OPENAI_API_KEY=your_openai_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here

```

---

## 🚦 How to Run

Execute the main application file:

```bash
python app.py

```

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository, create a new branch, and submit a Pull Request.

---

## 📄 License

Distributed under the MIT License.