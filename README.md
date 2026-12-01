# 🌱 EduGrow AI | IBM 2026 Summer Internship Project

## 📖 Overview

EduGrow AI is an AI-powered advisory assistant that explores the relationship between **Quality Education (SDG 4)** and **Decent Work & Economic Growth (SDG 8)**.

Built using **Python, LangChain, LangGraph, Groq, and Gradio**, the application helps users understand how education, skill development, vocational training, and workforce initiatives can contribute to employment opportunities and sustainable economic growth.

The application uses a multi-node AI workflow to classify user queries and generate responses relevant to the intersection of education and employment.

This project was developed as part of the **IBM 2026 Summer Internship**.

---

## 🚀 Live Demo

**Render Deployment**

🔗 [https://edugrow-ai.onrender.com/](https://edugrow-ai.onrender.com/)

> **Note:** The application is hosted on Render's free tier. If the service has been inactive, it may take approximately 30–60 seconds to wake up before loading.

---

## 🎯 Problem Statement

Education and employment are often discussed as separate areas of development, even though they are closely connected.

Access to quality education, vocational training, and relevant skill-development opportunities can help individuals improve their employability and contribute to economic development.

EduGrow AI aims to bridge this gap by providing an AI-powered platform that explains the relationship between educational initiatives, workforce development, and economic growth.

The project focuses on two United Nations Sustainable Development Goals:

- 📚 **SDG 4 – Quality Education:** Promoting inclusive and equitable quality education and lifelong learning opportunities.
- 💼 **SDG 8 – Decent Work and Economic Growth:** Supporting productive employment, decent work, and sustainable economic growth.

---

## 🎯 Project Objectives

- Develop an AI-powered conversational assistant focused on SDG 4 and SDG 8.
- Explore the relationship between education, skill development, and employment.
- Implement an intelligent query-classification mechanism.
- Use a multi-node workflow to process different categories of user queries.
- Enable users to provide documents as additional context.
- Present sample employment-related information through an interactive dashboard.
- Provide an accessible interface for interacting with the AI assistant.

---

## ✨ Key Features

- 🤖 **AI-Powered Conversational Assistant:** Generates responses related to education, employability, and economic growth.
- 🌍 **SDG-Focused Responses:** Focuses on topics related to SDG 4 and SDG 8.
- 🧠 **LangGraph Multi-Node Workflow:** Organizes query processing through different workflow nodes.
- 🔀 **Intelligent Query Classification:** Classifies queries into Meta, On Topic, Gray Area, and Off Topic categories.
- 📄 **Document Processing:** Supports PDF, DOCX, and TXT file uploads for additional context.
- 📊 **Interactive Dashboard:** Displays employment-related sample data using Plotly.
- 💬 **Gradio Interface:** Provides a user-friendly conversational interface.
- 📥 **Conversation Export:** Allows users to export their conversation as a text file.
- ☁️ **Cloud Deployment:** Deployed using Render.

---

## 🛠️ Technology Stack

| Category                  | Technologies  |
| ------------------------- | ------------- |
| Programming Language      | Python        |
| AI Framework              | LangChain     |
| Workflow Orchestration    | LangGraph     |
| Large Language Model      | GPT-OSS-120B  |
| LLM API Provider          | Groq          |
| Frontend / UI             | Gradio        |
| Data Processing           | Pandas        |
| Data Visualization        | Plotly        |
| PDF Processing            | PyMuPDF       |
| DOCX Processing           | python-docx   |
| Environment Configuration | python-dotenv |
| Deployment                | Render        |

---

## ⚙️ System Architecture and Workflow

EduGrow AI follows a multi-node workflow implemented using LangGraph.

### Application Workflow

1. **User Input:** The user enters a question through the Gradio interface.
2. **Optional Document Upload:** The user can upload a PDF, DOCX, or TXT document to provide additional context.
3. **Query Classification:** The application classifies the incoming query into one of four categories:
   - **Meta:** Questions about the assistant or its capabilities.
   - **On Topic:** Questions directly related to SDG 4 and SDG 8.
   - **Gray Area:** Questions with an indirect or partially relevant connection to the project's focus.
   - **Off Topic:** Questions outside the intended scope.
4. **Workflow Routing:** LangGraph directs the request to the appropriate processing node.
5. **AI Response Generation:** The configured GPT-OSS-120B model, accessed through the Groq API, generates responses where applicable.
6. **Response Display:** The generated response is presented to the user through the Gradio interface.

---

## 📂 Supported File Types

EduGrow AI supports the following document formats:

| File Format | Processing Library   |
| ----------- | -------------------- |
| PDF         | PyMuPDF              |
| DOCX        | python-docx          |
| TXT         | Python file handling |

Uploaded documents can be used as additional context when generating responses.

---

## 📊 Interactive Dashboard

The application includes an interactive dashboard developed using **Plotly**.

It presents employment-related sample information across different sectors and provides visual summaries of the programme data included in the application.

**Data Transparency Note:** The employment-improvement percentages and dashboard scores currently included in the application are illustrative/sample values. They should not be interpreted as verified real-world statistics or measured programme outcomes.

Integrating verified datasets and documented statistical sources is a potential area for future development.

---

## 📸 Application Screenshots

### Home Page



---

### AI Chat Example



---

### Off-Topic Response



---

## 📦 Installation and Setup

Follow these steps to run EduGrow AI locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Aryan-6-6-6/EduGrow-AI-IBM-2026.git
```

### 2. Navigate to the Project Directory

```bash
cd EduGrow-AI-IBM-2026
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file in the project's root directory and add your Groq API key:

```env
GROQ_API_KEY=YOUR_GROQ_API_KEY
```

Replace `YOUR_GROQ_API_KEY` with your own API key.

> **Security:** Never share or upload your actual API key to GitHub or include it in publicly distributed project files.

### 7. Run the Application

```bash
python app.py
```

The Gradio application will start locally. Open the local URL displayed in your terminal to access it.

---

## 📁 Project Structure

```text
EduGrow-AI-IBM-2026/
│
├── assets/
│   ├── chat-example.png
│   ├── home-page.png
│   └── off-topic-response.png
│
├── app.py
├── requirements.txt
├── .gitignore
├── .env.example
└── README.md
```

**File Descriptions:**

- `app.py` – Main application containing the AI workflow, query classification, document processing, dashboard, and Gradio interface.
- `requirements.txt` – Python dependencies required to run the application.
- `.gitignore` – Specifies files and directories that should not be tracked by Git.
- `.env.example` – Example environment-variable configuration.
- `assets/` – Contains application screenshots used in the README.
- `README.md` – Project documentation and setup instructions.

---

## ⚠️ Current Limitations

- The AI assistant requires an active Groq API key.
- AI-generated responses may occasionally contain inaccurate or incomplete information.
- The dashboard currently uses illustrative/sample data rather than a verified external dataset.
- The application is focused primarily on the intersection of SDG 4 and SDG 8.
- The Render free-tier deployment may experience startup delays after inactivity.

---

## 🔮 Future Improvements

- Integrate verified real-world education and employment datasets.
- Implement Retrieval-Augmented Generation (RAG) for improved document-grounded responses.
- Support multiple document uploads.
- Add document summarization.
- Introduce multilingual conversations.
- Implement user authentication.
- Store conversation history in a database.
- Expand dashboard analytics and data visualization.
- Add voice-based interaction.

---

## 👨‍💻 Developer

**Aryan Gupta and Jai Kumar**

BCA Students | Aspiring Data Scientist | Machine Learning Enthusiast

GitHub: [https://github.com/Aryan-6-6-6](https://github.com/Aryan-6-6-6)

**Project Context:** Developed as part of the IBM 2026 Summer Internship.

---

## 📜 License

This project was developed for educational and internship purposes.

No separate open-source license has currently been specified.
