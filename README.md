# AI-Driven Resume Parsing and Semantic Ranking

## Project Overview

AI-Driven Resume Parsing and Semantic Ranking is a Python-based AI/ML project that uses Natural Language Processing (NLP) to extract candidate information from PDF resumes and rank candidates according to a given job description.

The system compares resumes with job requirements using Word2Vec, TF-IDF, Cosine Similarity, and Skill Matching.

## Features

- Upload multiple PDF resumes.
- Upload a job description.
- Extract candidate names and email addresses.
- Identify technical skills from resumes.
- Calculate Word2Vec similarity scores.
- Calculate TF-IDF similarity scores.
- Match candidate skills with job requirements.
- Rank candidates according to matching scores.
- Download candidate ranking reports in CSV format.

## Technologies Used

- Python
- Flask
- Natural Language Processing (NLP)
- Word2Vec
- TF-IDF
- Cosine Similarity
- Scikit-learn
- Gensim
- PDFPlumber
- HTML and CSS
- Google Colab
- Jupyter Notebook

## Project Structure

```text
AI_Resume_Ranking/
│
├── app.py
├── multiple_ranking.py
├── templates/
│   ├── index.html
│   └── results.html
├── resumes/
├── job_descriptions/
├── requirements.txt
├── README.md
└── AI_Driven_Resume_Parsing_and_Ranking.ipynb
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/kahkashanaaz-tech/AI_Resume_Ranking.git
```

2. Open the project folder:

```bash
cd AI_Resume_Ranking
```

3. Install the required libraries:

```bash
pip install flask pdfplumber gensim scikit-learn numpy pandas
```

## How to Run the Project

Run the following command:

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

## Ranking Method

The final matching score is calculated using:

- Word2Vec: 20%
- TF-IDF: 40%
- Skill Matching: 40%

These scores are experimental similarity indicators and are not actual hiring probabilities.

## Project Objective

The main objective is to simplify resume screening by automatically extracting candidate information and comparing resumes with job descriptions.

## Author

**Kahkasha Naaz**

B.Tech – Information Technology

## Project Status

Completed – Academic AI/ML Project
