# News Topic Classifier with BERT

Sorts a news headline into one of four topics: **World, Sports, Business or Sci/Tech**.

**Built with:** Python, PyTorch, Hugging Face Transformers, Streamlit

## What it does

- Fine-tunes `bert-base-uncased` on the AG News dataset for 3 epochs
- Uses mixed precision (FP16) to train faster and use less GPU memory
- Reports accuracy, weighted F1 and scores for each topic
- Includes a web app that shows the predicted topic and its confidence

## Quick start

```bash
git clone https://github.com/Shan-Solangi/News-Topic-Classifier-Using-BERT-The-Deep-Learning-Anchor-.git
cd News-Topic-Classifier-Using-BERT-The-Deep-Learning-Anchor-
pip install -r requirements.txt
```

The trained model isn't stored in this repository, so train it first. You need a CUDA GPU; a free Google Colab T4 works.

```bash
python train.py
python evaluate.py
streamlit run app.py
```

## Files

| File | Purpose |
|---|---|
| `preprocess.py` | Loads and tokenizes AG News |
| `train.py` | Fine-tunes BERT |
| `evaluate.py` | Measures the model on the test set |
| `app.py` | Streamlit web app |

## Author

Shan Ali · [LinkedIn](https://www.linkedin.com/in/itxme-shan-ali) · shanalisolangipk@gmail.com
