# AI-Powered Legal Document Analyzer using NLP and Machine Learning

## Overview
The **AI-Powered Legal Document Analyzer** is a Natural Language Processing (NLP) project designed to analyze legal documents and extract meaningful insights automatically.

This system uses **spaCy for NLP tasks** and **Machine Learning (Support Vector Machine)** for document classification.

The analyzer processes legal documents to:
- Clean and preprocess text
- Extract important keywords
- Identify named entities
- Detect important legal clauses
- Visualize keyword frequency
- Classify legal documents

This project demonstrates how **Artificial Intelligence can assist in legal document analysis**.

---

# Features

- Text preprocessing and cleaning
- Keyword extraction using frequency analysis
- Named Entity Recognition (NER)
- Legal clause detection
- Word cloud visualization
- Keyword frequency visualization
- Legal document classification using Machine Learning

---

# Legal Document Analysis Workflow

## 1. Load spaCy Model

The spaCy NLP model is loaded to perform natural language processing tasks such as tokenization, sentence segmentation, and entity recognition.

```python
nlp = spacy.load("en_core_web_sm")


Purpose

Understand text structure

Enable NLP processing

2. Text Preprocessing

Preprocessing cleans the raw legal document before analysis.

Steps Performed

Convert text to lowercase

Remove stopwords (such as the, is, and)

Remove punctuation

Keep only alphabetic tokens

Example

Input Text

The agreement between Acme Corporation and Beta Solutions.

Output Tokens

agreement, acme, corporation, beta, solutions
Purpose

Remove noise from text

Improve analysis quality

3. Keyword Extraction

Important keywords are extracted using frequency analysis.

Method

Count word occurrences

Select the most frequent words

Example Output
agreement
confidential
payment
party
law
Purpose

Identify important terms within legal documents.

4. Named Entity Recognition (NER)

NER identifies real-world entities present in the document.

Entity Types
Entity	Meaning
ORG	Organization
PERSON	Person
DATE	Date
GPE	Location
MONEY	Currency
Example

Text

Acme Corporation signed the agreement on February 1, 2025.

Output

Acme Corporation → ORG
February 1, 2025 → DATE
Purpose

Extract critical legal information automatically.

5. Clause Extraction

Legal documents contain important clauses such as:

Confidentiality

Payment Terms

Termination

Governing Law

Scope of Services

The system identifies sentences that contain these clauses.

Example Output
Confidentiality:
Both parties agree to keep confidential information private.

Payment:
The buyer shall pay the seller $15,000.

Termination:
Either party may terminate the agreement.
Purpose

Quickly locate important legal clauses in large documents.

6. Word Cloud Visualization

A Word Cloud visually represents frequently used words.

Features

Larger words indicate higher frequency

Smaller words indicate lower frequency

Example words:

agreement
confidential
payment
law
party
Purpose

Provide a visual overview of document topics.

7. Keyword Frequency Visualization

A bar chart displays the most frequent keywords.

Example
agreement    █████████
payment      ██████
law          ████
termination  ███
Purpose

Clearly visualize important terms.

8. Sample Legal Document

A sample legal contract is used for analysis.

Example sections:

CONFIDENTIALITY
PAYMENT TERMS
TERMINATION
GOVERNING LAW
Purpose

Demonstrate how the NLP pipeline processes real legal text.

9. Run NLP Pipeline

The NLP pipeline runs all steps sequentially.

Steps

Preprocess text

Extract keywords

Perform Named Entity Recognition

Detect legal clauses

Generate visualizations

Outputs Generated

Extracted keywords

Named entities

Key clauses

Word cloud

Keyword frequency chart

10. Document Classification

Machine Learning is used to classify legal documents.

Algorithm Used

Support Vector Machine (SVM)

Steps

Convert text into numerical features using TF-IDF

Split dataset into training and testing

Train the classifier

Predict document categories

Example Categories
NDA
Employment Contract
Lease Agreement
Service Contract
Case Law
Example Prediction

Input Document

This NDA ensures confidentiality between parties.

Predicted Category

NDA
Installation
1. Clone the repository
git clone https://github.com/yourusername/legal-document-analyzer.git
2. Navigate to project folder
cd legal-document-analyzer
3. Install dependencies
pip install -r requirements.txt
4. Download spaCy model
python -m spacy download en_core_web_sm
Usage

Run the main script:

python main.py

The program will:

Analyze the legal document

Extract keywords

Identify named entities

Detect clauses

Generate visualizations

Classify the document

Project Structure
legal-document-analyzer
│
├── main.py
├── README.md
├── requirements.txt
│
├── data
│   └── sample_legal_document.txt
│
└── outputs
    ├── wordcloud.png
    ├── keyword_chart.png
    └── confusion_matrix.png
Technologies Used

Python

spaCy

Scikit-learn

WordCloud

Matplotlib

Seaborn

Pandas

Future Improvements

Deep learning based legal document classification

Large-scale legal dataset training

Web-based interface

Legal contract summarization

Automated legal risk detection

Author

Chunduri Asritha

AI / Machine Learning Enthusiast
Andhra Pradesh, India
