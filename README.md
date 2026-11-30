# Agentic RAG System

An **Agentic Retrieval-Augmented Generation (RAG) system** that intelligently routes user questions, retrieves relevant information from a private knowledge base, evaluates evidence quality, and falls back to web search when the knowledge base does not provide sufficient information.

Built using **LangGraph, Groq LLM, Pinecone Vector Database, and Tavily Web Search**.

## Architecture

![Agentic RAG Architecture]<img width="2422" height="1159" alt="agentic-rag-architecture (2)" src="https://github.com/user-attachments/assets/2010e589-b990-457f-bc4e-4b0f9c99e133" />
)

## Agent Workflow

![Agentic RAG Workflow]<img width="1536" height="1024" alt="Agentic RAG Workflow Infographic" src="https://github.com/user-attachments/assets/53261d43-a802-41f7-8218-7522d7d91eb3" />
)

### How It Works

1. **User Query:** The user submits a question.
2. **Question Router:** The Groq-powered router decides whether the question can be answered directly or requires knowledge-base retrieval.
   - `direct`: Simple greetings and basic conversations.
   - `kb`: Questions requiring knowledge-base information.
3. **Knowledge Base Retrieval:** Pinecone searches the vector database and retrieves relevant documents.
4. **KB Evidence Grading:** The LLM evaluates whether retrieved documents are relevant and sufficient.
   - `good`: Generate an answer using knowledge-base evidence.
   - `weak`: Continue to Tavily web search.
5. **Web Search:** Tavily searches the internet for additional information.
6. **Web Evidence Grading:** The LLM evaluates whether web search results contain sufficient information.
   - `good`: Generate an answer using web evidence.
   - `weak`: Send the question to the LLM for rewriting and refinement, then retry retrieval with the refined query.
7. **Answer Generation:** Return the final answer using the appropriate information source.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangGraph | Agent workflow orchestration and conditional routing |
| Groq LLM | Routing, evidence grading, query refinement, and answer generation |
| Pinecone | Vector database for private knowledge-base retrieval |
| Tavily | External web search |
| LangChain | LLM and tool integration |
| Pydantic | Structured output validation |

## Key Features

- Intelligent question routing.
- Private knowledge-base retrieval.
- Automated KB evidence grading.
- Web-search fallback using Tavily.
- Web evidence evaluation.
- LLM-powered query refinement.
- Conditional routing and multi-step agent workflow.

## Main LangGraph Nodes

| Node | Responsibility |
|---|---|
| `route_question` | Chooses direct or KB route |
| `direct_answer` | Handles simple questions |
| `retrieve_kb` | Retrieves documents from Pinecone |
| `grade_kb_evidence` | Evaluates KB evidence |
| `generate_from_kb` | Generates an answer from KB |
| `search_web` | Searches the web using Tavily |
| `grade_web_evidence` | Evaluates web evidence |
| `generate_from_web` | Generates an answer from web results |
| `rewrite_query` | Refines insufficiently supported queries |
| `answer_insufficient` | Handles insufficient-evidence responses, if configured |

## Configuration

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
PINECONE_API_KEY=your_pinecone_api_key
TAVILY_API_KEY=your_tavily_api_key
```

**Security:** Never upload your actual API keys or `.env` file to GitHub. Add `.env` to `.gitignore`.

## Installation and Execution

1. Clone the repository:

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

2. Create and activate a Python virtual environment.

3. Install project dependencies:

```bash
pip install -r requirements.txt
```

4. Configure your API keys in `.env`.



## Future Improvements

- Add a configurable maximum retry count.
- Improve source citations and metadata tracking.
- Add retrieval and answer-quality evaluation.
- Implement logging and tracing for each LangGraph node.

---

**Built with Python, LangGraph, Groq, Pinecone, and Tavily.**
