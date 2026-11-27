# \# Case Study 02: Reuters news topic classification (Embedding + LSTM)

# 

# Analytics Solutions Bootcamp #07, Artificial Intelligence Essentials

# 

# A neural network (Keras) that classifies Reuters newswire articles into 46 topics. The notebook loads the tokenized articles, decodes one back into words, pads the sequences, trains a baseline Embedding + LSTM model, plots training and validation accuracy and loss, evaluates on the test set, inspects individual predictions, then modifies the network and compares the two models. It ends with a short reflection.

# 

# \## Run it

# 1\. `pip install -r requirements.txt`

# 2\. Open `07\_cs02\_reuters\_lstm.ipynb` in Jupyter, Google Colab or Databricks and run all cells.

# 

# The Reuters dataset is downloaded automatically by Keras, so no data files are included. A GPU makes training faster.

