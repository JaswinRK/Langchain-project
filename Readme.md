# 🎓 Student Assistant

\<p align="center">   An AI-powered Student Assistant built using \<b>Python, SQLite, LangChain, Google Gemini, and Gradio.\</b> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python](https://img.shields.io/badge/Python-3.x-blue?logo=python)" />   \<img src="[https://img.shields.io/badge/Database-SQLite-lightgrey?logo=sqlite](https://img.shields.io/badge/Database-SQLite-lightgrey?logo=sqlite)" />   \<img src="[https://img.shields.io/badge/AI-Google%20Gemini-orange?logo=google](https://img.shields.io/badge/AI-Google%20Gemini-orange?logo=google)" />   \<img src="[https://img.shields.io/badge/Framework-LangChain-green](https://img.shields.io/badge/Framework-LangChain-green)" />   \<img src="[https://img.shields.io/badge/UI-Gradio-yellow?logo=gradio](https://img.shields.io/badge/UI-Gradio-yellow?logo=gradio)" /> \</p>

---

## 📌 Overview

The **Student Assistant** is an AI-powered chatbot that allows users to ask questions about students, their marks, total marks, average marks, and pass eligibility.

The application uses a **LangChain agent** powered by Google Gemini to automatically select the appropriate tool and retrieve or calculate the required information from an SQLite database.

## ✨ Features

- 🔍 Get student name and department using student ID.
- 📊 Get subject-wise marks.
- 🧮 Calculate total marks.
- 📈 Calculate average marks.
- ✅ Check pass eligibility based on university rules.
- 🤖 AI-powered tool selection using LangChain.
- 🗄️ SQLite database for storing student information.
- 💬 Interactive Gradio chatbot interface.

## 🛠️ Technologies Used

| Technology    | Purpose                       |
| ------------- | ----------------------------- |
| Python        | Core programming language     |
| SQLite        | Student information storage   |
| LangChain     | AI agent and tool integration |
| Google Gemini | AI-powered responses          |
| Gradio        | Interactive chatbot interface |

## 📂 Project Structure

```text
Student-Assistant/
│
├── main.py
├── students.db
├── README.md
└── .env
```

## ⚙️ How It Works

The application uses four tools that the LangChain agent automatically selects based on the user's question.

### 1️⃣ `get_student_info`

Retrieves the student's:

- Name
- Department

**Example:**

```text
What is the name and department of student 22CS045?
```

### 2️⃣ `get_student_marks`

Retrieves the student's marks in:

- Python
- Database
- AI
- Web

**Example:**

```text
What are the marks of 22CS047?
```

### 3️⃣ `calculator`

Calculates mathematical expressions such as:

```text
85+72+90+78
```

```text
(85+72+90+78)/4
```

It is used by the agent to calculate total and average marks.

### 4️⃣ `get_passing_rules`

Returns the university passing requirements:

- **Minimum overall average:** 40%
- **Minimum mark in each subject:** 35%

The agent uses these rules when checking a student's eligibility.

## 🗄️ Database

The SQLite database contains the following student details:

| Student ID | Name      | Department             | Python | Database | AI | Web |
| ---------- | --------- | ---------------------- | -----: | -------: | -: | --: |
| 22CS045    | Dhanushya | Computer Science       |     85 |       72 | 90 |  78 |
| 22CS046    | Rahul     | Computer Science       |     65 |       70 | 68 |  72 |
| 22CS047    | Priya     | Information Technology |     92 |       88 | 95 |  90 |
| 22CS048    | Arun      | Information Technology |     55 |       60 | 58 |  62 |
| 22CS049    | Meena     | Computer Science       |     78 |       85 | 80 |  88 |

## 🚀 Installation

Install the required packages:

```bash
pip install langchain langchain-core langchain-google-genai gradio
```

**If you are using Google Colab:**

```python
%pip install -qU langchain langchain-core langchain-google-genai gradio
```

## 🔑 API Key Setup

The application requires a Google Gemini API key.

For Google Colab, store the API key in **Colab Secrets** with the name:

```text
GOOGLE_API_KEY
```

Then access it using:

```python
from google.colab import userdata
os.environ["GOOGLE_API_KEY"] = userdata.get("GOOGLE_API_KEY")
```

⚠️ **Security Note:** Do not upload your API key to GitHub.

## ▶️ Running the Project

Run the Python program:

```bash
python main.py
```

The program first tests the predefined questions and then launches the Gradio chatbot.

### 💬 Sample Questions

Ask the chatbot questions such as:

**1. Student Information**

```text
What is the name and department of student 22CS045?
```

**2. Subject-wise Marks**

```text
What are the marks of 22CS047?
```

**3. Total and Average Marks**

```text
What is the total and average mark of 22CS045?
```

**4. Pass Eligibility**

```text
Is 22CS045 eligible to pass according to the university rules?
```

**5. Complete Student Details**

```text
I am 22CS045. Tell me my name, department, total marks,
average marks, and whether I satisfy the university passing requirements.
```

## 🔄 Agent Workflow

The application follows this workflow:

```text
          User Question
                ↓
          LangChain Agent
                ↓
       Understand the Question
                ↓
        Select Required Tool
                ↓
   ┌────────────┼────────────┐
   ↓            ↓            ↓
 SQLite      Calculator   Passing Rules
 Database
   └────────────┼────────────┘
                ↓
           Tool Result
                ↓
       Gemini Generates
          Final Answer
                ↓
         Gradio Chatbot
```

**Example: Pass Eligibility Workflow**

```text
User Question
      ↓
Get Student Marks
      ↓
Calculate Average
      ↓
Get Passing Rules
      ↓
Compare Marks With Rules
      ↓
Final Answer
```

## ⚠️ Important Note

The current program uses:

```python
DROP TABLE IF EXISTS students
```

Therefore, the `students` table is recreated every time the program starts.

This is useful for a demonstration project, but it should be removed in a production application where database data must be preserved.

## 🔮 Future Improvements

- ➕ Add more students dynamically.
- 📝 Add student registration.
- 🔐 Add authentication.
- 💬 Store conversation history.
- 📅 Add attendance information.
- 📊 Add subject-wise performance analysis.
- 👨‍🏫 Add faculty/admin tools.
- 🛡️ Use a safer mathematical expression evaluator.
- 🌐 Deploy the chatbot as a web application.
- 🗄️ Connect the application to MySQL or PostgreSQL.

## 👨‍💻 Author

**Jaswin Rajkumar A**

B.Tech Information Technology
St. Joseph's College of Engineering

---

\<p align="center">
&#x20; ⭐ \<b>Student Assistant – Making Student Information Accessible Through AI!\</b> 🎓
\</p>
