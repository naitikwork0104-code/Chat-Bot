# Company Intelligence — RAG-Powered AI Chatbot

An AI-powered conversational assistant that retrieves relevant company and financial information from an Amazon Bedrock Knowledge Base and uses OpenAI GPT-4.1 to generate contextual responses.

Built with **Python, LlamaIndex, Amazon Bedrock, OpenAI, Gradio and Docker**.

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3.11-blue?logo=python](https://img.shields.io/badge/Python-3.11-blue?logo=python)" />
&#x20; \<img src="[https://img.shields.io/badge/LLM-GPT--4.1-412991?logo=openai](https://img.shields.io/badge/LLM-GPT--4.1-412991?logo=openai)" />
&#x20; \<img src="[https://img.shields.io/badge/RAG-LlamaIndex-purple](https://img.shields.io/badge/RAG-LlamaIndex-purple)" />
&#x20; \<img src="[https://img.shields.io/badge/AWS-Amazon%20Bedrock-orange?logo=amazonaws](https://img.shields.io/badge/AWS-Amazon%20Bedrock-orange?logo=amazonaws)" />
&#x20; \<img src="[https://img.shields.io/badge/UI-Gradio-f97316](https://img.shields.io/badge/UI-Gradio-f97316)" />
&#x20; \<img src="[https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker)" />
\</p>

---

## Overview

Company Intelligence is a Retrieval-Augmented Generation (RAG) application designed to answer questions about companies and their financial information using a connected knowledge base.

Instead of relying only on the language model's pretrained knowledge, the application retrieves relevant information from **Amazon Bedrock Knowledge Bases** and provides it to an LLM for contextual response generation.

The application uses a **LlamaIndex ReAct agent** to coordinate retrieval tools and response generation, with a Gradio interface for interactive conversations.

## Architecture

```mermaid
flowchart TD
    A["User Query"] --> B["Gradio Chat Interface"]
    B --> C["LlamaIndex ReAct Agent"]
    C --> D["Knowledge Base Query Tool"]
    D --> E["Amazon Bedrock Knowledge Bases"]
    E --> F["Retrieve Top 3 Relevant Results"]
    F --> G["OpenAI GPT-4.1"]
    G --> H["Contextual Response"]
    H --> B

    I["Conversation History"] --> C
```

### Processing Workflow

1. **User Input:** The user submits a question through the Gradio chatbot.
2. **Agent Orchestration:** The LlamaIndex ReAct agent processes the query and has access to a knowledge-base retrieval tool.
3. **Context Retrieval:** Amazon Bedrock Knowledge Bases retrieves up to three relevant results using vector search.
4. **Response Generation:** OpenAI GPT-4.1 generates a response using the retrieved context.
5. **Conversation:** The response is displayed in the chatbot, with previous conversation messages passed as chat history.

## Key Features

- **Retrieval-Augmented Generation:** Retrieves relevant information from an external knowledge base before generating responses.
- **Agent-Based Orchestration:** Uses the LlamaIndex ReAct agent and a query-engine tool to connect the LLM with retrieval functionality.
- **Amazon Bedrock Integration:** Uses Amazon Bedrock Knowledge Bases as the retrieval layer.
- **LLM Integration:** Connects OpenAI GPT-4.1 for natural language response generation.
- **Interactive Chat Interface:** Built with Gradio Blocks and message-based chat history.
- **Containerization:** Includes a Dockerfile for packaging the application and its dependencies.
- **Environment-Based Configuration:** Separates API credentials and application settings from source code.

## Technology Stack

| Component            | Technology                     |
| -------------------- | ------------------------------ |
| Programming Language | Python 3.11                    |
| LLM                  | OpenAI GPT-4.1                 |
| RAG Framework        | LlamaIndex                     |
| Agent Framework      | LlamaIndex ReAct Agent         |
| Retrieval Layer      | Amazon Bedrock Knowledge Bases |
| AWS SDK              | Boto3                          |
| Frontend             | Gradio                         |
| Configuration        | Python Dotenv                  |
| Containerization     | Docker                         |

## Project Structure

```text
company-intelligence-rag/
│
├── agent.py             # RAG pipeline, retriever and ReAct agent
├── app.py               # Gradio chatbot interface
├── requirements.txt     # Python dependencies
├── Dockerfile           # Container configuration
├── .env.example         # Environment variable template
├── .gitignore           # Files excluded from version control
└── README.md
```

## Getting Started

### 1. Prerequisites

Make sure you have:

- Python 3.11
- Docker (optional, for containerized execution)
- An OpenAI API key
- An AWS account with access to Amazon Bedrock Knowledge Bases
- An existing and populated Bedrock Knowledge Base

**Important:** The application connects to an existing Bedrock Knowledge Base. Knowledge-base creation, document ingestion, embedding configuration and indexing are managed separately in AWS.

### 2. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/company-intelligence-rag.git

cd company-intelligence-rag
```

Replace `YOUR_USERNAME` with your GitHub username and update the repository name if needed.

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file using the provided template:

```bash
cp .env.example .env
```

Configure your credentials:

```env
# AWS Credentials
AWS_ACCOUNT_ID=
AWS_ACCESS_KEY_ID=YOUR_AWS_ACCESS_KEY
AWS_SECRET_ACCESS_KEY=YOUR_AWS_SECRET_KEY

# AWS Configuration
AWS_DEFAULT_REGION=ap-south-1
BEDROCK_KNOWLEDGE_BASE_ID=YOUR_KNOWLEDGE_BASE_ID

# OpenAI Configuration
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
OPENAI_MODEL=gpt-4.1
```

Ensure that your AWS identity has permission to retrieve information from the configured Bedrock Knowledge Base.

For production environments, prefer IAM roles or other secure AWS credential-provider mechanisms instead of long-lived access keys.

**Security:** Never commit `.env` or expose API credentials in your GitHub repository.

### 6. Run the Application

```bash
python app.py
```

The Gradio application starts on:

```text
http://localhost:8080
```

Open the URL in your browser and start asking questions about the information available in your knowledge base.

## Docker Deployment

The project includes a Dockerfile based on Python 3.11 Slim.

### Build the Docker Image

```bash
docker build --platform linux/amd64 -t company-intelligence-rag .
```

### Run the Container

```bash
docker run \
  --platform linux/amd64 \
  -p 8080:8080 \
  --env-file .env \
  company-intelligence-rag
```

Access the application at:

```text
http://localhost:8080
```

## Configuration

| Environment Variable        | Purpose                                                                                     |
| --------------------------- | ------------------------------------------------------------------------------------------- |
| `AWS_ACCESS_KEY_ID`         | AWS access key, when using explicit credentials                                             |
| `AWS_SECRET_ACCESS_KEY`     | AWS secret key, when using explicit credentials                                             |
| `AWS_DEFAULT_REGION`        | AWS region used by the SDK                                                                  |
| `BEDROCK_KNOWLEDGE_BASE_ID` | Identifier of the existing Bedrock Knowledge Base                                           |
| `OPENAI_API_KEY`            | OpenAI API authentication                                                                   |
| `OPENAI_MODEL`              | Model used for response generation                                                          |
| `AWS_ACCOUNT_ID`            | Included in the environment template; not directly read by the current agent implementation |

## Technical Implementation

### 1. Retrieval Layer

The application uses `AmazonKnowledgeBasesRetriever` from LlamaIndex to connect to Amazon Bedrock Knowledge Bases.

```python
retriever = AmazonKnowledgeBasesRetriever(
    knowledge_base_id=os.getenv("BEDROCK_KNOWLEDGE_BASE_ID"),
    retrieval_config={
        "vectorSearchConfiguration": {
            "numberOfResults": 3
        }
    }
)
```

The retriever is configured to return up to three relevant results for a query.

### 2. Query Engine and Agent

The retrieved knowledge is exposed through a LlamaIndex `QueryEngineTool`.

A ReAct agent is configured with the retrieval tool and OpenAI model, allowing it to use the knowledge base when answering relevant company-related questions.

### 3. Conversational Interface

Gradio provides the interactive interface.

The application maintains message history and converts previous user and assistant messages into LlamaIndex chat messages before processing the next query.

## Future Improvements

Potential next steps to strengthen the application include:

- Add source references and document attribution to generated responses.
- Implement retrieval evaluation using Precision\@K, Recall\@K and Mean Reciprocal Rank.
- Add safeguards for insufficient context and unsupported answers.
- Implement structured logging, exception handling and API timeout management.
- Add authentication and rate limiting for multi-user access.
- Evaluate retrieval quality using different chunking and search configurations.
- Deploy the container to an AWS hosting service.
- Add automated tests for retrieval, agent behavior and application endpoints.

## Learning Outcomes

This project provides practical experience with:

- Retrieval-Augmented Generation architecture.
- LLM API integration and prompt configuration.
- Agent and tool orchestration using LlamaIndex.
- Vector-based knowledge retrieval through Amazon Bedrock.
- Conversational application development using Gradio.
- AWS service integration and Docker-based packaging.

## Author

**Naitik Vadher**

B.Tech — Electronics and Communication Engineering
Malaviya National Institute of Technology, Jaipur

- GitHub: [https://github.com/naitikwork0104-code](https://github.com/naitikwork0104-code)
- LinkedIn: [https://www.linkedin.com/in/naitik-vadher/](https://www.linkedin.com/in/naitik-vadher/)

---

\<p align="center">   \<b>Built to explore the intersection of LLMs, retrieval systems, agentic workflows and cloud-based AI applications.\</b> \</p>
