# 🎓 Student-AI – Campus Buddy Helpdesk

## 📌 Project Overview

Student-AI is an AI-powered college helpdesk assistant designed to help students get information about college activities, admissions, examinations, fees, and other student-related queries.

It uses AI agents to understand student questions and provide relevant responses in a simple and user-friendly way.

## 🎯 Objectives

- Provide quick answers to student queries.
- Help students access college-related information.
- Identify and categorize student requirements.
- Reduce manual work in college helpdesk operations.
- Provide an easy-to-use AI-powered support system.

## ✨ Features

- **Student Helpdesk:** Answers basic college-related questions.
- **Admission Agent:** Handles admission and application-related queries.
- **Exam Support:** Helps with examination-related questions.
- **College Information:** Provides information using college policy data.
- **Refund Approval Agent:** Handles refund-related requests.
- **Secure Agent:** Supports secure handling of requests.
- **Triage Agent:** Identifies student requirements and directs them to the appropriate agent.
- **College RAG:** Uses college information for relevant responses.

## 🛠️ Technologies Used

- Python
- AI Agents
- Google ADK
- Docker
- Uvicorn
- Git and GitHub

## 📂 Project Structure

```text
student-ai/
│
├── data/
│   └── college_policy.txt
│
├── docs/
│
├── src/
│   ├── app.py
│   ├── college_rag.py
│   ├── refund_approval.py
│   ├── secure_agent.py
│   ├── triage.py
│   └── vulnerable_agent.py
│
├── tests/
│
├── text_ai.py
├── requirements.txt
├── dockerfile
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/5snehal5/student-ai.git
```

### 2. Open Project Folder

```bash
cd student-ai
```

### 3. Create Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / Google Cloud Shell:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
uvicorn src.app:app --host 0.0.0.0 --port 8000
```

## 🐳 Docker Deployment

### Build Docker Image

```bash
docker build -t snehal .
```

### Run Docker Container

```bash
docker run -d --name student-ai -p 8000:8000 snehal
```

### Check Running Containers

```bash
docker ps
```

## 🌐 Application URL

```text
http://localhost:8000
```

## 🔒 Security

- Keep API keys and passwords private.
- Store sensitive credentials in environment variables.
- Do not upload `.env` files to GitHub.
- Use `.gitignore` to exclude sensitive files.

## 🚀 Future Enhancements

- Student login and registration.
- Real-time chatbot support.
- Automatic timetable updates.
- Online fee information.
- Student complaint management.
- Improved AI-based responses.

## 👩‍💻 Developed By

**Snehal Khot**

Computer Science Student (BCA)

## 📜 License

This project is created for educational and academic purposes.
