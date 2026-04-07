# AI Resume Matcher

An intelligent web application that matches resumes with a given job description using Natural Language Processing (NLP) and Machine Learning.

## Features

- Upload multiple resumes (PDF, DOCX, TXT)
- Extract text from resumes automatically
- TF-IDF based text vectorization
- Cosine similarity matching
- Displays top matching resumes with scores
- Modern animated UI (premium design)

##  Tech Stack

- Frontend: HTML, CSS (Glassmorphism UI)
- Backend: Flask (Python)
- ML/NLP:
  - TF-IDF Vectorizer
  - Cosine Similarity
- Libraries:
  - PyPDF2
  - docx2txt
  - scikit-learn

##  Project Structure
resume-matcher/
│
├── main.py
├── templates/
│ └── matchresume.html
├── uploads_resume/
└── README.md
