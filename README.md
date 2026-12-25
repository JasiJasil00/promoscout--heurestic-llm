# PromoScout 🎬

**AI-assisted video clip discovery and selection for advertising.**

PromoScout helps identify and select relevant moments from video content that can be repurposed for advertisements. It combines rule-based scoring with Large Language Model (LLM) evaluation to assess candidate clips and prioritize useful segments.

The goal is to make clip selection more systematic by combining measurable scoring criteria with contextual AI-based judgment.

---

## ✨ Key Features

- **Clip evaluation:** Evaluates candidate video segments using scoring criteria.
- **Hybrid scoring:** Combines deterministic heuristic scoring with LLM-based evaluation.
- **Confidence adjustment:** Adjusts confidence when heuristic and LLM evaluations disagree.
- **Diversity-aware selection:** Uses a selection strategy with a diversity penalty to reduce repetitive choices.
- **Quality filtering:** Filters out low-scoring candidates and candidates rejected by the LLM.
- **Multiple LLM modes:** Supports Gemini, mock, and no-LLM modes through a common client interface.
- **Streamlit interface:** Provides a user-facing interface for interacting with the application.
- **Testing:** Includes pytest-based tests.

---

## 🧠 How It Works

PromoScout follows a hybrid evaluation and selection workflow.

```mermaid
flowchart TD
    A[Video / Candidate Clip Data] --> B[Candidate Processing]
    B --> C[Heuristic Scoring]
    B --> D[LLM Evaluation]
    C --> E[Score Combination]
    D --> E
    E --> F[Confidence Adjustment]
    F --> G[Quality Filtering]
    G --> H[Diversity-Aware Selection]
    H --> I[Selected Clips]
```

### 1. Candidate evaluation

Candidate clips are processed and evaluated against the project's scoring criteria.

### 2. Heuristic scoring

A deterministic scoring component evaluates candidates using predefined rules. This provides a consistent baseline that does not depend on an LLM response.

### 3. LLM evaluation

An LLM provides contextual evaluation of candidate clips. Gemini is supported through the project's LLM client abstraction.

### 4. Score combination

The system combines heuristic and LLM evaluations. Confidence is adjusted based on disagreement between the two evaluation methods.

### 5. Selection

Candidates are filtered using quality conditions. A greedy selection strategy with a diversity penalty helps avoid selecting overly similar candidates.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Pydantic | Data validation and structured data handling |
| Pandas | Data processing |
| Streamlit | User interface |
| Google Gemini | LLM-based evaluation |
| Requests | HTTP communication |
| YAML | Configuration |
| Pytest | Testing |

---

## 📁 Project Structure

```text
promoscout/
│
├── promoscout/
│   ├── scoring.py
│   └── llm/
│       └── __init__.py
│
├── tests/
│
├── requirements.txt
├── .gitignore
└── README.md
```

*The structure above highlights the main components. Additional application, configuration, and data files may exist in the repository.*

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or later
- pip
- A Google Gemini API key if using Gemini evaluation

### 1. Clone the repository

```bash
git clone https://github.com/JasiJasil00/promoscout.git
cd promoscout
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Linux / macOS**

```bash
source .venv/bin/activate
```

**Windows**

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

If using Gemini, provide your API key through an environment variable. Do not commit API keys to GitHub.

```bash
export GEMINI_API_KEY="your_api_key"
```

Make sure the environment variable name matches the one expected by the application.

### 5. Run the application

Start the Streamlit application using its actual entry-point file:

```bash
streamlit run app.py
```

If the entry-point file has a different name or location, replace `app.py` with the correct path.

---

## 🧪 Running Tests

Run the test suite using:

```bash
pytest
```

---

## ⚙️ Design Approach

One of the central design decisions in PromoScout is separating deterministic evaluation from LLM-based judgment.

**Why use both?**

- Heuristic scoring provides predictable and repeatable evaluation.
- LLM evaluation adds contextual judgment.
- Comparing both evaluations helps identify candidates where the two approaches disagree.
- Diversity-aware selection helps produce a less repetitive final selection.

This hybrid approach avoids relying entirely on an LLM for every selection decision.

---

## 🔮 Future Improvements

Potential areas for further development:

- Add a human-labelled evaluation dataset.
- Measure clip-selection quality using precision, recall, and ranking metrics where applicable.
- Improve the diversity strategy and selection constraints.
- Add more LLM providers.
- Improve error handling, logging, and observability.
- Add persistent storage for evaluation results.
- Add deployment documentation and automated CI testing.

---

## 👨‍💻 Author

**Muhammed Jasil**

- GitHub: [@JasiJasil00](https://github.com/JasiJasil00)
- Project: [PromoScout](https://github.com/JasiJasil00/promoscout)

---

*PromoScout is a project exploring the use of hybrid scoring and LLM-based evaluation to assist video clip selection for advertising.*
