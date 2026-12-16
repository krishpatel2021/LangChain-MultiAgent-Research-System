# 🔬 LangChain Multi-Agent Research System

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-0.2%2B-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://www.langchain.com/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-ChatGoogleGenerativeAI-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Web%20UI-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Tavily](https://img.shields.io/badge/Tavily-Web%20Search-0EA5E9?style=for-the-badge)](https://tavily.com/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg?style=for-the-badge)](LICENSE)

An automated multi-agent AI research pipeline built with **LangChain**, **Google Gemini**, **Tavily Search**, and **Streamlit**. Given any topic, four specialized AI components collaborate sequentially to search the live web, scrape deep article content, synthesize a structured research report, and critically evaluate the final output.

**Purpose:** Streamline end-to-end topic research by combining real-time web discovery, resilient multi-strategy web scraping, structured LLM report generation, and automated quality review in both a CLI workflow and an interactive web interface.

---

## ✨ Features

- **Multi-Agent Research Workflow:** Orchestrates four sequential stages—**Search Agent**, **Reader Agent**, **Writer Chain**, and **Critic Chain**—to take a query from raw web discovery to an evaluated report.
- **Live Web Search:** Integrates the **Tavily Search API** (`tavily-python`) to retrieve the top 5 relevant results with titles, URLs, and content snippets.
- **Resilient 3-Tier URL Scraping:** Custom `scrape_url` tool extracts clean, readable article text (up to 5,000 characters) using a cascading fallback pipeline:
  1. **Trafilatura** for primary article extraction
  2. **Readability (`readability-lxml`) + BeautifulSoup** if primary extraction yields insufficient text
  3. **Full-page BeautifulSoup** fallback after stripping boilerplate tags (`script`, `style`, `nav`, `footer`, `header`, `aside`, `form`)
- **Automated Research Report Generation:** Uses a structured LangChain LCEL `writer_chain` to produce reports with an **Introduction**, **Key Findings** (minimum 3 points), **Conclusion**, and **Sources**.
- **Automated Critic Review:** Evaluates the generated report via `critic_chain` and outputs a `Score: X/10`, **Strengths**, **Areas to Improve**, and a **One line verdict**.
- **Interactive Streamlit UI (`app.py`):** Features a custom dark-themed dashboard (`ResearcherAgent`) with live pipeline step indicators (`WAITING`, `RUNNING`, `DONE`), collapsible raw agent outputs, formatted report rendering, and one-click `.md` report downloads.

---

## 🛠️ Tech Stack

| Category | Technology / Library | Role in Project |
| :--- | :--- | :--- |
| **Language** | Python 3.11 | Core runtime environment |
| **Agent & Chain Framework** | `langchain`, `langchain-core`, `langchain-community` | Tool-calling agents (`create_agent`) and LCEL prompt chains |
| **LLM Integration** | `langchain-google-genai` (Google Gemini API) | Powers all agents and chains via `ChatGoogleGenerativeAI` |
| **Web Search** | `tavily-python` | Live web search retrieving titles, URLs, and snippets |
| **Web Scraping & Parsing** | `trafilatura`, `readability-lxml`, `beautifulsoup4`, `lxml`, `requests` | Multi-strategy HTML fetching, cleaning, and text extraction |
| **Web Interface** | `streamlit` | Interactive web UI with live pipeline status and Markdown export |
| **Configuration** | `python-dotenv` | Loads API keys from `.env` |
| **Console Formatting** | `rich` | Optional enhanced terminal output / debugging support |

---

## 🏗️ System Architecture

The system follows a **4-stage sequential pipeline** implemented in both [`src/pipeline/pipeline.py`](src/pipeline/pipeline.py) (for CLI execution) and [`app.py`](app.py) (for interactive Streamlit execution).

### Architecture Diagram

```mermaid
flowchart TD
    U([User Input: Research Topic]) --> S1

    subgraph Stage1["Stage 1: Discovery"]
        S1["Search Agent<br/>(create_agent + Gemini LLM)"] <-->|web_search / scrape_url| T1["Tavily Search API<br/>(Top 5 Results)"]
    end

    S1 -->|"state['search_results']<br/>(first 800 chars passed to Reader)"| S2

    subgraph Stage2["Stage 2: Deep Extraction"]
        S2["Reader Agent<br/>(create_agent + Gemini LLM)"] <-->|scrape_url tool| T2["3-Tier Scraper<br/>1. Trafilatura<br/>2. Readability + BS4<br/>3. Full-page BS4"]
    end

    S1 -->|"Full search_results"| C1
    S2 -->|"state['scraped_content']<br/>(up to 5,000 chars)"| C1

    subgraph Stage3["Stage 3: Synthesis"]
        C1["Combined Research Context"] --> W["Writer Chain<br/>(writer_prompt | llm | StrOutputParser)"]
    end

    W -->|"state['report']<br/>(Structured Markdown Report)"| CR

    subgraph Stage4["Stage 4: Evaluation"]
        CR["Critic Chain<br/>(critic_prompt | llm | StrOutputParser)"]
    end

    CR -->|"state['feedback']<br/>(Score, Strengths, Improvements, Verdict)"| OUT([Final Report & Critic Review<br/>CLI Output / Streamlit UI + .md Download])
```

