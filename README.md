# AI Essentials Case Studies

Analytics Solutions Bootcamp #07, Artificial Intelligence Essentials
Author: Brent Nicole C. Cardaño

Three take-home case studies: an image classifier, a text classifier, and a RAG assistant with a tool-using AI agent.

## Case studies
| Case study | What it does | Notebook | README |
|---|---|---|---|
| CS01 | Image classification on CIFAR-10 with a CNN (baseline vs. modified models) | [notebook](cs01_cifar10_cnn/07_cs01_cifar10_cnn.ipynb) | [README](cs01_cifar10_cnn/README.md) |
| CS02 | News topic classification on Reuters (46 topics) with Embedding + LSTM, a bidirectional LSTM and average pooling | [notebook](cs02_reuters_lstm/07_cs02_reuters_lstm.ipynb) | [README](cs02_reuters_lstm/README.md) |
| CS03 | RAG application and tool-calling AI agent on the fictional ShopEase Philippines data, running locally with Ollama | [notebook](cs03_shopease_rag_agent/07_cs03_shopease_rag_agent.ipynb) | [README](cs03_shopease_rag_agent/README.md) |

## Results at a glance
| Case study | Headline result | Key takeaway |
|---|---|---|
| CS01 | Test accuracy 70.51% (baseline) to 75.27% (best model) | Data augmentation alone hurt (69.20%), but combined with a deeper network and early stopping it gave the best model. |
| CS02 | Test accuracy 68.17% (baseline LSTM) to 79.34% (average pooling, no LSTM) | The simplest model won in less than half the training time, and overall accuracy hid weak recall on rare topics. |
| CS03 | Retrieval hit@3 100%, tool recall 100%, answer-fact recall 57% | Choosing the right tools did not guarantee a complete answer; the README lists the failures and fixes. |

## Repository layout
```text
ai-essentials-case-studies/
├── README.md
├── cs01_cifar10_cnn/
│   ├── 07_cs01_cifar10_cnn.ipynb
│   ├── README.md
│   └── requirements.txt
├── cs02_reuters_lstm/
│   ├── 07_cs02_reuters_lstm.ipynb
│   ├── README.md
│   └── requirements.txt
└── cs03_shopease_rag_agent/
    ├── 07_cs03_shopease_rag_agent.ipynb
    ├── README.md
    ├── requirements.txt
    ├── data/
    └── evidence/
```

## How to run
Each folder is self-contained.
1. Open the folder and run `pip install -r requirements.txt`.
2. Open the notebook in Jupyter and run all cells.
3. CS01 and CS02 were run on Google Colab with a T4 GPU. CS03 runs locally with Ollama; see its README for the models and settings.

CS01 and CS02 download their datasets through Keras, so no data files are included for them.
