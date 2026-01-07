# 🧩 AI-Powered Dataset Analyzer

This project is a **Python notebook** that allows you to analyze any CSV dataset quickly and easily, even if you’re not a data scientist. It combines **data analysis**, **visualizations**, and **AI-generated explanations** using OpenRouter’s free API.

---

## 🎯 Features

1. **Dataset Profiling (MVP)**

   * Number of rows & columns
   * Column data types
   * Missing values per column
   * Duplicate rows
   * Basic statistics (mean, min, max)

2. **Automatic Visualizations**

   * Histograms for numeric columns
   * Bar charts for categorical columns

3. **GenAI Dataset Explanation**

   * AI-generated plain-English summary of the dataset
   * Key observations
   * Potential issues (missing data, duplicates, imbalance)
   * Possible real-world use cases
   * Suggested ML tasks (classification, regression, clustering)

---

## ⚡ How to Use

1. **Download the code**

   * Clone or download this repository.

2. **Install dependencies**
   Open your terminal or Anaconda Prompt and run:

   ```bash
   pip install pandas matplotlib requests
   ```

3. **Get a free OpenRouter API key**

   * Sign up at [OpenRouter](https://openrouter.ai)
   * Copy your free API key

4. **Set your API key as an environment variable or in directly in the code**

   ```bash
   # Windows
   setx OPENROUTER_API_KEY "YOUR_KEY_HERE"

   # Linux / Mac
   export OPENROUTER_API_KEY="YOUR_KEY_HERE"
   ```

5. **Change the CSV link**

   * Open the notebook and update the `csv_url` variable with your own CSV link:

   ```python
   csv_url = "https://example.com/your_dataset.csv"
   ```

6. **Run the notebook**

   * Run each cell step by step
   * Get dataset profiling, visualizations, and AI-generated explanations instantly
---

## 🛠️ Tech Stack

* **Python**
* **Pandas** (data analysis)
* **Matplotlib** (visualizations)
* **OpenRouter API** (AI explanations)

Do you want me to do that?