### Component Breakdown & Data Flow

1. **Search Agent (`build_search_agent`)**
   - Built with `langchain.agents.create_agent` using `ChatGoogleGenerativeAI` (`temperature=0`) and equipped with `[web_search, scrape_url]`.
   - Receives the user's research topic and queries the web via `web_search` (Tavily, `max_results=5`) to gather recent titles, URLs, and 300-character snippets.
   - Outputs `search_results`, which is stored in the pipeline `state` (or `st.session_state.results` in Streamlit).

2. **Reader Agent (`build_reader_agent`)**
   - Built with `create_agent` and equipped with `[web_search, scrape_url]`.
   - Receives the research topic alongside the first 800 characters of `search_results` (`[:800]`), selects the most relevant URL, and invokes `scrape_url` to extract deeper content.
   - `scrape_url` fetches the page via `requests.get(..., timeout=15)` and extracts up to 5,000 characters of normalized text using Trafilatura → Readability + BeautifulSoup → full-page BeautifulSoup.
   - Outputs `scraped_content`.

3. **Writer Chain (`writer_chain`)**
   - An LCEL chain (`writer_prompt | llm | StrOutputParser()`) that receives both the full `search_results` and `scraped_content` combined into a single `research` context alongside `topic`.
   - Synthesizes a structured Markdown report containing:
     - **Introduction**
     - **Key Findings** (minimum 3 well-explained points)
     - **Conclusion**
     - **Sources** (URLs gathered during research)

4. **Critic Chain (`critic_chain`)**
   - An LCEL chain (`critic_prompt | llm | StrOutputParser()`) that strictly evaluates the drafted `report`.
   - Returns structured feedback in a consistent format:
     - `Score: X/10`
     - `Strengths`
     - `Areas to Improve`
     - `One line verdict`

---

## 📁 Project Structure

```text
LangChain-MultiAgent-Research-System/
├── app.py                     # Streamlit web application ("ResearcherAgent" UI)
├── main.py                    # CLI entry point invoking run_research_pipeline()
├── requirements.txt           # Python package dependencies
├── LICENSE                    # Apache License 2.0
├── README.md                  # Project documentation
├── demo.excalidraw            # Blank Excalidraw canvas placeholder for diagrams
├── .gitignore                 # Git ignore rules (includes .env and virtual envs)
└── src/
    ├── __init__.py
    ├── agents/
    │   ├── __init__.py
    │   └── agents.py          # Gemini LLM setup, agent builders, writer & critic chains
    ├── pipeline/
    │   ├── __init__.py
    │   └── pipeline.py        # Sequential 4-step run_research_pipeline() orchestrator
    └── tools/
        ├── __init__.py
        └── tools.py           # Tavily web_search and 3-tier scrape_url tools
```

### Key File Responsibilities

| File | Responsibility |
| :--- | :--- |
| [`app.py`](app.py) | Renders the Streamlit UI, tracks live agent execution state, displays expandable raw search/scraped outputs, renders the final report with `.md` download, and displays critic feedback. |
| [`main.py`](main.py) | Minimal CLI script that passes a sample topic to `run_research_pipeline(topic)`. |
| [`src/agents/agents.py`](src/agents/agents.py) | Initializes `ChatGoogleGenerativeAI`, defines `build_search_agent()` and `build_reader_agent()`, and constructs `writer_chain` and `critic_chain`. |
| [`src/pipeline/pipeline.py`](src/pipeline/pipeline.py) | Coordinates step-by-step execution across all four components, prints stage progress to the terminal, and returns the populated `state` dictionary. |
| [`src/tools/tools.py`](src/tools/tools.py) | Implements `web_search` (Tavily client) and `@tool def scrape_url` (Requests + Trafilatura + Readability + BeautifulSoup). |

---

## ⚙️ Installation and Setup

### Prerequisites

