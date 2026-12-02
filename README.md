# Customer Support Assistant (GPT-2)

A simple AI chatbot that answers customer support questions. It uses a decoder-only transformer (GPT-2) that I fine-tuned on a customer support dataset. The app is built with Streamlit.

## Purpose

To show the full pipeline: dataset preparation, fine-tuning a decoder-only model, publishing it on Hugging Face, and deploying it as a public web app.

## Links

- **Model on Hugging Face:** https://huggingface.co/rashidiqra/support-gpt2
- **GitHub repo:** https://github.com/rashidiqra710-web/support-assistant
- **Live app:** (paste your Streamlit link here after deployment)

## Tech used

- Python, PyTorch, Hugging Face Transformers
- Streamlit
- Dataset: `bitext/Bitext-customer-support-llm-chatbot-training-dataset`

## How it works

1. The user types a question.
2. The app puts it in this format: `### Customer: <question>` then `### Agent:`
3. The model predicts the next words and gives the answer.
4. The app shows the answer in a chat window.

## How to run on your computer

```bash
git clone https://github.com/rashidiqra710-web/support-assistant.git
cd support-assistant

python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac / Linux

pip install -r requirements.txt
streamlit run app.py
```

Open http://localhost:8501 in your browser. The model downloads from Hugging Face the first time you run it.

## Project files

| File | Purpose |
|---|---|
| `app.py` | Streamlit app that loads the model and generates answers |
| `requirements.txt`
