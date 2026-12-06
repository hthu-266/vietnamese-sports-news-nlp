# Vietnamese Sports News Classification and Recommendation

A Vietnamese NLP project combining a Bi-LSTM classifier with a custom attention layer and a TF-IDF recommendation system.

## Data and preprocessing

The saved notebook reports 3,558 articles after cleaning across six categories: football, chess, golf, tennis, athletics and motorsports. Titles, descriptions and truncated article content are cleaned, tokenized with PyVi and padded. The dataset is not included.

## Model and evaluation

The Keras model uses an embedding layer, bidirectional LSTM and custom attention. A stratified 80/20 split is used, and the tokenizer is fitted on the training set. The saved validation output reports **98.74% accuracy** and **98.73% macro F1** on 712 articles. Validation loss also guides early stopping and checkpoint selection, so these figures do not represent independent test performance.

## Recommendation

The classifier predicts a category, then TF-IDF and cosine similarity retrieve similar articles from that category. The notebook contains the recommendation method. No quantitative recommendation evaluation is reported.

## Reproducibility and limitations

The notebook is a Colab workflow and references a CSV and model checkpoint on Google Drive. These files and a pinned environment are not included. Running the training cell may overwrite its checkpoint. The saved results have not been independently reproduced. Check dataset and article reuse rights before sharing source data or full text. The classifier always assigns one of six categories, including for out-of-domain inputs.

## Repository

`sports_news.ipynb` contains the project code and code with outputs removed. Long example articles and notebook outputs were removed from this sharing copy.

## Team

This group project was presented in the NLP final report by Hong Minh Khang, Nguyen Dieu My, and Ha Huyen Thu. The report does not specify individual task assignments.

[Read the group final report (PDF)](AC3110E_20251_Group2_FinalReport.pdf).