- **Python 3.11**
- **Conda** ([Miniconda](https://docs.conda.io/en/latest/miniconda.html) or [Anaconda](https://www.anaconda.com/))
- A **Google Gemini API Key**
- A **Tavily API Key** (required by `tavily-python` for web search)

### 1. Clone the Repository

```bash
git clone https://github.com/krishpatel2021/LangChain-MultiAgent-Research-System.git
cd LangChain-MultiAgent-Research-System
```

### 2. Create and Activate a Conda Environment

```bash
conda create -n langagent python=3.11 -y
conda activate langagent
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Obtain Your API Keys

- **Google Gemini API Key:**
  1. Visit [Google AI Studio](https://aistudio.google.com/).
  2. Sign in with your Google account and open **Get API key**.
  3. Click **Create API key** and copy the generated key.
- **Tavily API Key:**
  1. Visit [Tavily](https://app.tavily.com/) and create an account or sign in.
  2. Copy your API key from the dashboard.

### 5. Configure the `.env` File

Create a `.env` file in the root directory of the project (`.env` is already excluded by `.gitignore`) and add both API keys:

```env
GOOGLE_API_KEY=your_google_gemini_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

> [!NOTE]
> `src/agents/agents.py` currently initializes `ChatGoogleGenerativeAI(model="gemini-3.8-flash", temperature=0)`. Make sure the configured `model` identifier in [`src/agents/agents.py`](src/agents/agents.py) is supported by your Google Gemini API key/account, and update it if you prefer another Gemini model.

---

## 🚀 How to Run

### Option 1: Launch the Streamlit Web App (Recommended)

Start the interactive `ResearcherAgent` web interface:

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal (typically `http://localhost:8501`), enter any research topic, and click **⚡ Run Research Pipeline**.

### Option 2: Run the CLI Pipeline (`main.py`)

Execute the terminal-based pipeline directly:

```bash
python main.py
```

To research a custom topic from the CLI, update the `topic` variable inside [`main.py`](main.py):

```python
from src.pipeline.pipeline import run_research_pipeline

topic = "Your research topic here"
run_research_pipeline(topic)
```

---

## 💡 Example Usage

### Sample Topic

```text
Roadmap for AGI development in next 5 years
```

*(Other built-in suggestions shown in the Streamlit UI include `"Future of LLM in Tech Industry"` and `"All Lastest AI Agents in 2026"`.)*

### Expected Workflow & Output

1. **Step 1 — Search Agent:** Queries Tavily for the topic and collects the top 5 web articles (Title, URL, and 300-character Snippet).
2. **Step 2 — Reader Agent:** Reviews the top search results, selects the most relevant URL, and runs `scrape_url` to extract up to 5,000 characters of clean article text.
3. **Step 3 — Writer Chain:** Combines the search results and scraped article content into a structured Markdown report containing:
   - **Introduction**
   - **Key Findings** (at least 3 detailed points)
   - **Conclusion**
   - **Sources** (all discovered URLs)
4. **Step 4 — Critic Chain:** Evaluates the report and produces structured feedback:

```text
Score: 8/10

Strengths:
- Clear structure with well-supported key findings
- Combines live search snippets with deeper scraped source context

Areas to Improve:
- Incorporate additional primary sources for broader cross-validation
- Quantify timelines and benchmarks where available

One line verdict:
A concise, well-organized synthesis that could be strengthened with deeper multi-source scraping.
```

In the Streamlit UI, you can also expand **🔍 Search Results (raw)** and **📄 Scraped Content (raw)** to inspect intermediate agent outputs and click **⬇ Download Report (.md)** to save the report locally.

---

## 📸 Screenshots

> Add screenshots of your running Streamlit application here once captured (for example, under `docs/screenshots/`).

| View | Preview |
| :--- | :--- |
| **Input & Live Pipeline Tracker** | `![Pipeline UI Placeholder](docs/screenshots/ui-pipeline.png)` |
| **Generated Report & Critic Feedback** | `![Report & Critic Placeholder](docs/screenshots/report-critic.png)` |

---

## 🔮 Future Improvements

Based on the current implementation, realistic next enhancements include:

- **Automated Revision Loop (Writer ↔ Critic):** Feed `critic_chain` feedback back into `writer_chain` when `Score` falls below a threshold (e.g., `< 8/10`) to iteratively refine the report.
- **Multi-URL Scraping:** Extend the Reader Agent / pipeline to scrape and synthesize multiple top URLs (instead of a single URL from the first 800 characters of search output).
- **CLI Argument Support in `main.py`:** Add `argparse` (e.g., `python main.py --topic "..." --output report.md`) so users do not need to edit `main.py` to change topics.
- **Configurable Model & Parameters:** Expose Gemini model selection, `temperature`, and `max_results` via `.env` or a Streamlit sidebar.
- **Interactive Example Chips & Error Handling in `app.py`:** Make the example topic chips clickable to populate the text input, and surface user-friendly Streamlit error alerts if API keys are missing or a request fails.
- **Automated Testing:** Add unit tests (mocking Tavily, `requests`, and Gemini responses) for `scrape_url` fallbacks and `run_research_pipeline`.

---

## 🤝 Contributing

Contributions are welcome! To contribute to this project:

1. **Fork** the repository.
2. **Create a feature branch** (`git checkout -b feature/your-feature-name`).
3. **Commit your changes** (`git commit -m "Add your feature description"`).
4. **Push to your branch** (`git push origin feature/your-feature-name`).
5. **Open a Pull Request** describing your changes and how you tested them.

Please ensure you do not commit sensitive credentials such as `.env` files or API keys.

---

## 📄 License

This project is licensed under the **Apache License 2.0** — see the [LICENSE](LICENSE) file for full details.
