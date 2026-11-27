# Case Study 02: Reuters news topic classification (Embedding + LSTM)

Analytics Solutions Bootcamp #07, Artificial Intelligence Essentials

A neural network (Keras) that classifies Reuters newswire articles into 46 topics. The notebook loads the tokenized articles, decodes one back into words, pads the sequences, trains a baseline Embedding + LSTM model, plots training and validation accuracy and loss, evaluates on the test set, inspects individual predictions, then modifies the network and compares the models. It ends with a short reflection.

## Results (test accuracy on 2,246 unseen articles)
Always predicting the largest topic ("earn") would score 36.20%.

| Model | Change | Parameters | Test accuracy | Time |
|---|---|---|---|---|
| Baseline | Embedding 64, LSTM 64, Dropout 0.3 | 676,014 | 68.17% | 32 s |
| Exp A | Embedding 128 | 1,332,398 | 68.34% | 29 s |
| Exp B | LSTM 128 | 744,750 | 67.05% | 27 s |
| Exp C | Dropout 0.5 | 676,014 | 64.51% | 26 s |
| Exp D | max_length 300 | 676,014 | 64.38% | 33 s |
| Exp E | Extra Dense(64) layer | 680,174 | 61.93% | 29 s |
| Exp F | Early stopping | 676,014 | 66.25% | 25 s |
| Optional | Bidirectional LSTM | 711,982 | 76.63% | 42 s |
| Optional | Average pooling instead of LSTM | 647,150 | **79.34%** | 14 s |

Times are from a Colab T4 GPU.

## What I found
- The simplest model won: averaging the word embeddings (no LSTM) reached 79.34% in 14 s, against 68.17% in 32 s for the baseline. Topic classification depends mostly on which words appear, not on their order.
- The bidirectional LSTM gained 8.46 points. A likely reason (not tested) is that its backward pass ends at the start of the article, where news stories put the key facts.
- More capacity or more regularization did not help. The baseline was still improving at epoch 15 (lowest validation loss at the last epoch), so it was under-trained rather than clearly overfit.
- Accuracy hides weak spots: the baseline scored 68.2% overall but its macro-average recall was only 18.5%. It found "earn" 94.8% of the time but "ship" only 24.3%, and its most confident mistakes were short earnings-style notices predicted as "earn".
- The embedding layer learned related words: the nearest neighbours of "oil" included barrel and crude, and those of "wheat" included grain, corn and maize.
- One run per setting. With 2,246 test articles, differences under about 2 points (Exp A, B and F) are within noise.

## Run it
1. `pip install -r requirements.txt`
2. Open `07_cs02_reuters_lstm.ipynb` in Jupyter, Google Colab or Databricks and run all cells.

The Reuters dataset is downloaded automatically by Keras, so no data files are included. A GPU makes training faster.
