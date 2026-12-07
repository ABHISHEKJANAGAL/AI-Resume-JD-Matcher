# AI Resume & JD Matcher 🤖

An AI-powered Resume Screening and Job Description Matching System built using Python and Large Language Models (LLMs).

## 📌 Project Overview

The AI Resume & JD Matcher helps automate the resume screening process by analyzing resumes against a given Job Description (JD).

It uses an LLM to extract relevant information, identify matching skills, evaluate candidate suitability, and generate match scores.

## ✨ Features

- Extracts structured information from resumes.
- Analyzes Job Descriptions.
- Identifies matching skills between candidates and job requirements.
- Generates candidate match scores.
- Ranks candidates based on their suitability.
- Supports PDF and DOCX resume files.

## 🛠️ Technologies Used

- Python
- Groq API
- Large Language Models (LLMs)
- Pydantic
- PyPDF
- Python-docx
- Python-dotenv
- UV

## 📂 Project Structure

```text
AI-Resume-JD-Matcher/
│
├── src/
│   └── day8/
│
├── resumes/
│   └── Resume files (PDF/DOCX)
│
├── mini_project.py
├── README.md
├── pyproject.toml
├── uv.lock
└── .gitignore
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/ABHISHEKJANAGAL/AI-Resume-JD-Matcher.git
```

### 2. Open the project folder

```bash
cd AI-Resume-JD-Matcher
```

### 3. Install dependencies

```bash
uv sync
```

### 4. Configure API Key

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

### 5. Add Resumes

Create a folder named `resumes` and add candidate resumes in PDF or DOCX format.

### 6. Run the project

```bash
uv run python mini_project.py
```

## 🎯 Project Objective

The main objective of this project is to understand how LLMs can be integrated into real-world applications to automate resume screening and candidate evaluation.

## 👨‍💻 Author

**Abhishek Jangal**

GitHub: https://github.com/ABHISHEKJANAGAL