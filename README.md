# capstone-project
This project explores mcp,rag and a versatile multimodal agent capable of reading and analysing  documents,images and urls


 Advanced Multimodal Content Analyzer
A sophisticated AI-powered content analysis tool that combines RAG (Retrieval-Augmented Generation) with MCP (Model Context Protocol) for accurate, multimodal content analysis. Upload files, enter URLs, or paste text and get intelligent insights through an interactive chat interface.

 Features
 Multimodal Content Support
 File Upload: PDF documents, images (JPG, PNG, etc.), text files

 URL Analysis: Web scraping and content extraction from any website

 Text Input: Direct text pasting for instant analysis

 Image Processing: OCR + AI vision for comprehensive image analysis

 Advanced AI Capabilities
RAG-Powered: Retrieval-Augmented Generation for accurate, context-based answers

MCP Integration: Model Context Protocol for enhanced analysis

Real-time Chat: Interactive Q&A about your content

No Hallucinations: 100% content-based responses

 Technical Features
Vector Database: ChromaDB for efficient semantic search

Web Scraping: BeautifulSoup-powered content extraction

OCR Integration: Text extraction from images using Tesseract

AI Vision: Groq-powered image analysis

Modular Architecture: Extensible MCP tool framework

 Installation
Prerequisites
Python 3.8+

Jupyter Notebook/JupyterLab

Groq API account (Get API key here)

Step 1: Clone the Repository
bash
git clone https://github.com/yourusername/multimodal-content-analyzer.git
cd multimodal-content-analyzer
Step 2: Install Dependencies
bash
pip install -r requirements.txt
If requirements.txt is not available, install manually:

bash
# Core dependencies
pip install ipywidgets langchain chromadb sentence-transformers pdfminer.six python-dotenv requests beautifulsoup4

# Optional dependencies for full functionality
pip install pytesseract pillow scikit-learn numpy

# For Windows users, also install:
# pip install pytesseract
# Download Tesseract OCR from: https://github.com/UB-Mannheim/tesseract/wiki
Step 3: Environment Setup
Create a .env file in the project root:

env
GROQ_API_KEY=your_groq_api_key_here
Step 4: Add to .gitignore
gitignore
.env
chroma/
temp_*
*.pyc
__pycache__/
.ipynb_checkpoints/
 Usage
Running the Application
Start Jupyter Notebook:

bash
jupyter notebook
Open multimodal_content_analyzer.ipynb

Run all cells in sequence

The interactive interface will appear with three input methods

Input Methods
 File Upload
Click the "Upload File" tab

Drag & drop or click to browse

Supported formats: PDF, Images (JPG, PNG, etc.), Text files

Automatic content extraction and processing

 URL Analysis
Click the "Enter URL" tab

Enter any website URL (with or without https://)

Automatic web scraping and content extraction

Real-time website analysis

 Text Input
Click the "Paste Text" tab

Paste any text content (articles, documents, notes, code, etc.)

Instant processing and analysis

Chat Interface
Ask questions about your uploaded content

Get accurate, context-specific answers

Toggle MCP enhancement for advanced analysis

Clear chat or start new analysis sessions

 System Architecture
text
User Input
    ↓
Content Processing
    ├── File Upload → PDF/Image/Text Extraction
    ├── URL Input → Web Scraping → Content Extraction  
    └── Text Input → Direct Processing
    ↓
Vector Database (ChromaDB)
    ↓
RAG System + MCP Tools
    ↓
AI Response Generation (Groq API)
    ↓
Interactive Chat Interface
Key Components
UniversalContentAnalyzer: Main content processing engine

MCPClient: Model Context Protocol integration

RAG Pipeline: Retrieval and generation system

Web Scraper: URL content extraction

OCR Engine: Image text recognition

Chat Interface: Interactive user interface

🔧 Configuration
Environment Variables
GROQ_API_KEY: Your Groq API key (required)

Model Settings
Embedding Model: all-MiniLM-L6-v2

LLM Model: llama-3.3-70b-versatile

Vision Model: llava-v1.5-7b-4096-preview

Temperature: 0.1 (for factual accuracy)

Processing Parameters
Chunk Size: 500 characters

Chunk Overlap: 50 characters

Retrieval Count: 5 most relevant chunks

OCR Engine: Tesseract

Web Scraping: BeautifulSoup with custom headers

 Example Use Cases
Document Analysis
text
Upload: Research paper PDF
Question: "What methodology did the authors use?"
Response: Accurate summary based on paper content
Website Analysis
text
URL: https://example.com/blog
Question: "What are the main topics covered?"
Response: Analysis of scraped website content
Image Analysis
text
Upload: Product screenshot
Question: "What features are shown in this image?"
Response: OCR text + AI vision description
Text Analysis
text
Paste: News article text
Question: "What are the key points?"
Response: Intelligent summarization
 Troubleshooting
Common Issues
API Key Not Found

Check .env file exists in project root

Verify GROQ_API_KEY is set correctly

Restart Jupyter kernel after creating .env

File Upload Issues

Ensure file is not corrupted

Check file size (recommended <10MB)

Verify supported file formats

URL Scraping Failed

Check internet connection

Verify URL is accessible

Some sites may block scraping

Image Processing Errors

Install pytesseract and pillow

On Windows, install Tesseract OCR separately

Check image format and quality

Module Import Errors

Install missing dependencies

Restart Jupyter kernel after installation

Performance Tips
First analysis may take longer for large documents

Enable MCP for complex analysis tasks

Use "New Analysis" to clear previous sessions

For large websites, be patient during scraping

 Contributing
Contributions are welcome! Please feel free to submit issues and pull requests.

Areas for Improvement
Additional MCP tools integration

Support for more file formats

Enhanced web scraping capabilities

Batch processing features

Export functionality for analysis results

Development Setup
Fork the repository

Create a feature branch

Make your changes

Add tests if applicable

Submit a pull request

 License
This project is licensed under steven kamau mbugua 

Acknowledgments
Groq for high-performance LLM API access

LangChain for RAG framework

ChromaDB for vector database

BeautifulSoup for web scraping

Tesseract for OCR capabilities

SentenceTransformers for embeddings

 Support
For issues and questions:

Check the troubleshooting section above

Open an issue on GitHub with:

Error messages

Steps to reproduce

System information

Content type causing issues

Note: This tool is designed for educational and research purposes. Always respect content copyright and terms of service when scraping websites. For legal advice, consult qualified professionals.

