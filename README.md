# Intelligent Resume Screening System

A Python project that automatically ranks resumes against a job description using NLP. You paste in a job description, point it at a dataset of resumes, and it gives you a sorted list of the most relevant candidates.

---

## How It Works

The system cleans resume text, converts everything into numerical vectors using TF-IDF, then measures how close each resume is to the job description using cosine similarity. The closer the score is to 1, the better the match.

---

## Dataset

Download the resume dataset from Kaggle and place it in the project folder before running the notebook.

https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset

---

## Setup

Make sure you have Python installed, then run:

```
pip install pandas scikit-learn nltk
```

---

## Project Structure

```
resume-screening-system/
├── project2-itsolera.ipynb     # Main notebook, run this
├── README.md
```

---

## Running It

1. Clone the repository
2. Download the dataset from the link above and place the CSV file in the same folder as the notebook
3. Open project2-itsolera.ipynb in Jupyter Notebook or JupyterLab
4. Run all cells from top to bottom
5. The final output will show resumes ranked by similarity score

---

## Example Output

When tested with an HR Administrator job description, the top results all came back as HR resumes with similarity scores between 0.42 and 0.51, confirming the ranking works as expected.

---

## Limitations

The system matches on exact words, so it can miss resumes that use different wording for the same skills. For example, "HR management" and "people operations" mean the same thing but would not match well here. Future versions could use sentence transformers or BERT embeddings to handle this.