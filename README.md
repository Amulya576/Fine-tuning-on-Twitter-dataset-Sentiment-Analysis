# Twitter Sentiment Analysis using Fine-Tuned BERT

## Project Overview

This project demonstrates **sentiment analysis using a fine-tuned BERT (Bidirectional Encoder Representations from Transformers) model** on a Twitter sentiment dataset from Hugging Face.

The model is trained to classify tweets and text into three sentiment categories:

- Positive
- Negative
- Neutral

The project covers the complete NLP workflow, from dataset loading and preprocessing to model fine-tuning, evaluation, and sentiment prediction on new text.

## Objectives

- Understand NLP preprocessing and text classification.
- Load and analyze a Twitter sentiment dataset.
- Convert sentiment labels into numerical values.
- Fine-tune a pretrained BERT model using Hugging Face Transformers.
- Evaluate the model using classification metrics.
- Perform sentiment analysis on random text and user-provided sentences.

## Technologies Used

- Python
- Google Colab
- Hugging Face Transformers
- Hugging Face Datasets
- BERT (bert-base-uncased)
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Dataset

**Dataset Name:** Twitter Tweets Mental Pressure Sentiment Dataset

**Source:** [Hugging Face Dataset](https://huggingface.co/datasets/sayanroy058/Twitter_Tweets_Mental_Pressure_Sentiment_Dataset)

The dataset contains Twitter text and sentiment labels.

| Column | Description |
|---|---|
| textID | Unique identifier for the tweet |
| text | Original tweet text |
| selected_text | Selected portion of the tweet |
| sentiment | Sentiment category |

Sentiment classes:
- Negative
- Neutral
- Positive

> Note: This dataset supports general sentiment classification. It is not a clinical mental-health diagnosis dataset.

## Project Workflow

1. Import required Python libraries.
2. Load the dataset from Hugging Face.
3. Convert the dataset into a Pandas DataFrame.
4. Perform data cleaning and preprocessing.
5. Analyze sentiment distribution.
6. Convert sentiment labels into numerical values.
7. Split the dataset into training and testing sets.
8. Load the pretrained BERT tokenizer.
9. Tokenize the text using the tokenizer.
10. Load BERT for sequence classification.
11. Fine-tune BERT on the Twitter dataset.
12. Evaluate model performance.
13. Generate predictions on unseen text.
14. Save the fine-tuned model and tokenizer.

## Model Details

| Parameter | Value |
|---|---|
| Model | BERT |
| Pretrained Model | bert-base-uncased |
| Task | Multi-class Text Classification |
| Number of Classes | 3 |
| Optimizer | AdamW (Trainer default) |
| Learning Rate | 2e-5 |
| Epochs | 3 |
| Batch Size | 8 |
| Max Sequence Length | 128 |

## Evaluation Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

These metrics help measure how accurately the model classifies positive, negative, and neutral sentiments.

## Sentiment Prediction

The fine-tuned model can predict sentiment for new text that was not part of the training dataset.

Example:

**Input:**
"I am really happy with my performance today!"

**Expected Output:**
- Sentiment: POSITIVE
- Confidence Score: Model-generated probability

The prediction function can also be used to analyze random tweets or user-entered sentences.

## Model Saving

The fine-tuned model and tokenizer can be saved locally using:

```python
trainer.save_model("./twitter_sentiment_model")
tokenizer.save_pretrained("./twitter_sentiment_model")
```

## Learning Outcomes

- Gained practical experience in Natural Language Processing.
- Understood tokenization and attention masks.
- Learned how pretrained Transformer models can be fine-tuned.
- Implemented multi-class sentiment classification.
- Practiced model evaluation and inference using PyTorch.
- Applied a fine-tuned NLP model to unseen text.


## Author

**Amulya Bhogyam**

Third Year Computer Science Student | Generative AI Learner

---

*This project was developed as part of hands-on practice in Transformer model fine-tuning.*
