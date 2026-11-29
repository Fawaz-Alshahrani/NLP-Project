# Group 8: Phishing Email Detection

NLP Course Project, Section 7MA1, Option 4.

We compare two methods for detecting phishing emails, and test them on emails with spelling errors:

1. TF-IDF + Logistic Regression
2. DistilBERT (not retrained) + Logistic Regression

## Files

| File | What it is |
|---|---|
| `Group8_NLP_Project.ipynb` | The code and its results |
| `requirements.txt` | Package versions |
| `Group8_Project.zip` | Our submission files |

## How to run

We use Jupyter with Python 3.14 (Python 3.11 or newer is needed).

1. Install the packages: `pip install -r requirements.txt`
2. Open `Group8_NLP_Project.ipynb`
3. Restart the kernel and run all cells in order.

You need an internet connection on the first run. The notebook downloads these files by itself and checks them:

- The dataset `meajor_cleaned_preprocessed.csv` (about 191 MB) from [Zenodo](https://zenodo.org/records/18471483)
- The DistilBERT model (about 270 MB) from [Hugging Face](https://huggingface.co/distilbert/distilbert-base-uncased)

If you already have the CSV file, put it in the same folder as the notebook.
A full run takes a few minutes on a CPU.

## Try a new email

Run all cells first. Then change `subject` and `body` in the "Try it" section and run that cell.

## Team

- Wesam Jaber Mohammed Almalki (Team Leader)
- Mohammed Talal Hussain Altowairqi
- Fawaz Mohammed Saeed Alshahrani
