# Document Retrieval Using Vector Space Model

## Project Overview

This project implements a simple Document Retrieval System using the **Vector Space Model (VSM)** to retrieve relevant documents based on user search queries.

It uses **TF-IDF (Term Frequency–Inverse Document Frequency)** to convert documents and queries into numerical vectors and **Cosine Similarity** to measure their relevance.

The system ranks documents according to similarity scores and displays the Top 3 most relevant results.

## Objectives

- Understand the Vector Space Model in Information Retrieval.
- Convert text documents into numerical vectors using TF-IDF.
- Calculate document-query similarity using Cosine Similarity.
- Rank documents based on their relevance to a search query.
- Retrieve the Top 3 relevant documents.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorization
- Cosine Similarity

## Methodology

The project follows these steps:

1. **Dataset Creation:** Created a sample collection of 8 text documents related to AI, Machine Learning, NLP and Data Science.
2. **Text Vectorization:** Applied TF-IDF to convert documents into numerical feature vectors.
3. **Query Processing:** Accepted a user search query and transformed it using the same TF-IDF vectorizer.
4. **Similarity Calculation:** Used Cosine Similarity to calculate the similarity between the query and all documents.
5. **Document Ranking:** Sorted documents in descending order of similarity scores.
6. **Result Retrieval:** Displayed the Top 3 most relevant documents.

## Project Workflow

User Search Query → TF-IDF Vectorization → Cosine Similarity → Document Ranking → Top 3 Results

## Example

**Input Query:**
```text
machine learning
```

**Expected Output:**

The system ranks the available documents according to their similarity to the search query and displays the Top 3 matching documents with:

- Document ID
- Document Content
- Similarity Score
- Ranking Position

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/document-retrieval-vsm.git
```

### 2. Navigate to the Project Folder

```bash
cd document-retrieval-vsm
```

### 3. Install Required Libraries

```bash
pip install pandas numpy scikit-learn jupyter
```

### 4. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook:

`document_retrival_using_vector_space_model.ipynb`

Run all cells and enter your search query when prompted.

## Project Structure

```text
document-retrieval-vsm/
│
├── document_retrival_using_vector_space_model.ipynb
│
└── README.md
```

## Key Concepts

**1. Vector Space Model (VSM):** Represents documents and search queries as numerical vectors in a common vector space.

**2. TF-IDF:** Assigns weights to words based on their importance in a document collection.

**3. Cosine Similarity:** Measures the similarity between two vectors using the cosine of the angle between them.

**4. Document Ranking:** Arranges retrieved documents according to their similarity scores.

## Learning Outcomes

- Understanding the fundamentals of Information Retrieval.
- Practical implementation of TF-IDF vectorization.
- Applying cosine similarity for document matching.
- Understanding document ranking and retrieval techniques.

## Future Improvements

- Use a larger real-world document dataset.
- Implement text preprocessing and stop-word removal.
- Develop a web-based search interface.
- Explore semantic search using word embeddings and transformer models.

## Author

**Raj Amarsing Rathod**

Artificial Intelligence and Machine Learning Engineering Student

[LinkedIn](https://www.linkedin.com/)

---

If you find this project useful, feel free to explore the notebook and learn about Information Retrieval using the Vector Space Model.
