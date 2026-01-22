# Multi-Modal RAG System

A comprehensive Retrieval-Augmented Generation (RAG) system that processes multi-modal documents (PDFs with text, tables, and images) to enable intelligent querying and answer generation using large language models.

## Overview

This project implements a complete RAG pipeline that:
- Extracts structured elements from PDFs using OCR and layout analysis
- Intelligently chunks content based on document structure
- Creates AI-enhanced summaries for mixed content types
- Stores embeddings in a vector database for efficient retrieval
- Generates answers using multi-modal LLM inputs (text + images)

## Key Features

- **Multi-Modal Processing**: Handles text, tables, and images from PDFs
- **Intelligent Chunking**: Uses title-based chunking for semantic coherence
- **AI-Enhanced Summarization**: Leverages GPT-4o for creating searchable descriptions
- **Vector Storage**: ChromaDB for persistent vector storage with cosine similarity
- **Multi-Modal Querying**: Supports queries that combine text and visual content
- **Export Functionality**: Saves processed chunks to JSON for analysis

## Architecture

### Pipeline Steps

1. **Document Partitioning**: Uses Unstructured.io to extract atomic elements from PDFs
   - OCR for scanned documents
   - Table structure preservation
   - Image extraction with base64 encoding

2. **Intelligent Chunking**: Groups related content using title-based boundaries
   - Respects document structure
   - Configurable chunk sizes (max 3000 chars)

3. **AI Summarization**: Processes chunks with GPT-4o for enhanced searchability
   - Analyzes text, tables, and images
   - Creates comprehensive descriptions
   - Handles mixed content types

4. **Vector Embedding**: Converts summaries to embeddings using OpenAI's text-embedding-3-small
   - Cosine similarity for retrieval
   - Persistent storage in ChromaDB

5. **Retrieval & Generation**: Answers queries using retrieved context
   - Multi-modal input to GPT-4o
   - Combines text and images for reasoning

## Project Structure

```
multi-modal-rag/
├── multi_modal_rag.ipynb    # Main implementation notebook
├── chunks_export.json       # Exported processed chunks
├── dbv1/                    # ChromaDB database version 1
├── dbv2/                    # ChromaDB database version 2
├── docs/                    # Document storage
│   └── FS_state_bank_pk.pdf # Sample PDF document
├── ragenv/                  # Python virtual environment
└── README.md               # This file
```

## Dependencies

- `unstructured[pdf]` - PDF processing and element extraction
- `langchain` - LLM framework and vector stores
- `langchain-openai` - OpenAI integrations
- `chromadb` - Vector database
- `openai` - API client for GPT models

## Setup Instructions

1. **Clone and Navigate**:
   ```bash
   git clone <repository-url>
   cd multi-modal-rag
   ```

2. **Activate Environment**:
   ```bash
   ragenv\Scripts\activate  # Windows
   # or
   source ragenv/bin/activate  # Linux/Mac
   ```

3. **Install Dependencies** (if needed):
   ```bash
   pip install unstructured[pdf] langchain langchain-openai chromadb openai
   ```

4. **Set OpenAI API Key**:
   ```bash
   export OPENAI_API_KEY="your-api-key-here"
   ```

## Usage

### Running the Pipeline

Open `multi_modal_rag.ipynb` in Jupyter and execute cells in order:

1. **Partition PDF**: Extract elements from your PDF
2. **Chunk Content**: Create intelligent chunks
3. **AI Summarization**: Process chunks with GPT-4o
4. **Vector Storage**: Create ChromaDB store
5. **Query System**: Test retrieval and generation

### Key Functions

- `partition_document(file_path)`: Extract PDF elements
- `create_chunks_by_title(elements)`: Intelligent chunking
- `summarise_chunks(chunks)`: AI-enhanced summarization
- `create_vector_store(documents)`: Build vector database
- `generate_final_answer(chunks, query)`: Multi-modal answer generation

### Example Query

```python
query = "How many attention heads does the Transformer use?"
retriever = db.as_retriever(search_kwargs={"k": 3})
chunks = retriever.invoke(query)
answer = generate_final_answer(chunks, query)
print(answer)
```

## Configuration

- **Chunking Parameters**:
  - Max characters: 3000
  - New chunk after: 2400 chars
  - Combine under: 500 chars

- **Embedding Model**: text-embedding-3-small
- **LLM**: GPT-4o for summarization and answering
- **Similarity**: Cosine distance

## Output Formats

- **Vector Database**: Persistent ChromaDB stores
- **JSON Export**: Structured chunk data with metadata
- **Console Output**: Processing logs and results

## Performance Notes

- Requires OpenAI API access for GPT-4o and embeddings
- PDF processing may take time for large documents
- Image-heavy PDFs increase API costs
- Vector search is optimized for cosine similarity

## Contributing

1. Fork the repository
2. Create a feature branch
3. Test changes with sample PDFs
4. Submit a pull request

## License

[Specify your license here]

## Acknowledgments

- Built with [Unstructured.io](https://unstructured.io/) for document processing
- Powered by [LangChain](https://www.langchain.com/) framework
- Uses [OpenAI](https://openai.com/) models for AI capabilities
- Vector storage with [ChromaDB](https://www.trychroma.com/)