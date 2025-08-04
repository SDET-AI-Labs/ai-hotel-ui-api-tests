# 🧪 AI Hotel UI + API Test Suite

Welcome to `ai-hotel-ui-api-tests` — a real-world automation framework using **Python, Playwright, and Pytest**, powered by **AI tools like ChatGPT and Copilot**.

> Built as part of the [SDET-AI-Labs](https://github.com/SDET-AI-Labs) initiative — a professional portfolio of intelligent test automation solutions.

---

## 🔍 Project Focus

- ✅ End-to-End Automation (UI + API)
- ✅ AI-assisted test writing and maintenance
- ✅ Visual validation & regression checks
- ✅ Smart test data generation
- ✅ Flakiness reduction & CI stability

---

## 📁 Tech Stack

- `Python 3.10+`
- `Playwright`
- `Pytest`
- `Allure Reports`
- `GitHub Actions`
- `Faker + AI NLP tools (for test data)`
- `Copilot + ChatGPT (for code efficiency)`

---

## 🚀 Goals

1. Build a robust automation framework.
2. Integrate AI to write, debug, and refactor tests.
3. Structure tests to highlight business impact.
4. Run tests via GitHub Actions CI/CD.
5. Capture reports for visibility and metrics.

---

## 📂 Folder Structure

ai-hotel-ui-api-tests/
│
├── tests/                  # All UI and API test cases
│   ├── ui/                 # Playwright UI test cases
│   ├── api/                # API test cases using requests/Playwright API
│   └── visual/             # Visual regression tests (e.g. Applitools or Playwright snapshot)
│
├── utils/                  # Helper functions (data generators, wrappers, AI-integration)
│   ├── data_factory.py     # Smart test data generator (Faker, AI, NLP)
│   └── playwright_helpers.py
│
├── config/                 # Configuration and environment settings
│   ├── env_config.yaml     # Environment-specific URLs, API keys, etc.
│   └── playwright.config.js
│
├── reports/                # Allure and visual test reports
│   ├── allure-results/
│   └── visual-diffs/
│
├── docs/                   # Documentation (design notes, API contracts, AI usage logs)
│   ├── README.md
│   └── AI-logbook.md       # Notes on where and how AI was used
│
├── .github/
│   └── workflows/          # GitHub Actions CI/CD config files
│       └── ci.yml
│
├── conftest.py             # Pytest configuration and fixtures
├── requirements.txt        # All Python dependencies
├── pytest.ini              # Pytest settings (e.g. markers, addopts)
└── README.md               # Project overview and business value


## 📈 Business Value

- 💡 Faster test authoring with AI.
- 🛠️ Better test reliability (reduced flakiness).
- 🔁 Quick regression coverage during sprint cycles.
- 🧠 Showcase modern QA mindset for hiring managers.

---

## 📢 Status: 🟨 In Progress (Week 1)

Stay tuned for updates and detailed test scenarios.
