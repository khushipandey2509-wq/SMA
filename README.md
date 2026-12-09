# Amazon Review NLP Capstone

Open **Amazon_Review_Analysis.ipynb** in Google Colab. It already contains the
executed figures, tables and findings. Choose **Runtime → Run all** to reproduce.
No data upload is needed: the source URL is inside the code.

For a single Python file, use **amazon_review_analysis.py**:

```python
%pip install -q pandas nltk scikit-learn matplotlib wordcloud tomotopy
%run amazon_review_analysis.py
```

Outputs appear directly in Colab. The final cell provides a download button.
`amazon_outputs.zip` contains the generated figures, tables, report and results.
`outputs/report.html` is a standalone report with embedded charts.

The project includes preprocessing, stemming/lemmatization examples, word counts,
word clouds, TF-IDF, POS/NER, frequency sentiment, VADER versus a held-out Decision
Tree, confusion matrices, disagreements, MALLET/Tomotopy LDA, topic distributions,
coherence, representative reviews and interpretation. Raw NER errors are retained
and discussed, not hidden.

Data: 1,000 real Amazon review sentences from the UCI *Sentiment Labelled
Sentences* dataset; 983 after normalized duplicate removal. This is the repository
download fallback permitted by the assignment, **not BeautifulSoup scraping**.
Source: https://archive.ics.uci.edu/dataset/331/sentiment+labelled+sentences
Credit: Kotzias (2015), DOI 10.24432/C57604, CC BY 4.0.

MALLET requires Java, normally present in Colab. Locally install a JRE first.
The script downloads MALLET and NLTK resources into `.nlp_cache/` on first run.
It never silently replaces a required model. Seed: 42. All comparisons of
sentiment performance use the same 197 held-out sentences.

The two provided GitHub projects were presentation/method references only;
their source code, datasets, findings and outputs were not reused. Add your own
name/roll number, register the source as instructed by your course, and upload
the notebook/source to your own GitHub repository for submission.
