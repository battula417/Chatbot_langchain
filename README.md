# LangChain Chatbot with NewsAPI Integration

A comprehensive chatbot implementation using LangChain, featuring document retrieval, vector search capabilities, and real-time news analysis with NewsAPI integration. This project demonstrates RAG (Retrieval-Augmented Generation) patterns and AI agent implementations.

## 🚀 Features

- **Document Processing & Vector Search**: Using Chroma vectorstore with HuggingFace embeddings
- **RAG (Retrieval-Augmented Generation)**: Question-answering with context retrieval
- **Real NewsAPI Integration**: Fetch and analyze real news articles from Netherlands sources
- **AI Agents**: LangChain agents with custom tools for news analysis
- **NIBC News Analysis**: Specialized tools for counting and analyzing NIBC mentions in news
- **Multiple LLM Support**: Configured to work with Groq's Gemma2-9b-It model

## 📋 Prerequisites

- Python 3.8 or higher
- pip package manager
- Active internet connection
- API keys for Groq and NewsAPI

## 🔧 Required API Keys

You'll need to obtain the following API keys:

1. **Groq API Key**: 
   - Sign up at [https://console.groq.com](https://console.groq.com)
   - Generate an API key from your dashboard

2. **NewsAPI Key**: 
   - Sign up at [https://newsapi.org](https://newsapi.org)
   - Get your free API key (100 requests/day)

3. **Hugging Face Token** (optional but recommended):
   - Sign up at [https://huggingface.co](https://huggingface.co)
   - Generate an access token from settings

## 📦 Installation

### Step 1: Clone or Download the Project

```bash
# If using git
git clone <your-repository-url>
cd Chatbot_langchain

# Or download and extract the project files
```

### Step 2: Create Virtual Environment

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate

# On Windows:
# venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
# Install required packages
pip install -r requirements.txt
```

If `requirements.txt` doesn't exist, install packages manually:

```bash
pip install langchain langchain-core langchain-groq langchain-chroma langchain-huggingface
pip install requests python-dotenv
pip install chromadb
pip install sentence-transformers
pip install jupyter
```

### Step 4: Set Up Environment Variables

Create a `.env` file in the root directory:

```bash
# Create .env file
touch .env
```

Add your API keys to the `.env` file:

```env
# Required API Keys
GROQ_API_KEY=your_groq_api_key_here
NEWSAPI_KEY=your_newsapi_key_here
HF_TOKEN=your_huggingface_token_here
```

**⚠️ Important**: Never commit your `.env` file to version control. It's already included in `.gitignore`.

## 🚀 Usage

### Option 1: Using Jupyter Notebook (Recommended)

1. **Start Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```

2. **Open the notebook**:
   - Navigate to `src/vectorretriever.ipynb`
   - Run cells sequentially from top to bottom

3. **Key Sections to Run**:
   - **Environment Setup**: Loads API keys and initializes LLM
   - **Document Processing**: Creates vector store with sample documents
   - **Vector Search**: Demonstrates similarity search capabilities
   - **RAG Implementation**: Question-answering with context
   - **NewsAPI Integration**: Real news fetching and analysis
   - **AI Agents**: Advanced agent implementations

### Option 2: Running Individual Components

You can also run specific components by executing notebook cells or extracting code to Python scripts.

## 📖 Project Structure

```
Chatbot_langchain/
│
├── src/
│   ├── vectorretriever.ipynb    # Main notebook with all implementations
│   └── 1-chatbots.ipynb        # Additional chatbot examples
│
├── .env                         # Environment variables (create this)
├── .gitignore                   # Git ignore file
├── requirements.txt             # Python dependencies
└── README.md                    # This file
```

## 🔍 Key Components Explained

### 1. Document Processing
- Uses LangChain's `Document` abstraction
- Implements vector storage with Chroma
- HuggingFace embeddings for semantic search

### 2. RAG (Retrieval-Augmented Generation)
- Combines document retrieval with LLM generation
- Context-aware question answering
- Prevents hallucination by grounding responses in retrieved documents

### 3. NewsAPI Integration
- Real-time news article fetching
- Netherlands-focused news sources
- NIBC mention analysis and counting

### 4. AI Agents
- LangChain ReAct agents
- Custom tools for news analysis
- Automated reasoning and action sequences

## 🛠️ Configuration Options

### Modify Search Parameters

In the NewsAPI integration, you can customize:

```python
# Modify these parameters in the notebook
news_data = fetch_news_articles(
    query="Apple",           # Search term
    days_back=30,          # Days to search back
    language='en',         # Language code
    country='nl'           # Country focus
)
```

### Change LLM Model

To use a different Groq model:

```python
llm = ChatGroq(
    model="mixtral-8x7b-32768",  # Different model
    api_key=groq_api_key
)
```

## 🔧 Troubleshooting

### Common Issues

1. **API Key Errors**:
   - Verify your `.env` file exists and has correct keys
   - Check that API keys are valid and have remaining quota

2. **Package Installation Issues**:
   - Ensure you're using the correct Python version (3.8+)
   - Try upgrading pip: `pip install --upgrade pip`
   - Use virtual environment to avoid conflicts

3. **NewsAPI Errors**:
   - Free tier has 100 requests/day limit
   - Check your remaining quota at [newsapi.org](https://newsapi.org)

4. **Memory Issues with Embeddings**:
   - HuggingFace embeddings require significant memory
   - Consider using lighter embedding models if needed

### Error Messages

- **"No module named 'langchain'"**: Run `pip install langchain`
- **"API key not found"**: Check your `.env` file setup
- **"Failed to fetch news articles"**: Verify NewsAPI key and internet connection

## 📊 Example Use Cases

### 1. Document Q&A
Ask questions about the loaded documents:
```
Query: "What is a record manager?"
Response: Context-aware answer based on loaded documents
```

### 2. News Analysis
Analyze NIBC mentions in recent news:
```
Query: "How many times was NIBC mentioned in Dutch news this week?"
Response: Detailed analysis with article titles, sources, and links
```

### 3. Vector Search
Find similar content:
```python
vectorstore.similarity_search("indexing API", k=3)
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source. Please check the LICENSE file for details.

## 🔗 Useful Links

- [LangChain Documentation](https://python.langchain.com/)
- [Groq API Documentation](https://console.groq.com/docs)
- [NewsAPI Documentation](https://newsapi.org/docs)
- [HuggingFace Transformers](https://huggingface.co/transformers/)

## ⚡ Quick Start Commands

```bash
# Complete setup in one go
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env  # Then edit with your API keys
jupyter notebook
```

---

**Happy Coding! 🚀**

For questions or issues, please check the troubleshooting section above or open an issue in the repository.