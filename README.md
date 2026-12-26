# 🤖 Tool-Based Agentic AI Assistant

A simple Agentic AI application built using **Python, LangChain, and Groq LLM**. This project demonstrates how an AI agent can understand user instructions, select appropriate tools, execute multiple operations, and generate responses based on tool outputs.

Instead of performing every task directly, the AI agent dynamically decides which tools are required to complete the user's request.

## 🚀 Features

- **Today's Date:** Retrieves the current date in ISO format.
- **Addition Tool:** Adds two numerical values.
- **Square Tool:** Calculates the square of a given number.
- **Policy Lookup:** Retrieves predefined company policies.
- **Tool Selection:** The LLM determines which tools are needed based on the user's request.
- **Sequential Execution:** Supports multiple tool calls in a single workflow.

## 🛠️ Technologies Used

- Python
- LangChain
- LangChain Agents
- Groq API
- Qwen LLM
- Python Dotenv

## 📂 Project Structure

```text
Tool-Based-Agentic-AI/
│
├── main.py
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project

```bash
cd Tool-Based-Agentic-AI
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install langchain langchain-groq python-dotenv
```

### 5. Configure API Key

Create a `.env` file in the project directory.

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from the Groq Console.

### 6. Run the Application

```bash
python main.py
```

## 🔄 How It Works

The application follows a simple Agentic AI workflow:

1. **User Input:** The user provides a natural language instruction.
2. **LLM Processing:** Groq's Qwen model understands the request.
3. **Tool Selection:** The agent identifies the required tools.
4. **Tool Execution:** Selected tools execute the requested operations.
5. **Final Response:** The agent combines the results and generates a response.

### Workflow Example

**User Prompt:**

```text
Add 15 and 25, and then square the result.
```

**Execution Flow:**

```text
User Input
    |
    v
Groq LLM (Qwen)
    |
    v
Select
