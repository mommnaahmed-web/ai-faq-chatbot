# 🤖 AI FAQ Chatbot

An intelligent **FAQ Chatbot** built with Python that answers questions about Artificial Intelligence. It uses **TF-IDF vectorization** and **Cosine Similarity** to find the best matching answer from a FAQ dataset, with a clean chat interface powered by **Gradio**.

---

## 🚀 Features

- Answers 15+ AI-related frequently asked questions
- Smart text matching using TF-IDF + Cosine Similarity
- Text preprocessing with NLTK (tokenization, stopword removal)
- Interactive chat UI with chat history (powered by Gradio)
- Handles unrecognized questions gracefully

---

## 🛠️ Technologies Used

- **Python 3.x**
- **NLTK** – Natural Language Toolkit for text preprocessing
- **scikit-learn** – TF-IDF Vectorization & Cosine Similarity
- **Gradio** – Interactive chat web interface
- **NumPy** – Numerical computations

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/ai-faq-chatbot.git
cd ai-faq-chatbot
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the App

Open the notebook in Jupyter:

```bash
jupyter notebook AI_FAQ_chatbot_.ipynb
```

The Gradio chat interface will launch automatically in your browser.

---

## 💬 Sample Questions You Can Ask

- What is Artificial Intelligence?
- What is Machine Learning?
- What is Deep Learning?
- What is a Neural Network?
- What is Natural Language Processing?
- What is overfitting?
- What is a Large Language Model?

---

## 📁 Project Structure

```
ai-faq-chatbot/
│
├── AI_FAQ_chatbot_.ipynb   # Main Jupyter Notebook
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

---

## 🧠 How It Works

1. User types a question in the chat box
2. The question is preprocessed (lowercased, punctuation removed, stopwords filtered)
3. TF-IDF vectorizer converts it into a numerical vector
4. Cosine Similarity compares it against all FAQ questions
5. The most similar question's answer is returned

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
