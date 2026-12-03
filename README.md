# NLP Tokenization and Encoding Exercises

This small project demonstrates text tokenization, TF-IDF feature encoding, ticket classification, error inspection, and similar-message retrieval using a synthetic support-ticket dataset.

## Files

- `nlp_tokenization_encoding_exercises.ipynb` — runnable, step-by-step exercise notebook.
- `data/support_tickets.csv` — 96 synthetic support tickets with `ticket_id`, `message`, and `category`.

The original local notebook was empty, so this repository contains a new exercise notebook built around the provided synthetic CSV.

## Run

Use Python 3.10 or later:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook
```

Open `nlp_tokenization_encoding_exercises.ipynb` from the repository root and run its cells in order. The notebook keeps TF-IDF vocabulary fitting inside a scikit-learn pipeline, compares unigram and bigram features, reports macro F1 and a confusion matrix, inspects misclassifications, and retrieves the three most similar tickets to a sample query.

## Limitations

The examples are synthetic and include repeated intents with greeting variations. This can inflate random-split evaluation results. TF-IDF cosine similarity measures lexical overlap, not full semantic understanding; neither similarity scores nor class probabilities should be treated as confidence guarantees. Validate on representative data and keep human review available before considering any real support workflow.
