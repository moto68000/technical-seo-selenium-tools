# Technical SEO & Web Automation with Selenium

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Selenium](https://img.shields.io/badge/Selenium-4.x-43B02A.svg?logo=selenium&logoColor=white)](https://www.selenium.dev/)
[![Status](https://img.shields.io/badge/Status-Active%20Development-success.svg)](#)
[![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)](LICENSE)

A hands-on engineering suite showcasing **automated browser interaction, dynamic DOM evaluation, and end-to-end web automation** using Python and Selenium WebDriver. Built to demonstrate core competencies required for technical SEO audits, dynamic Single Page Application (SPA) data extraction, and algorithmic browser agents.

---

## 📌 Executive Summary

Modern web platforms rely heavily on client-side rendering (React, Vue, Angular, WebAssembly), dynamic hydrates, and asynchronous DOM updates. Traditional static HTTP scrapers fail to accurately render or interact with these systems. 

This repository demonstrates how to build resilient browser automation pipelines that:
1. **Handle Dynamic DOM Lifecycles:** Eliminate flaky tests and race conditions using explicit synchronization (`WebDriverWait`, `expected_conditions`).
2. **Interact with Search Engines & Complex SPAs:** Automate search interactions, SERP traversal, and real-time state manipulation.
3. **Execute Event-Driven Automation Loops:** Continuously monitor runtime state, parse numeric metrics from live UI elements, and trigger optimized deterministic actions.

---

## 🛠️ Key Technical Competencies Demonstrated

| Capability | Implementation Detail | Technical Benefit |
| :--- | :--- | :--- |
| **Explicit Wait Synchronization** | `WebDriverWait` combined with `presence_of_elements_located` | Prevents race conditions and handles asynchronous UI loading cleanly without hardcoded sleeps. |
| **Dynamic DOM Scraping** | XPath text parsing, ID/Class locators, attribute parsing | Robust element location resistant to minor layout variations. |
| **Real-time State Evaluation** | Continuous loop polling with numerical data cleansing | Extracts real-time UI text, normalizes string currency/numbers, and evaluates optimal actions dynamically. |
| **Browser Lifecycle Management** | Clean initialization via `Service` and teardown with `driver.quit()` | Prevents orphan zombie browser processes and manages system resources effectively. |

---

## 📂 Repository Structure

```plaintext
technical-seo-selenium/
├── main.py               # Search engine navigation & SERP interaction pipeline
├── cookieclickers.py     # Real-time state-driven bot for complex dynamic SPAs
├── requirements.txt      # Python dependencies
├── .gitignore            # Git exclusion rules for virtual environments & binaries
└── README.md             # Project documentation and architectural overview
```

---

## 🔍 Module Deep-Dive

### 1. `main.py` — Search Engine Interaction & SERP Traversal
* **Focus:** Search Engine Results Page (SERP) automation, query dispatching, and targeted result navigation.
* **Core Mechanisms:**
  - Automated Chrome instance instantiation.
  - Dynamic search input identification, clearing, and programmatic keystroke dispatch (`Keys.ENTER`).
  - Explicit synchronization on target search result links before triggering navigation.

### 2. `cookieclickers.py` — SPA State Engine & Autonomous Bot
* **Focus:** Real-time state extraction, budget evaluation, and high-frequency DOM manipulation on a complex JavaScript application.
* **Core Mechanisms:**
  - **Locale & Modal Handling:** Detects and handles language selection overlays dynamically on startup.
  - **Metric Ingestion:** Continuously reads the live accumulated score/balance from the DOM, stripping delimiters (e.g., `,`) and casting to native numerical types (`int`).
  - **Algorithmic Purchase Optimization:** Iterates through available upgrade tiers, parses dynamic costs, and prioritizes highest-value available upgrades in real time.

---

## 🚀 Getting Started

### Prerequisites
- **Python:** 3.10 or higher
- **Google Chrome:** Installed on host machine
- **ChromeDriver:** Compatible with your installed Chrome version (managed via `webdriver-manager` or direct local binary)

### 1. Installation
Clone the repository and set up an isolated virtual environment:

```bash
# Clone the repository
git clone https://github.com/your-username/technical-seo-selenium.git
cd technical-seo-selenium

# Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Execution

#### Running the Search Navigation Pipeline:
```bash
python main.py
```

#### Running the Dynamic SPA Automation Bot:
```bash
python cookieclickers.py
```

---

## 🎯 Technical SEO & Automation Use Cases

The techniques implemented in this project serve as foundational building blocks for enterprise-grade automation:

* **Automated SERP Tracking & Rank Verification:** Validate position, rich snippet appearances, and competitor metadata across localized search queries.
* **JavaScript Hydration & Core Web Vitals Auditing:** Render client-side apps in a real browser context to verify indexability of deferred content and monitor performance metrics.
* **Automated Quality Assurance (QA) & User Journey Testing:** Simulate multi-step user flows, form submissions, and interactive UI verification across deployment staging environments.

---

## 👤 Author

**Adyacentia Dev**  
* Senior Software Engineer / Web Automation Specialist
* Focus: Technical SEO, Python Automation, Scalable Scraping Architectures, Quality Engineering

---

## 📄 License
This project is open-source and available under the [MIT License](LICENSE).
