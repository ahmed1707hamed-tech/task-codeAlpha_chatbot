# 🤖 CodeAlpha AI Chatbot

A smart AI-powered chatbot built using **Flask + Groq API (LLaMA 3.1)** with a modern web interface.

---

## 🚀 Features

* 💬 Interactive chatbot UI (web-based)
* 🧠 AI-powered responses (NOT rule-based)
* 🌍 Supports Arabic & English
* 🔄 Conversation memory (context-aware)
* ⚡ Fast responses using Groq API
* 🔐 Secure API key using `.env`

---

## 📸 Demo

### 💬 Chat Interface

![Chatbot UI](images/chatbot.png)

---

### 🤖 AI Response

The chatbot understands and responds naturally to user input:

![Chat Example](images/chatbot.png)

---

### ⚙️ Backend Code

![Backend Code](images/backend-code.png)

---

## 🛠️ Tech Stack

* **Backend:** Python, Flask
* **Frontend:** HTML, CSS, JavaScript
* **AI Model:** LLaMA 3.1 via Groq API
* **Tools:** Git, GitHub

---

## 📦 Installation

### 1️⃣ Clone the repository

```bash
git clone https://github.com/ahmed1707hamed-tech/task-codeAlpha_chatbot.git
cd task-codeAlpha_chatbot
```

---

### 2️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

---

### 3️⃣ Setup environment variables

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

---

### 4️⃣ Run the project

```bash
python app.py
```

Then open:

```
http://127.0.0.1:5000
```

---

## 🎯 How It Works

1. User sends a message from the web interface
2. Flask backend receives the request
3. Message is sent to Groq API (LLaMA 3.1)
4. AI generates a response
5. Response is displayed in the chat UI

---

## 📌 Project Structure

```
CodeAlpha_Chatbot/
│── app.py
│── index.html
│── requirements.txt
│── .gitignore
│── images/
│   ├── chatbot.png
│   └── backend code.png
```

---

## 🧠 Future Improvements

* 🎨 Better UI/UX design
* ⏳ Typing animation
* 🌐 Deploy on cloud (Render / Vercel)
* 🗣️ Custom chatbot personality

---

## 👨‍💻 Author

**Ahmed Hamed**

* GitHub: https://github.com/ahmed1707hamed-tech

---

## ⭐ Don't forget to star the repo!

If you like this project, give it a ⭐ on GitHub!
