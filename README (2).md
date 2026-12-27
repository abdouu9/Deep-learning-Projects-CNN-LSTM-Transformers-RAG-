# Deep Learning Projects: CNN, LSTM, Transformers, and RAG

A collection of hands-on deep learning and generative AI projects using TensorFlow/Keras, Jupyter Notebook, Streamlit, Flask, LangChain, Ollama, and Groq.

## Projects

| Project | Main file | Description |
| --- | --- | --- |
| Fruit classification with CNN | `CNN_Fruits_classification.ipynb` | Trains a CNN to classify apples, bananas, and oranges. |
| Artificial neural network | `classification_ann.ipynb` | TensorFlow/Keras introductory classification lab. |
| Recurrent neural networks | `RNN.ipynb` | Explores recurrent network concepts. |
| LSTM | `LSTM.ipynb` | Demonstrates sequence modeling with LSTM. |
| Transformer lab | `Transformers_lab.ipynb` | Transformer-based deep learning experiments. |
| Model fine-tuning | `finetuning.ipynb` | Fine-tuning lab using the Gemini API. |
| Flask fruit classifier | `Flask/main.py` | Upload a fruit image through a Flask web interface. |
| Streamlit fruit classifier | `streamlit/main.py` | Interactive fruit image classification demo. |
| Groq chatbot | `streamlit/app.py` | Streamlit chat interface powered by Groq and LangChain. |
| Local Ollama chatbot | `streamlit/EMSI_Chatbot.py` | Streamlit chat UI backed by a local Ollama model. |
| PDF RAG | `streamlit/app_RAG_EMSI.py` | Answers questions over uploaded PDFs with LangChain and Chroma. |
| Advanced PDF RAG | `app_RAG_avancé.py` | Experimental RAG flow with query expansion and reranking. |

## Repository layout

```text
CNN_Fruits_classification.ipynb  Fruit CNN notebook
classification_ann.ipynb         ANN notebook
RNN.ipynb                        RNN notebook
LSTM.ipynb                       LSTM notebook
Transformers_lab.ipynb           Transformer notebook
finetuning.ipynb                 API-based fine-tuning notebook

Flask/
  main.py                        Flask image classifier
  templates/                     HTML templates
  static/                        CSS and sample images

streamlit/
  main.py                        Fruit classifier
  app.py                         Groq chatbot
  EMSI_Chatbot.py                Local Ollama chatbot
  app_RAG_EMSI.py                PDF RAG application

fruits/fruits/
  train/                         Training images
  validation/                    Validation images
  test/                          Test images

CNN_Fruits_Classification.h5     Saved Keras fruit model
model.tflite                     TensorFlow Lite version
emsi_document.pdf                Example PDF for RAG
convert.py                       Converts the Keras model to TensorFlow Lite
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/abdouu9/Deep-learning-Projects-CNN-LSTM-Transformers-RAG-.git
cd Deep-learning-Projects-CNN-LSTM-Transformers-RAG-
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

On Windows, activate the environment with:

```bash
.venv\Scripts\activate
```

### 3. Install notebook dependencies

```bash
python -m pip install jupyterlab tensorflow numpy matplotlib pandas pillow scikit-learn
python -m pip install langchain langchain-community langchain-huggingface langchain-groq langchain-text-splitters chromadb streamlit flask python-dotenv ollama
```

The repository also contains pinned `requirements.txt` files in `Flask/` and `streamlit/`. Because they are environment snapshots, the minimal command above is more portable for general use.

## Run the applications

### Flask fruit classifier

```bash
cd Flask
python main.py
```

Open `http://127.0.0.1:5000` and upload an image.

> Run Flask from the `Flask/` directory because `main.py` loads `CNN_Fruits_Classification.h5` relative to the current directory.

### Streamlit fruit classifier

```bash
cd streamlit
streamlit run main.py
```

### Groq chatbot

Create `GROQ_API_KEY` in `streamlit/.env` or export it in your shell:

```bash
export GROQ_API_KEY="your-api-key"
cd streamlit
streamlit run app.py
```

### Local Ollama chatbot

Install and start [Ollama](https://ollama.com), then pull the configured model:

```bash
ollama pull llama3.2
cd streamlit
streamlit run EMSI_Chatbot.py
```

### PDF RAG

```bash
cd streamlit
ollama pull llama3.2
streamlit run app_RAG_EMSI.py
```

Upload a PDF in the sidebar and ask questions from the chat box.

## Open the notebooks

```bash
jupyter lab
```

Open any `.ipynb` file from the Jupyter interface. If a notebook uses an API key, create it in the appropriate provider account and keep it out of the repository.

## Convert the CNN model to TensorFlow Lite

```bash
python convert.py
```

This writes `model.tflite` from `CNN_Fruits_Classification.h5`.

## Notes

- Model and training behavior depends on the versions of TensorFlow, Keras, and related packages used by the notebook.
- The root-level and `streamlit/` RAG implementations require Ollama and may use different LangChain APIs.
- `.env` files can contain API credentials; do not commit real keys. Use environment variables or an ignored local `.env` file instead.
