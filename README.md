# 🤖 Project AI Chatbot using n8n and GPT

An AI-powered chatbot automation project built using **n8n** and **GPT**. The chatbot is designed specifically for **project-related queries** and can also **send emails based on project-related requests**.

## 🚀 Project Overview

This project combines **AI and workflow automation** to create a project-focused chatbot.

The chatbot can understand user requests related to projects, generate appropriate AI responses, and send emails when the request requires email communication.

It demonstrates how **GPT can be combined with n8n automation** to build a practical AI assistant.

## 🛠️ Technologies Used

- **n8n** – Workflow automation
- **GPT / OpenAI** – AI-powered responses
- **Email Integration** – Sending project-related emails
- **Webhooks** – Receiving user requests
- **JSON** – Workflow configuration

## ⚙️ How It Works

```text
User
  ↓
Chatbot
  ↓
n8n Workflow
  ↓
GPT Model
  ↓
Understand Project-Related Request
  ↓
 ┌───────────────────────┐
 │                       │
Generate Response     Send Email
 │                       │
 └───────────┬───────────┘
             ↓
           User
```

## ✨ Features

- 🤖 AI-powered project chatbot
- 📚 Handles project-related queries
- 🧠 Uses GPT for understanding and generating responses
- 📧 Can send emails related to project topics
- ⚙️ Automated workflow using n8n
- 🔄 Processes user requests automatically
- 📦 Workflow can be imported and customized

## 📂 Repository Contents

```text
n8n-ai-chatbot/
│
├── My workflow.json
└── README.md
```

## 🔧 How to Use

1. Open **n8n**.
2. Import `My workflow.json`.
3. Configure your GPT/OpenAI credentials.
4. Configure the required email credentials.
5. Activate the workflow.
6. Enter a project-related request through the chatbot.
7. The chatbot generates a response or sends an email depending on the request.

## 📧 Email Functionality

The chatbot can automatically send emails for **project-related purposes**, such as:

- Project updates
- Project information
- Team communication
- Project-related requests
- Sharing project details

The email is generated and sent through the automated n8n workflow.

## 🔐 Security

API keys, email credentials, passwords, and other sensitive information should **never be uploaded to a public repository**.

Configure your own credentials inside n8n before running the workflow.

## 🎯 Learning Outcomes

Through this project, I learned:

- Building automated workflows using n8n
- Integrating GPT with automation
- Connecting AI with email services
- Working with webhooks
- Creating AI-powered assistants
- Automating project-related communication
- Exporting and managing n8n workflows using JSON

## 👨‍💻 Author

**Kushal**

B.Tech – Artificial Intelligence & Machine Learning

---

⭐ **AI + Automation + Email Integration using n8n and GPT**
