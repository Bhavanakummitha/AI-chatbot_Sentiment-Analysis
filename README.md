"# AI-chatbot_Sentiment-Analysis" 
Here is a clean, professional **README.md** for your TextBlob-based chatbot project 🚀
(You can directly copy-paste into GitHub.)

---

# 🧠 TextBlob Sentiment Chatbot

A fun, interactive Python chatbot that uses **TextBlob** for sentiment analysis.
The bot asks for your name, assigns a nickname (if needed), analyzes your mood, and asks opinions on random topics — all with emoji reactions.

---

## 🚀 Features

* 🏷️ Name & nickname detection
* 😀 Detects your mood using **sentiment polarity**
* 🧠 Determines how subjective or objective your answers are
* 🎲 Asks random questions from random topics
* 👋 Sends a random funny goodbye message
* 💬 Uses **TextBlob** for NLP sentiment analysis

---

## 📦 Requirements

### **Libraries Used**

| Library    | Required     | Description                           |
| ---------- | ------------ | ------------------------------------- |
| `textblob` | ✔️           | Performs sentiment analysis           |
| `random`   | ❌ (built-in) | For selecting random questions/topics |

### **Install Required Libraries**

```bash
pip install textblob
```

Download TextBlob corpora:

```bash
python -m textblob.download_corpora
```

---

## ▶️ How to Run the Project

### **1. Save the script**

Save your Python file as:

```
chatbot.py
```

### **2. Run using terminal or command prompt**

```bash
python chatbot.py
```

### **3. Or run in VS Code / PyCharm**

* Open the file
* Click **Run ▶**

---

## 📁 Project Structure

```
📦 chatbot-project
 ┣ 📜 chatbot.py
 ┗ 📜 README.md
```

---

## 🧩 Code Overview

The script has 4 main parts:

1. **User introduction** → asks name & nickname
2. **Greeting** → analyzes sentiment of your mood
3. **Opinion questions** → polarity + subjectivity analysis
4. **Goodbye** → random funny exit line

---

## 🛠 Future Improvements

You can expand the project with:

* 🎙️ Speech recognition + TTS
* 💻 Tkinter GUI
* 🌐 Flask Web App
* 🤖 Better NLP using spaCy or transformers
* 📊 Chat logs & analytics

