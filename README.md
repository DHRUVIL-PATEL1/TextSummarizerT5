# TextSummarizerT5

## 📌 Overview

This project is an **AI-powered text summarization system** that generates concise summaries from large input text. It leverages **Transformer-based models** to understand context and produce meaningful summaries.

The application is designed with a **backend API** for processing and a **frontend interface** for user interaction.

---

## 🚀 Features

* 🔹 Automatic text summarization
* 🔹 Supports long input text
* 🔹 Uses pre-trained Transformer models (T5 small/ similar)
* 🔹 REST API for integration
* 🔹 Simple and clean UI

---

## 🧠 Tech Stack

### Backend

* Python
* FastAPI
* Hugging Face Transformers
* PyTorch

### Frontend

* React.js
* HTML/CSS

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/text-summarizer.git
cd text-summarizer
```

---

### 2. Create virtual environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

### Start backend server

```bash
uvicorn main:app --reload
```

### API Endpoint

```
POST /summarize
```

### Example Request

```json
{
  "dialogue": "Your long text goes here..."
}
```

### Example Response

```json
{
  "summary": "Generated short summary..."
}
```

---

## 🧪 Model Details

* Model: Transformer-based (T5 small)
* Tokenization with attention masking
* Beam search used for better output generation

---

## 📂 Project Structure

```
text-summarizer/
|- README.md
|- text_summarizer.ipynb
|- app.py
|- index.html
|- requirements.txt
```

---

## ⚠️ Notes

* Model weights are not included in this repository due to size constraints
* You may need to download or load pretrained models separately

---

## 📈 Future Improvements

* Add support for multiple summarization models
* Improve UI/UX
* Deploy using Docker / Cloud
* Add evaluation metrics (ROUGE scores)

---

## 🤝 Contributing

Contributions are welcome. Feel free to fork the repo and submit a pull request.

---

## 📜 License

This project is for educational purposes.

